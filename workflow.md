現在、日本語版のデスクトップ製品は [Pontoon](https://pontoon.mozilla.org/ja/)ではなく、[firefox-l10n](https://github.com/mozilla-l10n/firefox-l10n) 等へのプルリクエストによってリソースを更新している。
1. en-US との差分を確認し、gecko-l10n リポジトリーの ja / ja-JP-mac 共通リソースを更新
2. [lot-conv.py](https://github.com/marsf/lot-conv) でコンバートして ja, ja-JP-mac それぞれのリソースを生成
3. firefox-l10n / thunderbird-l10n にプルリクエスト

## 1. 作業対象のリポジトリー

- 製品のローカライズは、以下の en-US リポジトリーを対象に作業する。
- リポジトリーはクロスチャンネル共用で Release, Beta, Nightly (Daily) のリソースが含まれる。
  - バージョンが上がると、旧 Release バージョンの不要になった分が削除される。

### Firefox, Toolkit, Devtools 他
- https://github.com/mozilla-l10n/firefox-l10n-source
- /browser, /dom, /toolkit, /devtools, /netwerk, ...

### Thunderbird
- https://github.com/thunderbird/thunderbird-l10n-source
- /mail, /calendar, /chat

### SeaMonkey
- https://gitlab.com/seamonkey-project/seamonkey-central-l10n/-/tree/main/en-US/suite (GitLab)
- /suite

## 2. 更新作業

- [compare-locales](https://github.com/mozilla/compare-locales) や `git diff` 等で対象バージョンの差分を確認し、リソースを更新、翻訳する。
  - `git diff -r [rev] --merge-base`
- 反映先のリポジトリーが異なるため、Firefox/Toolkit/Devtools と Thunderbird の更新を分けること。
- 作業対象は en-US のバグ単位ではなく、作業時点の最新リビジョンを基準としてファイル単位またはディレクトリー単位で更新する。

## 3. gecko-l10n へのコミット

- 2026 年 8 月現在、約 2 週間サイクルでバージョンが上がるため、2 週間に 1 回以上の更新を推奨する。
- 作業内容と対象リビジョンを [ja.fxtb.status](https://github.com/mozilla-japan/gecko-l10n/blob/master/ja.fxtb.status) に追記する。
- コミットログは、Beta 以降のバージョンを対象として記述する。
  - 例： `129.0+: sync browser, devtools with en-US rev:1234abcd (2024-07-05)`
  - バージョン部分は Beta 129.0 以降 (Nightly 130.0 を含む) ということで、「+」を付ける。
  - 日付部分は firefox-l10n-source 等ソースの [commit date](https://github.com/mozilla-l10n/firefox-l10n-source/commits/main/)。

## 4. プルリクエスト

- 更新作業は gecko-l10n への Pull request 制とし、できるだけレビュー受ける。
- compare-locales や lot-proof.py でエラーが無いかチェックする。

## 5. 本家 l10n へのプルリクエスト

gecko-l10n でのレビュー・マージ完了後、[lot-conv.py](https://github.com/marsf/lot-conv) で ja / ja-JP-mac にコンバートしたものを、レビュアー (`@marsf`) が本家 l10n リポジトリー (firefox-l10n, thunderbird-l10n) に Pull request する。

### Firefox / Toolkit / Devtools 他

- https://github.com/mozilla-l10n/firefox-l10n/

### Thunderbird

- https://github.com/thunderbird/thunderbird-l10n

### SeaMonkey

- https://gitlab.com/seamonkey-project/seamonkey-central-l10n

## 6. 本家 l10n リポジトリーからのフォールバック

- 本家 *-l10n/ja から gecko-l10n へのフォールバック適用はプルリクエスト不要。直接コミットして同期する。
  - `git log -- ja`
  - `git diff -r [rev]`
- フォールバックのコミットログは、`fallback-mozilla:` または `fallback-thunderbird:` に続けて元のコミットログをコピーする。
  - part 1, 2 ... と分かれているものは、一つのコミットにまとめても良い。
- ja / ja-JP-mac の用語使い分けのためのフィルター (```@@Word@@```) の適用忘れに注意する。
- [spellcheck](https://github.com/mozilla-japan/gecko-l10n/tree/master/ja/extensions/spellcheck/hunspell) 辞書 ([en-US](https://hg.mozilla.org/mozilla-central/file/tip/extensions/spellcheck/locales/en-US/hunspell/)) も時々更新する。

## メモ

- ~クロスチャンネル対応のワークフロー構築 ([issue #84](https://github.com/mozilla-japan/gecko-l10n/issues/84))~ より
  - ~Fluent (=L20n) に lot が対応していない (Rewrite lot https://github.com/mozilla-japan/lot/issues/5)~
  - 本家で ja/ja-JP-mac を統合する動きがある。ja-JP-mac は Fluent 内部で ja-JP-macos として特例扱いになった。 ([Bug 1450656](https://bugzilla.mozilla.org/show_bug.cgi?id=1450656) 参照)。
- ~2022 年 11 月に Thunderbird/SeaMonkey のリソースが gecko-strings から comm-l10n に移行した。Gecko バージョン 108.0 から。~
- lot を使わずに ja / ja-JP-mac に対応することを検討中。([issue #344](https://github.com/mozilla-japan/gecko-l10n/issues/344))
- 2024 年 7 月にすべてのリソースが hg.m.o から Github のリポジトリーへ移行した。Gecko バージョン 129.0 から。
  - l10n-central から firefox-l10n 移行への対応 ([issue #436](https://github.com/mozilla-japan/gecko-l10n/issues/436))
  - 移行に伴い、コンバートを旧 [lot](https://github.com/mozilla-japan/lot/) から [lot-conv.py / lot-proof.py](https://github.com/marsf/lot-conv) に切り替えた。
