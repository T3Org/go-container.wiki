## なぜRootless Containerが登場したのか？

- コンテナに不正アクセスされても攻撃者はホスト上のroot権限を取得できないようにするため。

- 複数の非rootユーザーが同じマシンでコンテナを実行できるようにするため。

Linuxカーネルのユーザ名前空間で通常ユーザが新しいユーザ名前空間を作ることができる機能がある。新しいユーザー名前空間を作成してその名前空間に入ると、当該ユーザーはその名前空間におけるrootとなり、機能するコンテナの生成に必要な権限のほとんどを取得できる。

## cgroupsの設定について

cgroup v1では、PAMで設定する。

cgroup v2では、デフォルトで設定できるようになっている。

## ルートレスコンテナーに関する特別な考慮事項

[Products & Services](https://access.redhat.com/products/) > [Product Documentation](https://access.redhat.com/documentation)[Red Hat Enterprise Linux](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux) > [8](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8) > [コンテナーの構築、実行、および管理](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers) > 1.8. ルートレスコンテナーに関する特別な考慮事項

https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers/con_special-considerations-for-rootless-containers_assembly_starting-with-containers

ルートレスコンテナーを実行するユーザーには、ホストシステムでユーザー ID およびグループ ID の範囲として実行する特別な権限が付与されます。ただし、ホストのオペレーティングシステムに対する root 権限はありません。

ルートレスコンテナーは、1024 未満のポート番号にアクセスできません。たとえば、ルートレスコンテナーの namespace 内では、コンテナーの httpd サービスからポート 80 を公開するサービスを開始しますが、この namespace の外部からはアクセスできません。

```
podman run -d httpd
```

⚠️ 危険：コンテナのポートをホストシステムに公開するには、ルート権限が必要です。

```
sudo podman run -d -p 80:80 httpd
```

ユーザーがポート 80 にバインドできるようにするには、次のコマンドを実行。

```
# echo 80 > /proc/sys/net/ipv4/ip_unprivileged_port_start
```