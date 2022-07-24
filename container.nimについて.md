ここに何をしているかのコメントを書く。

- writeAllContainerState

- createContainer

- exitContainer

- setEnv

- createNamespaces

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

- startContainer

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
