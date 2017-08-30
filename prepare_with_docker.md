# Introduction | はじめに

Docker for Windows を使って環境構築する手順を説明します．

# Reference | 参考文献

- [Docker ドキュメント日本語化プロジェクト — Docker\-docs\-ja 1\.13\.RC ドキュメント](http://docs.docker.jp/index.html)

# Requirements | 要件

- Computer
  - Enable VT-x Virtualization with BIOS setting
- Windows 10 Pro (64 bit), or higher grade OS
  - Enable Hyper-V platform (Hypervisor and Service)
  - Install [Docker for Windows](https://docs.docker.com/docker-for-windows/install/)
    - I recommend to install **stable** version
- Windows 10 Home (64 bit), or lower grade OS
  - Install [Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/)
    - It automatically install VirtualBox

それ以外に，HTK, SRILMのtarアーカイブが必要です．ユーザ登録等が必要になるため，各自でダウンロードをしてください．

- [HTK](http://htk.eng.cam.ac.uk/download.shtml)
  - HTK-3.4.1.tar.gz
  - HTK-samples-3.4.1.tar.gz
- [SRILM](http://www.speech.sri.com/projects/srilm/download.html)
  - srilm-1.7.2.tar.gz

# Install | インストール

まず，PowerShellまたはコマンドプロンプト（cmd.exe）で作業用のフォルダを開く．
例えば，`C:\Users\(your userid)\Documents\OUSLP`など．

PowerShellの場合：
~~~ powershell
cd $home/Documents/OUSLP
~~~

cmd.exeの場合：
~~~ cmd
cd /D %USERPROFILE%\Documents\OUSLP
~~~
> 参考：`/D`はドライブも変更するためのオプションです．

続いて，必要なファイルを作業フォルダの直下に配置する．

- Dockerfile
- HTK-3.4.1.tar.gz
- HTK-samples-3.4.1.tar.gz
- srilm-1.7.2.tar.gz

最後に`docker`コマンドで環境を作成する．途中でダウンロードをするためネットワーク接続が必要です．
なお，環境によりますが20～30分は時間がかかります．

~~~ cmd
dokcer build -t ouslp/ouslp:2017 .
~~~

> 参考：最後のドット（現在のディレクトリ）を忘れずに．指定したディレクトリの Dockerfile を読みに行く．
> `-t xxxx`は名前を付けているだけなので適当に変えても良い

# Run

`docker`コマンドを使って起動する．いくつかの起動方法を紹介する．
なお，`-it`オプションは`-i (interactive)`と`-t (pseudo-terminal)`の2つのオプションを意味しており，
`--rm (remove when exit)`は1つのオプションである．

## bashを起動

``` cmd
docker run -it --rm  ouslp/ouslp:2017 /bin/bash
```

## bashを起動（ローカルディスクを共有）

起動時にWindows側で Notification が出るので Share it を選択する．

PowerShellの場合：
``` powershell
docker run -it --rm -v $home/Documents:/work ouslp/ouslp:2017 /bin/bash
```

cmd.exeの場合：
``` cmd
docker run -it --rm -v %USERPROFILE%/Documents:/work ouslp/ouslp:2017 /bin/bash
```

> 参考：Windowsの`$home/Documents`を，仮想化OS内の`/work`ディレクトリにマウント

> Trouble Shooting: Share it を選択してもそのまま止まってしまう場合は，
> Windows右下のタスクバーでDockerアイコンを右クリック --> Settings --> Share から`C:`にチェックを入れておくとよい． 
