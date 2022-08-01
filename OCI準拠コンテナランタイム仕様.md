# OCIとは

OCI(Open Container Initiative)とは、「コンテナ」のフォーマットの業界標準策定を目的として設立された組織。

# ランタイムの仕様

## フック(関数)の定義

_**createRuntimeとcreateContainerの違いがわからん。名前空間のランタイムとコンテナってなんだ？**_

|名前|名前空間|いつ|
|:----|:----|:----|
|createRuntime|ランタイム|作成操作中、ランタイム環境が作成された後で、pivot_rootの前。|
|createContainer|コンテナ|作成操作中、ランタイム環境が作成された後で、pivot_rootの前。|
|startContainer|コンテナ|開始操作が呼び出された後で、ユーザー指定のプログラムが実行される前。|
|poststart|ランタイム|ユーザー指定の処理が実行された後で、開始操作の前。|
|poststop|ランタイム|コンテナーが削除された後で、削除操作の前。|

## サポートするべき操作

### コンテナの状態

コンテナの状態確認は、この形式でないといけない。

| タグ        | 型                 | 説明                                                                               | 
| ----------- | ------------------ | ---------------------------------------------------------------------------------- | 
| ociVersion  | 文字列、必須       | ランタイム仕様のバージョン。                                                       | 
| id          | 文字列、必須       | ホスト全体で一意でなくても良いが、被らないようにする値。                           | 
| status      | 文字列、必須       | コンテナの実行時の状態。creating、created、running、stoppedの4つの状態が存在する。 | 
| pid         | int、必須          | createかrunningの時に必要となる。                                                  | 
| bundle      | 文字列、必須       | バンドルディレクトリへの絶対パス                                                   | 
| annotations | マップ、オプション | 注釈のリスト                                                                       | 


サンプル：

```json
{
    "ociVersion": "0.2.0",
    "id": "oci-container1",
    "status": "running",
    "pid": 4422,
    "bundle": "/containers/redis",
    "annotations": {
        "myKey": "myValue"
    }
}
```

### create

コンテナの作成。このコマンドは、いちいち打ってられないので、「こんなコマンドが来ても対応できるようにする」ぐらいの認識。

```
create <container-id> <path-to-bundle>
```

### start

コンテナの開始。

```
start <container-id>
```

### kill

`<signal>`は、Dockerの場合、デフォルトがSIGKILL。そのままシグナルを殺す。

```
kill <container-id> <signal>
```

### delete

コンテナの削除

```
delete <container-id>
```

# config.jsonとは

OCIが決めた低レベルなコンテナの設定を保存するjsonファイルのこと。

## config.jsonの仕様について

実装できそうで必要そうなものを書いていく。

参考URL：https://github.com/opencontainers/runtime-spec/blob/main/config.md

### 仕様バージョン

ociVersion(文字列、必須)

```json
"ociVersion": "0.1.0"
```

### root

path(文字列、必須)：コンテナーのルート ファイルシステムへのパスを指定。

```json
"root": {
    "path": "rootfs"
}
```

### process

processタグのcwdは必須。

cwd(文字列、必須) は、実行可能ファイルに設定される作業ディレクトリ。この値は絶対パスでなければならない。

## 実際に試してみた記事

簡単な bundle のサンプルを作り、コンテナランタイム runc を用いて動作を見てみた。

https://zenn.dev/nokute/articles/0a2cfe8ebcd6c7636a0d
