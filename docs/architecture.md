# 全体構成

この拡張機能は、X のページ上で動くコンテンツスクリプトと、保存を担う service worker から成る。

## 2 つの実行ワールド

Chrome のコンテンツスクリプトは、既定では「ISOLATED world」で動く。
ISOLATED world はページと DOM を共有するが、JavaScript の変数や `window.fetch` などはページ本体(MAIN world)と分離されている。

この分離のため、ページが出す通信を横取りするには MAIN world で動くスクリプトが要る。
ISOLATED world で `window.fetch` を上書きしても、ページ本体の fetch には効かないからである。

そこで、役割を 2 つのスクリプトに分けている。

- **MAIN world**(`interceptor.js`)：ページと同じ世界で動き、`fetch` と `XMLHttpRequest`、`HTMLMediaElement.prototype.play` をフックする。
- **ISOLATED world**(`bridge.js`、`imagesave.js`、`mutemenu.js`、`domhide.js`)：`chrome.*` API を使い、設定の読み書き、保存依頼、メニューへの項目追加、ワード/@id による投稿とユーザーセルの非表示を行う。

`manifest.json` の `content_scripts` で、前者に `"world": "MAIN"` を指定して注入している。

## 2 つのワールドの通信

MAIN world は `chrome.storage` を読めない。
ISOLATED world はページの `fetch` をフックできない。
両者は同じ DOM を共有するので、`document.documentElement` の data 属性を通信路に使う。

- `data-tte-enabled`：ブロック/ミュート除外フィルタのオン/オフ。
- `data-tte-autoplay`：動画の自動再生停止のオン/オフ。
- `data-tte-cleanlink`：コピー、共有するリンクの追跡パラメータ除去のオン/オフ。
- `data-tte-cleanlink-all`：投稿の URL のクエリをすべて除去する設定のオン/オフ。
- `data-tte-removed`：そのフレームで relationship によりレスポンスから除外した累計件数。

設定は `bridge.js` が `chrome.storage` から読み、上記の属性へ書き込む。
`interceptor.js` は通信のたびにこの属性を読んで挙動を決める。

動画の保存URLだけは件数が多いため、属性ではなく `<div id="__tteVideoMap">` の中に JSON で置く。
`interceptor.js` が書き、`imagesave.js` が読む。

ワード/@id ミュートの一覧は拡張機能の保存領域と ISOLATED world の変数にだけ置き、MAIN world と共有 DOM へ渡さない。
`domhide.js` が描画された投稿とユーザーセルを判定する。
DOM 非表示の累計は投稿 ID とユーザー handle で重複を除き、同じフレームの ISOLATED world の共有グローバルで `bridge.js` に渡す。
`bridge.js` は relationship の累計と合算し、ポップアップからの `tte-get-count` に答える。
ポップアップはトップフレーム（frameId 0）の件数だけを読む。
長文の省略部分や初期設定読み込み前などの制約は [word-mute.md](word-mute.md) を参照。

## 各スクリプトの責務

- `interceptor.js`：GraphQL のタイムライン系レスポンスから、relationship によるブロック/ミュート対象を取り除く。動画のmp4 URLを集める。動画の自動再生を抑止する。コピーと共有の時に、単一の X の URL から追跡パラメータ(`a` / `s` / `t` など)を取り除く(`copy` イベント、`navigator.clipboard.writeText`、`navigator.share` のフック)。
- `bridge.js`：機能のオン/オフだけを data 属性へ反映する。relationship と DOM 非表示の累計を合算し、ポップアップからの件数問い合わせに答える。
- `imagesave.js`：メディア投稿に保存ボタンを設置し、保存対象のURLとファイル名の材料となるメタデータを集めて `background.js` へ送る。ファイル名と保存パスは組み立てない。
- `savepath.js`：ファイル名形式の展開、保存先パスの検証、パス解決を行う副作用のない共有モジュール。`background.js`、`popup.js`（`popup.html` から読み込む）、テストから使われる。
- `mutemenu.js`：投稿の ⋯ メニューに「拡張機能でミュート」項目を足し、クリックで著者の @id を `muteHandles` に追加/解除する。
- `domhide.js`：ワード/@id ミュートの唯一の判定箇所。新規投稿を MutationObserver 内で同期的に隠す。描画済みの投稿とユーザーセルを設定変更時と、最初の変化から 250ms 後に 1 回走る間引き（スロットル）の全件走査で再評価し、非表示の累計を管理する。
- `background.js`：受け取ったメタデータと設定からファイル名と保存パスを組み立てて検証し、`chrome.downloads` で保存する。ファイル名の組み立てと検証をここに集中させるのは、設定の読み出し、DOM 由来の値の検証、保存パスの決定を、ダウンロードを発行する 1 箇所で行うためである。コンテンツスクリプトは `chrome.downloads` を直接呼べないため、ここが実行役になる。
- `popup.html` と `popup.js`：各機能のトグル、メディアの保存先フォルダとファイル名形式、ワード・@id ミュートの入力欄、現在のタブでのミュート件数を表示する。

## 全フレームへの適用

`content_scripts` は `"all_frames": true` で登録している。
X のページが同一オリジンの iframe の中にタイムラインを表示する場合があり、その iframe の中でも各スクリプトを動かす必要があるためである。

## レスポンスの差し替え

X は GraphQL を `fetch` と `XMLHttpRequest` の両方で呼ぶ。
タイムライン系（検索など）は XHR を使うことが多い。

`fetch` は、フック内で `await` したレスポンスを読み、フィルタ後に `new Response` を返せばよい。

XHR は注意が要る。
X はレスポンスを自前のリスナで読むため、`send` 内で後からリスナを足してインスタンスの値を書き換えても、X の読み取りの方が先に走り間に合わない。
そこで `XMLHttpRequest.prototype` の `responseText` / `response` のゲッタ自体を差し替え、X が読んだ瞬間にフィルタした値を返す。
結果はインスタンスにキャッシュし、二重処理を避ける。
`responseType` が `""` / `"text"` のときは文字列を、`"json"` のときは parse 済みオブジェクトを破壊的にフィルタして返す。

## 失敗時の方針

`interceptor.js` は、解析や書き換えに失敗したとき、必ず元のレスポンスをそのまま返す。
フックが原因で X が壊れることを避けるためである。
判定に必要なフィールドが無い投稿は「対象でない」とみなして残す(誤って消さない)。

## テスト可能性

relationship の除外判定（`filterPayload` / `itemContentIsBad` など）は、設定を `ctx = { relOn }` として引数で受け取る純粋関数にしてある。
`filterPayload` はレスポンスごとに `data-tte-enabled` を読み、結果を再帰に渡す。
ワード/@id の正規化・コンパイル、本文一致とリンクからの handle 抽出は `domhide.js` の純粋関数で行う。
保存URLの検証（`background.js`）や保存先パスと保存名の検証・組み立て（`savepath.js`）も DOM やネットワークに依存しない関数に分けてある。

これらの関数は Node から `require` して `node:test` で検証している。
各スクリプトは、ブラウザ API を触る副作用を「その API があるときだけ」実行するよう
ガードし、末尾で Node のときだけ純粋関数を `module.exports` する。
ブラウザでは `module` が未定義なので公開行は何もせず、content script としての挙動は変わらない。
詳細は [testing.md](testing.md) を参照。
