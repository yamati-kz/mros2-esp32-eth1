# mros2-esp32 PR 27 動作確認手順書（Jazzy / ESP-IDF v5 / Docker）

作成日：2026年12月28日

このブランチ `ethernet-jazzy` は、`ethernet-spi` から分岐し、mROS-base/mros2-esp32の `main`（2026年12月28日時点、`d719064`）を取り込んだ作業用ブランチです。`ethernet-spi` は変更せずに残します。mros2 PR 67は含まないので、手順4-1で適用します。

## 1. 目的と進め方

mROS-base/mros2-esp32の最新の `main` でJazzyとの双方向通信をWi-Fiで確認し、そのあと同じ環境にEthernet（W5500）の実装を載せて確認します。先にWi-Fiで通しておくと、失敗したときにJazzy側の問題かEthernet側の問題かを切り分けられます。

高瀬先生の[12月22日のコメント](https://github.com/mROS-base/mros2-esp32/pull/27)の依頼は、最新の `main` を基にEthernet実装を更新し、PRとして出すことです（PR 27の更新でも新規PRでも可）。

| テスト | 通信 | 使うコード | 合格の条件 |
| --- | --- | --- | --- |
| 1 | Wi-Fi | 最新の `main` ＋ [mros2 PR 67](https://github.com/mROS-base/mros2/pull/67) | ESP32とJetsonの両方で受信ログが出る |
| 2 | Ethernet（W5500） | テスト1 ＋ [mros2-esp32-eth1 の ethernet-jazzy](https://github.com/yamati-kz/mros2-esp32-eth1/tree/ethernet-jazzy) | 同上 |

注意点は2つあります。

- **Jazzyにはmros2 PR 67が必要です。** 12月28日時点で未マージです。PR 67の報告では、これがないとJazzyのノードをまったく発見できません。
- **PR 27のブランチは、そのままではEthernetのテストに使えません。** ルートの `CMakeLists.txt` にEthernetのソースが登録されていないためです。登録済みの `ethernet-spi` から分岐した、このブランチを使います。

この手順のうちGit操作（取得、PR 67の適用、`ethernet-jazzy` のマージ）は、12月28日に新しいクローンで実行し、コンフリクトなしを確認しました。Dockerでのビルド、書き込み、通信は未確認です。

## 2. 構成と準備するもの

```mermaid
flowchart LR
  L["Lenovo（Ubuntu 24.04）<br/>Docker：ESP-IDF v5.5.7<br/>ビルド・書き込み・ログ表示"]
  E["ESP32<br/>mros2-esp32 echoback_string"]
  R["ルーター<br/>DHCP・同じLAN"]
  J["Jetson Orin<br/>ROS 2 Jazzy echoreply_node"]
  L -->|USB| E
  E <-->|"テスト1：Wi-Fi／テスト2：有線LAN"| R
  R <-->|LAN| J
```

- **Lenovo**（x86_64）：Dockerは未導入です。イメージのダウンロードは圧縮状態で約5 GBあります。
- **ESP32ボード**：Lenovoの `/dev/ttyUSB0` にCP2102N経由の機器が見えています。チップの種類は手順4-1で確認します。
- **テスト1**：2.4 GHz専用のSSIDを使います。5 GHzと共用のSSID（バンドステアリング）は避けます。
- **テスト2**：W5500モジュール、3.3 V電源、LANケーブルを使います。
- **Jetson Orin**：ESP32と同じルーター（同じサブネット）につなぎます。

ESP-IDFは、v5系で番号が最も新しい [v5.5.7](https://github.com/espressif/esp-idf/releases/tag/v5.5.7)（2026年12月16日公開）に固定します。Dockerの `latest` タグは使いません。

## 3. Lenovo：Docker環境を作る

### 3-1. Dockerを入れる

```bash
sudo apt update
sudo apt install -y docker.io
sudo usermod -aG docker $USER
```

いったんログアウトして入り直し、`sudo` なしで動くことを確認します。`docker` グループのユーザーはroot相当の権限を持つので、自分専用のPCで使ってください。

```bash
docker run --rm hello-world
```

### 3-2. ESP-IDF v5.5.7のイメージを作る

mros2のビルドにはJinja2が必要なので、公式イメージに追加します。
最後の行は、自分のユーザーIDで動かしたときに `Permission denied: '/opt/esp/root_managed_components'` で止まるのを防ぎます。

```bash
mkdir -p ~/mros2-esp32-jazzy/docker
cat > ~/mros2-esp32-jazzy/docker/Dockerfile <<'EOF'
FROM espressif/idf:v5.5.7
SHELL ["/bin/bash", "-c"]
RUN . "$IDF_PATH/export.sh" && python3 -m pip install --no-cache-dir Jinja2
RUN mkdir -p -m 1777 /opt/esp/root_managed_components
EOF
docker build -t mros2-idf:v5.5.7 ~/mros2-esp32-jazzy/docker
```

### 3-3. 起動スクリプトを作る

コンテナ内でも自分のユーザーIDで動かし、USBシリアルを渡します。

```bash
cat > ~/mros2-esp32-jazzy/idf.sh <<'EOF'
#!/usr/bin/env bash
set -e
PORT="${PORT:-/dev/ttyUSB0}"
APP="${APP:-echoback_string}"
DEV=()
if [ -e "$PORT" ]; then
  DEV=(--device "$PORT" --group-add "$(stat -c %g "$PORT")" -e ESPPORT="$PORT")
fi
exec docker run --rm -it \
  -v "$HOME/mros2-esp32-jazzy:/work" \
  -w "/work/mros2-esp32/workspace/$APP" \
  -u "$(id -u):$(id -g)" -e HOME=/tmp \
  "${DEV[@]}" mros2-idf:v5.5.7 "$@"
EOF
chmod +x ~/mros2-esp32-jazzy/idf.sh
```

ポートが違うときは、`PORT=/dev/ttyUSB1 ~/mros2-esp32-jazzy/idf.sh ...` のように指定します。

## 4. テスト1（Wi-Fi）：ESP32に書き込む

### 4-1. ソースを取得し、Jazzy対応を入れる

フォルダ名 `mros2-esp32` はコンポーネント名として使われるので、変えないでください。

```bash
cd ~/mros2-esp32-jazzy
git clone --recursive https://github.com/mROS-base/mros2-esp32.git
cd mros2-esp32
git switch -c jazzy-test
git -C mros2 fetch origin pull/67/head:pr67
git -C mros2 switch pr67
git -C mros2 submodule update --init --recursive
git -C mros2/embeddedRTPS rev-parse --short HEAD
```

最後の表示が `451763e` ならJazzy対応が入っています。PR 67が更新されると値は変わります。

イメージとUSB接続の確認を兼ねて、チップの種類を調べます。

```bash
~/mros2-esp32-jazzy/idf.sh esptool.py -p /dev/ttyUSB0 chip_id
```

### 4-2. Wi-Fiを設定する

`wifi_secrets.h` は `.gitignore` の対象なので、誤ってコミットする心配がありません。SSIDとパスワードは自分の値に書き換えます。

```bash
cat > ~/mros2-esp32-jazzy/mros2-esp32/platform/wifi/wifi_secrets.h <<'EOF'
#define ESP_WIFI_SSID "自分のSSID"
#define ESP_WIFI_PASS "自分のパスワード"
EOF
```

### 4-3. ビルドする

mros2はIPv6を無効にする必要があります。先に `sdkconfig.defaults` に書いておくと、`menuconfig` の操作も2回目のビルドも要りません。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32/workspace/echoback_string
echo 'CONFIG_LWIP_IPV6=n' > sdkconfig.defaults
~/mros2-esp32-jazzy/idf.sh idf.py set-target esp32s3
grep CONFIG_LWIP_IPV6 sdkconfig
~/mros2-esp32-jazzy/idf.sh idf.py build
```

- 4-1の結果が無印のESP32（M5Stack Basicなど）なら、`esp32s3` を `esp32` に変えます。
- `grep` の結果は `# CONFIG_LWIP_IPV6 is not set` が正解です。

### 4-4. 書き込んでログを見る

```bash
~/mros2-esp32-jazzy/idf.sh idf.py flash monitor
```

次のログが出れば、ESP32側の準備は完了です。モニターは `Ctrl + ]` で終了しますが、第5章の確認が終わるまで開いたままにします。

```
wifi station: got ip:192.168.x.x
successfully connect and setup network
ready to pub/sub message
publishing msg: 'Hello from mros2-esp32 onto ...'
```

## 5. Jetson Orin：Jazzyで受信・返信する

この章のコマンドは、すべてJetsonのターミナルで実行します。

### 5-1. 環境を設定する

Jazzyをソースからビルドした場合は、1行目を自分の `install/setup.bash` に変えます。

```bash
source /opt/ros/jazzy/setup.bash
unset ROS_LOCALHOST_ONLY
export ROS_DOMAIN_ID=0
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET
ros2 daemon stop
```

mros2側のドメインIDは0に固定されています。新しいターミナルを開くたびに、この設定をやり直します。

### 5-2. ネットワークを確認する

```bash
ip -br -4 addr
ping -c 3 192.168.x.x
sudo ufw status
```

- `192.168.x.x` は、ESP32のログに出たIPアドレスです。
- ESP32と同じサブネットのアドレスがJetsonにあることを確認します。
- `ufw` が `active` なら、テスト中だけ `sudo ufw disable` で止め、終わったら `sudo ufw enable` で戻します。

### 5-3. 返信ノードをビルドして動かす

```bash
mkdir -p ~/mros2_ws/src
cd ~/mros2_ws/src
git clone https://github.com/mROS-base/mros2-host-examples.git
cd ~/mros2_ws
colcon build --packages-select mros2_echoreply_string --cmake-args -DCMAKE_CXX_STANDARD=17
source install/setup.bash
ros2 run mros2_echoreply_string echoreply_node
```

このパッケージの既定はC++14なので、JazzyのヘッダーにあわせてC++17を指定しています。

### 5-4. 合否を判定する

- [ ] Jetsonに `Subscribed msg: 'Hello from mros2-esp32 ...'` が出る（ESP32 → Jetson）
- [ ] ESP32のモニターに `subscribed msg: 'Hello from mros2-esp32 ...'` が出る（Jetson → ESP32）
- [ ] ESP32のモニターに `publisher matched` と `subscriber matched` の両方が出る
- [ ] 5分続けて動かし、番号が増え続ける

## 6. テスト2（Ethernet）：W5500で確認する

テスト1に合格してから進みます。以下はESP32-S3-DevKitC-1とWIZ850io（W5500）の例です。

### 6-1. 配線する

電源を切った状態でつなぎます。[sub_uint16_ethernetのREADME](../workspace/sub_uint16_ethernet/README.md)と同じ配線です。

| ESP32-S3 | WIZ850io | 設定名 |
| --- | --- | --- |
| GPIO12 | SCK | SPI SCLK |
| GPIO11 | MOSI | SPI MOSI |
| GPIO13 | MISO | SPI MISO |
| GPIO10 | SCNn | SPI CS0 |
| GPIO4 | INTn | Interrupt |
| GPIO9 | RSTn | PHY Reset |

WIZ850ioの消費電流は実測130 mAです。2025年1月の動作確認では、3.3 Vを三端子レギュレーターから供給しました。その場合は次の2点に注意します。

- ESP32、WIZ850io、レギュレーターのGNDをすべてつなぎます。
- レギュレーターの3.3 V出力と、ESP32の `3V3` ピンはつなぎません。

### 6-2. Ethernet実装を載せる（Lenovo）

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32
git switch -c jazzy-eth-test
git fetch https://github.com/yamati-kz/mros2-esp32-eth1.git ethernet-jazzy
git merge --no-edit FETCH_HEAD
```

### 6-3. Ethernet用に設定し、ビルドして書き込む（Lenovo）

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32/workspace/echoback_string
cat > sdkconfig.defaults <<'EOF'
CONFIG_LWIP_IPV6=n
CONFIG_MROS2_ESP32_NETIF_ETHERNET=y
CONFIG_EXAMPLE_USE_SPI_ETHERNET=y
CONFIG_EXAMPLE_USE_W5500=y
CONFIG_EXAMPLE_ETH_SPI_PHY_RST0_GPIO=9
EOF
~/mros2-esp32-jazzy/idf.sh idf.py set-target esp32s3
grep -E 'NETIF_ETHERNET|USE_W5500|SPI_.*GPIO|LWIP_IPV6' sdkconfig
~/mros2-esp32-jazzy/idf.sh idf.py build flash monitor
```

- RST以外のピンは、ESP32-S3の既定値が上の配線と一致します。`grep` の結果でも確認します。
- M5Stack Basic ＋ LAN Module 13.2を使う場合は、6-4の手順に置き換えます。

ログに `Ethernet Link Up` と `ETHIP:192.168.x.x` が出たら、Jetsonで5-1から5-4をもう一度行います。

### 6-4. M5Stack Basic ＋ LAN Module 13.2を使う場合（Lenovo）

配線は不要です。モジュール側の切り替えを、CS = G5、RST = G0、INT = G35にします。6-2のあと、6-3の代わりに次を実行します。ポートは `ls -l /dev/serial/by-id` で確かめます。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32/workspace/echoback_string
cat > sdkconfig.defaults.m5stack <<'EOF'
CONFIG_LWIP_IPV6=n
CONFIG_MROS2_ESP32_NETIF_ETHERNET=y
CONFIG_EXAMPLE_USE_INTERNAL_ETHERNET=n
CONFIG_EXAMPLE_USE_SPI_ETHERNET=y
CONFIG_EXAMPLE_USE_W5500=y
CONFIG_EXAMPLE_ETH_SPI_SCLK_GPIO=18
CONFIG_EXAMPLE_ETH_SPI_MOSI_GPIO=23
CONFIG_EXAMPLE_ETH_SPI_MISO_GPIO=19
CONFIG_EXAMPLE_ETH_SPI_CLOCK_MHZ=6
CONFIG_EXAMPLE_ETH_SPI_CS0_GPIO=5
CONFIG_EXAMPLE_ETH_SPI_INT0_GPIO=35
CONFIG_EXAMPLE_ETH_SPI_PHY_RST0_GPIO=0
EOF
PORT=/dev/ttyACM1 ~/mros2-esp32-jazzy/idf.sh idf.py -B build_m5stack \
  -DIDF_TARGET=esp32 -DSDKCONFIG=sdkconfig.m5stack \
  -DSDKCONFIG_DEFAULTS=sdkconfig.defaults.m5stack \
  build flash monitor
```

起動時に `gpio_pullup_en: GPIO number error` が出ますが、GPIO35に内蔵プルアップがないためで、動作に影響はありません。

### 6-5. 起動処理と設定の修正点

2026-12-28に、次の点を直しました。

- IPアドレスを保存してから、接続完了を通知します。以前は順番が逆で、まれに起動に失敗する可能性がありました。
- リンクとDHCPの待ち時間に、Wi-Fi側と同じ180秒の上限を付けました。時間内にアドレスが取れなければ、`no IP address within ... ms` を出して起動を中止します。上限は `CONFIG_MROS2_ESP32_ETH_INITIAL_CONNECT_TIMEOUT_MS` で変えられます。
- 起動中にリンクが切れても失敗とせず、上限まで待ちます。
- Ethernetの設定項目を、`sub_uint16_ethernet/main` からコンポーネントの `Kconfig` へ移しました。どのアプリでも、ファイルをコピーせずに `sdkconfig` だけで切り替えられます。`menuconfig` では「Component config」→「mros2-esp32」にあります。
- Ethernetを選んだときは `wifi.c` をビルドから除きます。Wi-FiのないESP32-P4でもビルドできます（ビルドのみ確認。実機は未確認）。

## 7. 結果を記録する

| 項目 | テスト1（Wi-Fi） | テスト2（Ethernet） |
| --- | --- | --- |
| 実施日 | 2026-12-28 | 2026-12-28 |
| ボード／モジュール | ESP32-S3（内蔵Wi-Fi） | M5Stack Basic ＋ LAN Module 13.2（W5500） |
| ESP32 → Jetson | 合格（314件、抜けなし） | 合格（313件、抜けなし） |
| Jetson → ESP32 | 合格（314件、抜けなし） | 合格（313件、抜けなし） |
| 5分間の連続動作 | 合格（313秒、エラー・再起動なし） | 合格（312秒、エラー・再起動・リンク切れなし） |

テスト1の構成は、mros2-esp32 `main`（`d719064`）+ mros2 PR 67（`bf06bd3`、embeddedRTPS `451763e`）、ESP-IDF v5.5.7、Jetson OrinのROS 2 Jazzy（`rmw_fastrtps_cpp`）、mros2-host-examples `60ca15b` です。件数は、返信ノードが動いている間に往復した番号2〜315を数えたものです。ESP32が起動直後に送った0番と1番は、相手を見つける前だったため届いていません。

テスト2の構成は、`ethernet-jazzy`（`909ced0`）を取り込んだ以外、テスト1と同じです。数えた番号は2〜314で、0番と1番が届いていない理由もテスト1と同じです。

6-5の修正後にも、同じM5Stackの構成で再テストし、合格しました（往復311件、310秒、抜け・エラー・再起動なし）。待ち時間の上限を3秒にした版では、IPアドレスを待たずに起動を中止することも確認しました。

ESP32-S3 ＋ WIZ850ioの組み合わせは、同じ日の時点では未合格です。`w5500_reset: reset timeout` となり、W5500からSPIの応答がありませんでした。原因は調査中です。

使ったコミットは、次のコマンドで控えます。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32
git log --oneline -1
git submodule status --recursive
```

PR 27には、この表に加えてESP-IDF v5.5.7、ROS 2 Jazzy、mros2 PR 67を適用したことを書きます。ログを貼る前に、SSIDなどが含まれていないか確認します。

## 8. うまくいかないとき

| 症状 | 確認すること |
| --- | --- |
| `permission denied`（Docker） | ログインし直したか。`id -nG` に `docker` が出るか |
| `/dev/ttyUSB0` が開けない | `ls -l /dev/ttyUSB*` でポート名を確認する。別のモニターが使っていないか |
| 書き込みが `Connecting...` で止まる | BOOTボタンを押しながら書き込む |
| `No module named 'jinja2'` | 3-2のイメージ `mros2-idf:v5.5.7` を使っているか |
| `w5500.mac` の `reset timeout` や `version mismatched` で再起動を繰り返す | W5500とSPIで通信できていない。3.3 V、GNDの共通化、SCLK・MOSI・MISO・SCNnの導通を確認する |
| 設定を変えても反映されない | `~/mros2-esp32-jazzy/idf.sh idf.py fullclean` のあと、`set-target` からやり直す |
| Wi-Fiにつながらない | 2.4 GHz専用のSSIDか。`wifi_secrets.h` の値は正しいか |
| `Ethernet Link Up` が出ない | 配線、3.3 V電源、LANケーブル、RSTのGPIO9 |
| `ping` は通るが `matched` が出ない | `embeddedRTPS` が `451763e` か。5-1の環境変数、`ufw`、ルーターのマルチキャスト制限 |
| Jetsonが複数のLANにつながっている | ESP32と同じLANだけを残し、ほかのネットワークを一時的に切る |

Jetsonでトピックが見えるかは、次のコマンドで直接確認できます。

```bash
ros2 topic list --no-daemon
ros2 topic echo /to_linux std_msgs/msg/String --qos-reliability best_effort
```
