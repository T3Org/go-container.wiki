## overlay file system

COWとは、ベースとなるファイルシステムを読み取り専用とし、ここに含まれるファイルに対する書き込みが発生したときに該当のファイルをコピーして書き込みを行う、という仕組みを持ったファイルシステムです。<br>
<br>

overlay file systemはこのCOWファイルシステム(unioning filesystem)です．<br>
※union file systemについて<a>https://ja.wikipedia.org/wiki/UnionFS</a>　<br>
overlay file systemにつてlinuxのカーネル文書の和訳<a>https://sites.google.com/site/kandamotohiro/linux/overlayfs-txt</a>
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
ここからはOverlayFileSystemで以下のDockerfileのようなコンテナイメージを作り，そのイメージをルートファイルシステムとしてアプリケーションを実行する例を紹介します．<br>
まずはベースとなるLAYER1を作ります．ここはDockerのalpine:latestイメージを展開して作成していきます．
(Alpineとは C標準ライブラリとしてmusllibcを採用し，BusyBoxをベースに利用して構築されたLinuxディストリビューション)
```shell
# LAYER1
FROM alpine:latest

# LAYER2
RUN apk add --no-cache curl

ENTRYPOINT ["curl"]
```
<br>
続いてLAYER2.<br>
LAYER1 を先ほどのOverFileSystemのlowerdirとしてマウントし，curlをインストールします．このレイヤにはcurlのインストールで作成された差分ファイル(追加データ)のみが保存されます．<br>

```shell
$ LAYER1=$(mktemp -d)
$ mkdir $LAYER1/diff
$ CID=$(sudo docker container create alpine:latest)
$ sudo docker export $CID | tar -x -C $LAYER1/diff
$ sudo docker rm $CID
```
<br>
<br>
作成したレイヤ(LAYER1, LAYER2)を組み合わせたものがコンテナイメージとなります．下記のようにLAYER1, LAYER2をOverlayFSのlowerdirとしてコンテナイメージを用意し，これをルートファイルシステムとしてコンテナを作成し，アプリケーションを実行します．<br>

```shell
$ LAYER2=$(mktemp -d)
$ mkdir $LAYER2/{diff,work,merged}
$ sudo mount \
   -t overlay \
   -o lowerdir=$LAYER1/diff,upperdir=$LAYER2/diff,workdir=$LAYER2/work \
   overlay \
   $LAYER2/merged
$ sudo mount --bind /etc/resolv.conf $LAYER2/merged/etc/resolv.conf
$ unshare -r chroot $LAYER2/merged apk add --no-cache curl
$ sudo umount -R $LAYER2/merged
$ rm -rf $LAYER2/{work,merged}
```
<br><br>

OverlayFSを利用しても，コンテナごとにルートファイルシステムを用意する必要はありますが，ベースとなるコンテナイメージさえあればコンテナ内に含まれるファイルを“全て”用意コピーする必要はないため，ディスクスペースに無駄がなく起動時間も改善されます．

```shell 
$ CONTAINER=$(mktemp -d)
$ mkdir $CONTAINER/{diff,work,merged}
$ ROOTFS=$CONTAINER/merged
$ sudo mount -t overlay \
   -o lowerdir=$LAYER2/diff:$LAYER1/diff,upperdir=$CONTAINER/diff,workdir=$CONTAINER/work \
   overlay \
   $ROOTFS
$ sudo mount --bind /etc/resolv.conf $ROOTFS/etc/resolv.conf
$ ARGS="http://httpbin.org/uuid"
$ unshare \
   -uipr \
   --mount-proc \
   --fork \
   chroot $ROOTFS /bin/sh -c "mount -t proc proc /proc && exec curl $ARGS"

```

