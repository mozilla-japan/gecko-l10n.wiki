# L10n 作業環境のセットアップ

2024 年 8 月現在、Gecko ver 129.0 以降の作業環境について。

## 必要なもの

ご自分の Github アカウントを用意し、以下のツールをインストールしておいてください。

- [git](https://git-scm.com/)
- [python](https://www.python.org/) 3.10 以降
- [compare-locales](https://pypi.org/project/compare-locales/) (Python パッケージ) [*1](#脚注)
- お好みのテキストエディタ―

## ディレクトリー構成

```
/mozl10n
  |- /lot-conv (clone)
  |  |- /gecko-l10n (fork)
  |     |- /ja
  |
  |- /firefox-l10n-source (clone)
  |
  |- /thunderbird-l10n-source (clone)
  |
  |- /seamonkey-central-l10n (clone, gitlab)
     |- /en-US/suite
```

1. まず、作業用のルートディレクトリーを作成します。(ここでは `mozl10n`) 
```
> mkdir mozl10n
> cd mozl10n
```

2. 以下の各ソースのリポジトリーをクローンしてください。[*2](#脚注)
  - [marsf/lot-conv](https://github.com/marsf/lot-conv) : ja/ja-JP-mac への変換スクリプト
  - [mozilla-l10n/firefox-l10n-source](https://github.com/mozilla-l10n/firefox-l10n-source) : Firefox および共通モジュールの l10n ソース
  - [thunderbird/thunderbird-l10n-source](https://github.com/thunderbird/thunderbird-l10n-source) : Thunderbird の l10n ソース
  - (任意) [seamonkey-project/seamonkey-central-l10n](https://gitlab.com/seamonkey-project/seamonkey-central-l10n) : SeaMonkey の l10n ソース [*3](#脚注)
```
> git clone https://github.com/[gh-account]/[repo].git
```

3. 作業用に、この mozilla-japan/gecko-l10n リポジトリーをご自分の Github アカウントにフォークしてください。 [*4](#脚注)
  - [mozilla-japan/gecko-l10n](https://github.com/mozilla-japan/gecko-l10n)

4. gecko-l10n をローカルの `/mozl10n/lot-conv` の下にクローンします。
```
> cd lot-conv
> git clone https://github.com/[your-account]/gecko-l10n.git
```

5. リモートのフォーク元を `upstream` としてセットしておきます。(最初のみ)
```
> cd gecko-l10n
> git remote add upstream https://github.com/mozilla-japan/gecko-l10n.git
> git fetch upstream
> git rebase upstream/master
```

6. 完了です。各ソースの差分を確認し、gecko-l10n のリソースを更新した上で作業してください。
```
> git checkout master
> git fetch upstream
> git merge upstream/master
> git checkout -b [working_branch]
```

### 脚注

*1: pip (Python package manager) でインストールします: 
```
> pip install compare-locales
```

*2: 参照: [Gihub リポジトリーをクローンする](https://docs.github.com/ja/repositories/creating-and-managing-repositories/cloning-a-repository)

*3: SeaMonkey の en-US および他の言語の l10n ソースをすべて含む GitLab のリポジトリーです。

*4: 参照: [Gihub リポジトリーをフォークする](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo?tool=webui)
