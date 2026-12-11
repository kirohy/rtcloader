# rtcloader

OpenRTM managerへのRTCのロードと、複数のRTCを共有実行コンテキストで動かすための設定を行う。JAXON全身操縦の起動では、`load.py` が制御RTCをロードし、`serialize.py` が共有実行コンテキストにまとめて有効にする。

## 依存関係

Melodicでは `catkin_virtualenv` がPython 2環境を作り、`requirements.txt` の `pkgconfig` をインストールする。Noeticではシステムの `python3-pkgconfig` を使用する。

## load.py
指定したOpenRTM manager（`rtcd`）にモジュールをロードしてRTCを生成する。

```xml
<node pkg="rtcloader" type="load.py" name="load" args="hrpsys-base/RobotHardware localhost:2810">
  <rosparam>
    execution_context:
      type: "PeriodicExecutionContext"
      rate: 500
    instance_name: RobotHardware0
    config_file: $(find hrpsys_ros_bridge)/models/SampleRobot.conf
    profiles:
      name1: value1
      name2: value2
  </rosparam>
</node>
```

### 引数
1. ロードするモジュール（`パッケージ名/モジュール名`）
2. 接続するmanager（`ホスト名:ポート番号`）

### ROSパラメータ

- `execution_context/type` と `execution_context/rate` で実行コンテキストの型と実行周波数（Hz）を指定する。
- `instance_name` でRTCのインスタンス名を指定する。省略時はモジュール名を使う。
- `config_file` と `profiles` で設定ファイルとRTC生成時の設定値を指定する。

## serialize.py

`instance_names` の最初のRTCが所有する実行コンテキストに、残りのRTCを指定順に追加する。その後、共有実行コンテキストで全RTCを有効にする。`rtmlaunch.py` の `<rtactivate>` は各RTCが所有する実行コンテキストを対象にするため、共有実行コンテキストでの有効化はこのスクリプトが行う。

```xml
<node name="serialize" pkg="rtcloader" type="serialize.py" output="screen" args="localhost:2810">
  <rosparam>
    instance_names: ["RobotHardware0","seq","sh","kf","rmfo","ast","co","el","log"]
  </rosparam>
</node>
```

### 引数
1. 接続するmanager（`ホスト名:ポート番号`）

### ROSパラメータ

- `instance_names` にRTCのインスタンス名を実行順で指定する。リストには1件以上必要。
