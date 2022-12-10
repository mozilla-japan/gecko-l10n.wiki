現在、日本語版のデスクトップ製品は [Pontoon](https://pontoon.mozilla.org/ja/)ではなく、hg.mozilla.org への手動コミットによってリソースを更新している。
1. en-US との差分を確認し、gecko-l10n リポジトリーの ja / ja-JP-mac 共通リソースを更新
2. [lot](https://github.com/mozilla-japan/lot) でコンバートして ja, ja-JP-mac それぞれのリソースを生成
3. hg.mozilla.org にコミット

## 1. 作業対象のリポジトリー

- 製品のローカライズは、以下の en-US リポジトリーを対象に作業する。
- リポジトリーはクロスチャンネル共用で Release, Beta, Nightly (Daily) のリソースが含まれる。
  - バージョンが上がると、旧 Release バージョンの不要になった分が削除される。

### Firefox, Toolkit, Devtools 他
- https://hg.mozilla.org/l10n/gecko-strings 
- /browser, /dom, /toolkit, /devtools, /netwerk, ...

### Thunderbird / SeaMonkey
- https://hg.mozilla.org/projects/comm-l10n/file/tip/en-US 
- /mail, /calendar, /chat, /suite

## 2. 更新作業

- compare-locales 等で対象バージョンの差分を確認し、リソースを更新、翻訳する。
- 対象リポジトリーが異なるため、gecko-strings 向けと comm-l10n 向けを分けること。
- 対象はファイル単位またはディレクトリー単位で作業する。
- en-US のバグ単位ではなく、ファイルの最新のリビジョンを対象とする。

## 3. gecko-l10n へのコミット

- 2022 年 11 月現在、約 4 週間サイクルでバージョンが上がるため、月に 2 回程度の更新を推奨する。
- 作業内容と対象リビジョンを [ja.gecko.status](https://github.com/mozilla-japan/gecko-l10n/blob/master/ja.gecko.status) に追記する。
- コミットログは、Beta 以降のバージョンを対象として記述する。
  - 例： `108.0+: sync browser, devtools with en-US rev:9999:12345678abcd (2018-02-30)`
  - Beta 108.0 以降ということで、「+」を付ける。
  - 日付部分は [gecko-strings の pushlog date](https://hg.mozilla.org/l10n/gecko-strings/pushloghtml)。

## 4. プルリクエスト

- 更新作業はプルリクエスト制とし、できるだけレビュー受ける。
- プルリクエスト単位でレビュー完了後、hg.mozilla.org に反映させる。

## 5. hg.mozilla.org へのコミット

### Firefox、他

- lot で ja / ja-JP-mac にコンバートしたものを、@marsf が以下のリポジトリーにコミットする。(hg.mozilla.org へのコミット権限が必要)
  - https://hg.mozilla.org/l10n-central/ja/
  - https://hg.mozilla.org/l10n-central/ja-JP-mac/

### Thunderbird / SeaMonkey 

- lot で ja / ja-JP-mac にコンバートしたものを、以下の ja / ja-JP-mac との差分パッチを作成する。
  - https://hg.mozilla.org/projects/comm-l10n/file/tip/ja
  - https://hg.mozilla.org/projects/comm-l10n/file/tip/ja-JP-mac
- 作成したパッチを zip 圧縮して [comm-l10n/ja updates (issue #360)](https://github.com/mozilla-japan/gecko-l10n/issues/360) にコメント投稿する。
  - Thunderbird チームのリリース担当 Rob さん (@jfx2006) がパッチを拾って comm-l10n/ja に適用する。

## 6. hg.mozilla.org からのフォールバック

- l10n-central/ja から gecko-l10n へのフォールバック適用はプルリクエスト不要。直接コミットして同期する。
- comm-l10n/ja から gecko-l10n へのフォールバック適用も同様。以下のコマンドで取得できる。
  - `hg log -I ja`
  - `hg diff -c [rev]`
- コミット単位、コミットログもそのままコピーする。
  - part 1, 2 ... と分かれているものは、一つのコミットにまとめても良い。
- ja / ja-JP-mac の用語使い分けのためのフィルターの適用忘れに注意する。
- [spellcheck](https://github.com/mozilla-japan/gecko-l10n/tree/master/ja/extensions/spellcheck/hunspell) 辞書 ([en-US](https://hg.mozilla.org/mozilla-central/file/tip/extensions/spellcheck/locales/en-US/hunspell/)) も時々更新する。

## メモ

- クロスチャンネル対応のワークフロー構築 ([issue #84](https://github.com/mozilla-japan/gecko-l10n/issues/84)) より
  - Fluent (=L20n) に lot が対応していない (Rewrite lot https://github.com/mozilla-japan/lot/issues/5)
  - 本家で ja/ja-JP-mac を統合する動きがある。ja-JP-mac は Fluent 内部で ja-JP-macos として特例扱いになった。 ([Bug 1450656](https://bugzilla.mozilla.org/show_bug.cgi?id=1450656) 参照)。
- 2022 年 11 月に Thunderbird/SeaMonkey のリソースが gecko-strings から comm-l10n に移行した。Gecko バージョン 108.0 から。
- lot を使わずに ja / ja-JP-mac に対応することを検討中。([issue #344](https://github.com/mozilla-japan/gecko-l10n/issues/344))