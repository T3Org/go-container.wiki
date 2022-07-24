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

- getContainerPid

- stopContainer

- forceStopContainer
