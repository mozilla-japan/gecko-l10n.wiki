## compare-locales の使い方

### コマンド
compare-locales _l10n.toml_  _l10n-base-dir_  _locale-code_

### 引数
1. _l10n.toml_ : プロジェクトの TOML または INI ファイル
2. _l10n-base-dir_ : l10n 作業の親ディレクトリー
3. _locale-code_ : ロケールコード。作業するロケールのトップディレクトリー

### 指定可能な toml ファイル

[Firefox](https://github.com/mozilla-l10n/firefox-l10n-source/tree/main/_configs):
* browser
* devtools-client
* devtools-shared
* toolkit
* mobile-android

[Thunderbird](https://github.com/thunderbird/thunderbird-l10n-source/tree/main/_configs):
* mail
* calendar

## 実行例
```
> cd gecko-l10n
> compare-locales ../../firefox-l10n-source/_configs/browser.toml ./ ja | more
```

1. _l10n.toml_: `../../firefox-l10n-source/_configs/browser.toml`  
2. _l10n-base-dir_: `./`  
3. _locale-code_: `ja`

### 実行ログ
```
ja
  browser/browser
    browser.ftl
        +urlbar-revert-button
        +urlbar-show-page-actions-button
    preferences/preferences.ftl
        WARNING: Missing term reference: -brand-short-name at line 10, column 1 for do-not-track-option-default-content-blocking-known
        WARNING: Missing term reference: -brand-short-name at line 54, column 1 for pane-experimental-title
  dom/chrome
    appstrings.properties
        +serverError
    layout/css.properties
        +PEImportantDeclError
  toolkit/toolkit
    global/antiTracking.ftl
        // add and localize this file
    pdfviewer/viewer.ftl
        -pdfjs-editor-new-alt-text-disclaimer
        +pdfjs-editor-new-alt-text-disclaimer1
ja:
warnings          2
missing           6
missing_w        67
obsolete          1
changed       11332
changed_w     64025
unchanged      1294
unchanged_w    6311
keys            426
89% of entries changed
```

### 差分の適用

上記 compare-locales のログを確認しながら、作業対象のファイルに対して以下のように更新・修正する。

* `+` 記号の付いたものを追加する
* `-` 記号の付いたものを削除する
* `// add and localize this file` はファイルそのものを追加する
* `ERROR:` は修正する
* `WARNING:` は必要に応じて修正するが、基本的に無視してよい

注意: ソースファイルのコメント部分の差分は含まれないので git diff の出力等を参照すること。