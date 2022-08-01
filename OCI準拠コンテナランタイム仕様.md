# OCIとは

OCI(Open Container Initiative)とは、「コンテナ」のフォーマットの業界標準策定を目的として設立された組織。

# ランタイムの仕様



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
