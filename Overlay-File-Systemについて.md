## overlay file system

COWとは、ベースとなるファイルシステムを読み取り専用とし、ここに含まれるファイルに対する書き込みが発生したときに該当のファイルをコピーして書き込みを行う、という仕組みを持ったファイルシステムです。<br>
<br>

overlay file systemはこのCOWファイルシステム(unioning filesystem)です．<br>
<br>
Overlay File systemは２つのディレクトリを重ね合わせてひとつのディレクトリとして見せるファイルシステムで，以下のディレクトリで構成される．<br>
<br>
- lowerdir　下位に位置するディレクトリでファイルシステムのベースとなるディレクトリ．このディレクトリは読み取り専用．<br>
- upperdir　上位に位置するディレクトリで，lowerdirに対して新規作成，変更，削除されたファイルが書き出されるディレクトリ．<br>
- merged lowerdirとupperdir結合されたディレクトリで，OverlayFileSystemをマウントしたプロセスでは，作業者が閲覧するのはこのディレクトリとなる． <br>
- work OverlayFileSystemの内部で使用される作業用ディレクトリ．<br>

OverlayFilkeSystemは通常のファイルシステム同様、mountシステムコールやmountコマンドで操作します。 以下はmountコマンドでOverlayFileSystemを利用する例です。<br>


```shell
sudo mount 
   -t overlay \
   -o lowerdir=/path/to/base,upperdir=/path/to/upper/diff,workdir=/path/to/upper/work \
   overlay \
   /path/to/upper/merged
```

## OverlayFileSystemを利用したコンテナイメージの作成

Dockerコンテナを作成作成する際にそのベースファイルとなるDockerイメージはOverlayFileSystemのようにレイヤを重ね合わせた形で提供されている．<br>
ベースとなるOSレイヤ，<br>
そこにアプリケーションに必要なツールやライブラリをインストールしたレイヤ，<br>
さらにアプリケーションをインストールしたレイヤ，<br>
など、複数のレイヤを重ね合わせてDockerイメージとなります．<br>
<br><br><br>


