ここに何をしているかのコメントを書く。

- writeAllContainerState

- createContainer

- exitContainer

- setEnv

```
# 環境変数を設定する
proc setEnv(envs: seq[string]) =
  # envを読み取る
  for env in envs:
    let
      # =で分割
      envSplit  = env.split("=")
    # 長さが2出ないならエラー
    if envSplit.len != 2:
      exception(fmt "Error: config.env is invalid {envs}")

    let
      # 配列に追加
      name = envSplit[0]
      value = envSplit[1]
    setenv(name, value, 1)
```

- createNamespaces

```
# 名前空間を作成
proc createNamespaces(networkMode: NetworkMode) =
  # UTS(ホスト名と NIS ドメイン名), IPC(プロセス間通信), PID(プロセスID), NS(マウントポイント)を作成
  var flags = CLONE_NEWUTS or CLONE_NEWIPC or CLONE_NEWPID or CLONE_NEWNS

  # ネットワークモードで
  case networkMode:
    # noneとブリッジのとき、
    of NetworkMode.none, NetworkMode.bridge:
      # NET(ネットワークデバイス、スタック、ポートなど)を作成
      flags = flags or CLONE_NEWNET
    else:
      # なし
      discard
  
  # unshareで名前空間を作成
  unshare(flags)
```

- execContainer(yep, 213行)

```
127:containersDir　= 
130:containerId = ランダムな文字列
132:NetworkMode.bridge: "bridge"
134:lockedNetworkStatePath（/var/run/nicoru/network_state.json.lock）が存在するかを判定している間、sleepを500する。
137:networkStatePath(/var/run/nicoru/network_state.json)が存在する場合、lockedNetworkStatePathに置き換える。

140:isLocked = isLockedNetworkStateFile関数(lockされたファイルかを判定する)にnetworkStatePathを入力。


ブリッジモードの時、
新しいネットワークインターフェースを作るためには、
- コンテナID
- vethの名前
- 仮想ブリッジの名前
- ブリッジモードかどうかのフラグ

が必要になる。



```

- runContainer

```
proc runContainer*(settings: RuntimeSettings,
                   cgroupSettings: CgroupsSettgings,
                   repo, tag, containersDir: string,
                   portPair: Option[PublishPortPair],
                   command: seq[string]) =

  # config.jsonから設定を取得
  var config = settings.createContainer(
    repo,
    tag,
    containersDir,
    cgroupSettings,
    command)

  # ルートユーザの場合、
  if isRootUser():
    # コンテナ実行
    execContainer(settings, config, portPair, containersDir)
  else:
    # TODO: Add Root-less mode
    echo "Error: You need to be root to run nicoru."
```

- startContainer

```
proc startContainer*(settings: RuntimeSettings,
                     portPair: Option[PublishPortPair],
                     containersDir:string,
                     containerId: ContainerId) =

  # config.jsonから設定を読み込む
  var config = getContainerConfig(containersDir, containerId)

  # ローカルからイメージを取得する
  let imageId = settings.getImageIdFromLocal(config.repo, config.tag)
  # イメージIDが0の場合、config.jsonから取得する
  if imageId.len > 0:
    config.imageId = imageId
  else:
    echo "Error: Not found image in local"
    quit()

  # jsonにコンテナIDが存在する場合、chdirする
  if dirExists(containersDir / $config.containerId):
    chdir(containersDir / $config.containerId)
  else:
    echo fmt "Error: No such container: {config.containerId}"
    quit()

  # ルートユーザの場合、
  if isRootUser():
    # Normal mode
    execContainer(settings, config, portPair, containersDir)
  else:
    # TODO: Add Rootless mode
    echo "Error: You need to be root to run nicoru."
```

- writeContainerLog

```
proc writeContainerLog*(containersDir: string, containerId: ContainerId) =
  # コンテナIDからコンテナが存在するか確認する
  if isExistContainer(containersDir, containerId):
    let
      containerDir = containersDir / $containerId
      # ログファイルのパスを取得する
      logFilePath = containerDir / "logfile"
    # ログファイルの中身を表示する
    echo readFile(logFilePath)
```

- getContainerPid

```
proc getContainerPid(containersDir: string, containerId: ContainerId): Pid =
  let
    # コンテナIDのフォルダのパスを取得する
    path = containersDir / $containerId / "pid"
    # ファイルの中身を読み取る
    pidStr = readFile(path)

  # 数値に変換する
  result = Pid(pidStr.parseInt)
```

- stopContainer

forceStopContainerも同じコード

コンテナIDからプロセスIDを取得し、プロセスをkillする。

```
# コンテナ停止
proc stopContainer*(containersDir: string, containerId: ContainerId) =
  # コンテナIDからプロセスIDを取得する
  let pid = getContainerPid(containersDir, containerId)

  # プロセスを終了しない場合、エラー
  if kill(pid, SIGTERM) != 0:
    raiseOSError(osLastError())
  else:
    # 停止を表示する
    echo fmt "Stoped container: {containerId}"
```
