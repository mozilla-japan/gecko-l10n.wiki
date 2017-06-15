### hg.mozilla.org 向け環境設定

hg.mozilla.org に push できるようにするための環境設定メモです:

* OS は Windows10 64bit です。
* SSH は Microsoft の OpenSSH 0.0.14 以降が使えてます。(pageant 不要)
* https://github.com/PowerShell/Win32-OpenSSH/releases

* Mozilla 用の SSH Keys と LDAP パスワードは [login.mozilla.com](https://login.mozilla.com/) で管理できます。
* SSH Key には、ssh-keygen コマンドで作成される id_rsa.pub や Putty keygen などで作った時にダイアログに表示された authorized_keys (長い1行のもの) を貼り付けます。

* ~/mercurial.ini  (※グローバル設定。個別のリポジトリで異なる場合は hgrc に書く)
```
[ui]
username = Masahiko Imanaka <chimantaea_mirabilis@yahoo.co.jp>
editor = mery.exe
ssh = C:\OpenSSH-Win64\ssh.exe -C -l chimantaea_mirabilis@yahoo.co.jp
```

* ~/.ssh/config
```
Host hg.mozilla.org
User chimantaea_mirabilis@yahoo.co.jp
```

* ~/.ssh/known_hosts (Mozilla 側のサーバー移転で更新が必要になることがあります)
```
hg.mozilla.org,63.245.215.25 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGuRsL+/OrvIekv3iBST1zdVBLBuh/DMIj+ZN72N9a0g
63.245.215.102 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGuRsL+/OrvIekv3iBST1zdVBLBuh/DMIj+ZN72N9a0g
```

* ~/.ssh/id_rsa
```
(略)
```

* 各リポジトリの .hg/hgrc (l10n-central/ja の場合)
```
[paths]
default = https://hg.mozilla.org/l10n-central/ja/
default-push = ssh://hg.mozilla.org/l10n-central/ja/

[extensions]
hgext.graphlog =
color =
```