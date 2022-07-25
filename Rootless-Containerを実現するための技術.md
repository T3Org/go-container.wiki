## ルートレスコンテナーに関する特別な考慮事項

[Products & Services](https://access.redhat.com/products/) > [Product Documentation](https://access.redhat.com/documentation)[Red Hat Enterprise Linux](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux) > [8](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8) > [コンテナーの構築、実行、および管理](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers) > 1.8. ルートレスコンテナーに関する特別な考慮事項

https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/8/html/building_running_and_managing_containers/con_special-considerations-for-rootless-containers_assembly_starting-with-containers

ルートレスコンテナーは、1024 未満のポート番号にアクセスできません。たとえば、ルートレスコンテナーの namespace 内では、コンテナーの httpd サービスからポート 80 を公開するサービスを開始しますが、この namespace の外部からはアクセスできません。

```
podman run -d httpd
```

ただし、そのポートをホストシステムに公開するには、コンテナーには root ユーザーのコンテナー環境を使用するルート権限が必要です。

```
sudo podman run -d -p 80:80 httpd
```