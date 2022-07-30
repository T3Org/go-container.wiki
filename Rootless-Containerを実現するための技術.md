## なぜRootless Containerが登場したのか？

- コンテナに不正アクセスされても攻撃者はホスト上のroot権限を取得できないようにするため。

- 複数の非rootユーザーが同じマシンでコンテナを実行できるようにするため。

Linuxカーネルのユーザ名前空間で通常ユーザが新しいユーザ名前空間を作ることができる機能がある。新しいユーザー名前空間を作成してその名前空間に入ると、当該ユーザーはその名前空間におけるrootとなり、機能するコンテナの生成に必要な権限のほとんどを取得できる。

## cgroupsの設定について

cgroupsとは、Linux control groupの略で、様々な種類のリソースの種類を制限できる技術のこと。
ただし、カーネルのcgroupsインターフェイスは通常「/sys」(root所有ディレクトリ)にある疑似ファイルシステムを介して提供されるため、非rootユーザーはcgroupsにアクセスできない。

2つのアプローチがある。

cgroups V2
cgroupsの新しいカーネル実装で、非rootユーザーへのアクセス許可の委任をサポートします。ただしcgroups V2ではV1用に実装されたコントローラ(devices、net_cls、net_prioなど)の一部しかサポートしていないのが難点です。

PAMモジュール
LXCによるもう1つの解決策がpam_cgfs.soのインストールです。pam_cgfs.soは、非rootユーザーがcgroupsを認証・管理できるようにするPluggable Authentication Module([PAMモジュール](https://en.wikipedia.org/wiki/Pluggable_authentication_module))です。

## cgroup2を有効化

```
sudo mount -t cgroup2 cgroup2 /sys/fs/cgroup/
```

To boot the host with cgroup v2, add the following string to the GRUB_CMDLINE_LINUX line in /etc/default/grub and then run sudo update-grub.

```
systemd.unified_cgroup_hierarchy=1
```

## cgroup2でrootlessに設定変更する方法

cgroup v1では、設定した制限を超過するとプロセスがいきなり殺される。

cgroup v2ならプロセスを殺さずに実メモリ占有量を抑えられる。

### 一般ユーザーが書き込み（操作）できるCGroupツリーを作成する

```
ubuntu@container:~$ systemd-run --user --scope /bin/bash
Running scope as unit: run-r90e5239cfc6b4bd8b560c0793a307dc7.scope
```

UIDの場合、1回設定するとread only variableになってしまう。

```
export UserID=$$
```

hogeは適当な名前。

```
export CGROUPDIR=/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/hoge.scope
```

hoge.scopeの場合、hogeがユニット名になる。

-u(Run under the specified unit name)--user(Run as user unit), --scope(Run this as scope rather than service), -p(Set service or scope unit property)

```
systemd-run --unit=myshell --user --scope -p "Delegate=cpu io memory pids" /bin/bash
```

app.slice内にhoge.scopeディレクトリが作られていることがわかる。

```
ls /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/hoge.scope/
```

書き込み可能なCGroupツリーとして作成されて、そこに所属するbashのプロンプトが現れる。

```
systemctl --user status hoge.scope
```

サブツリーを作り、bashを移動する

```
export CGROUPDIR=/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope
```

```
mkdir /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree1
```

まだ何も書かれていない

```
cat /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree1/cgroup.procs
```

tree1/cgroup.procsに現在のプロセスを書き込む

```
echo $$ > /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree1/cgroup.procs
```

tree1が生成されていることを確認。

```
systemctl --user status go-container.scope
```

サブツリー2を作り、新たなプロセスを生成する。

```
mkdir /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree2
```

100000秒sleepする。

```
bash -c 'echo $$ >　/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree2/cgroup.procs; sleep 100000' &
```

tree2のプロセスが生成されていることを確認。

```
systemctl --user status go-container.scope
```

CGroupコントローラーを追加

```
echo +pids +memory > /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/cgroup.subtree_control
```

追加されていることを確認。

```
cat /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree2/cgroup.controllers
```

リソース制限を書き加える

サブツリー2の最大メモリーを1MBに設定

```
echo 1M > /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree2/memory.high
```

1MBなので、1048576になっていることを確認。

```
cat /sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/go-container.scope/tree2/memory.high
```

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

## 参考記事

https://unit42.paloaltonetworks.jp/rootless-containers-the-next-trend-in-container-security/