Welcome to the go-container wiki!

## サーバ仮想化とは？

「サーバ仮想化」とは、物理サーバに複数の仮想サーバを構築できる仕組みのことを言う。

## コンテナの実体

**コンテナとは、様々なリソースが隔離されたプロセスのこと。**

では、どうやって隔離しているのか？

## コンテナを構成する技術達

### **pivot_root(chroot)**

例えば、あるユーザーのホームディレクトリに作成した「/home/name/container_dir」といったディレクトリにchrootすると、**プログラムはそこを起点としてファイルの作成や読み込みといった動作を行うようになる**。

ルートディレクトリとは、装置やシステム全体の最上位のディレクトリのこと。つまり、システムのルートディレクトリを指定したディレクトリに変更するコマンドである。

試してみよう！

```

```

### **unshare**

ホストOSや他のコンテナを見れないようにするコマンド。Namespace(名前空間)という概念があり、新しくPID(プロセスID)やホスト名を作ったりできる。

試してみよう！

```

```

### **cgroup**

CPUやメモリ、ディスクなどのリソースを制限する機能。決められたファイルに値を書き込むと設定できる。

試してみよう！

```

```

### **Capability**

ファイルやプロセスの権限を設定できる仕組み。例えば、1024以下のポート番号をListenする場合は、特権が必要になるが、setcapでCapabilityを付与することで起動できるようになったりする。

### **seccomp**

secure computing modeの略で、mkdirなどのシステムコール(コマンド)を制限できる機能。
もし Capability を破られて特権が必要なシステムコールが呼び出されても seccomp で防ぐことができる。

### AppArmor

Linux Security Module (LSM)の一つの機能でアプリケーションごとにファイルアクセスやシステムコールの制限ができる。

## なぜDockerが開発の主流になっているのか？

1. イメージ(実行環境)をダウンロード・共有できる。

2. コンテナの設定をコードで書けるので同じ環境を共有できる。


## cgroup2を有効化

```
sudo mount -t cgroup2 cgroup2 /sys/fs/cgroup/
```

To boot the host with cgroup v2, add the following string to the GRUB_CMDLINE_LINUX line in /etc/default/grub and then run sudo update-grub.

```
systemd.unified_cgroup_hierarchy=1
```

## cgroup2でrootlessに設定変更する方法

https://github.com/lxc/lxc/issues/3206#issuecomment-562849663

