# mros2-esp32 PR 27 動作確認手順書（Jazzy / ESP-IDF v5 / Docker）

作成日：2026年12月28日（12月29日更新）

このブランチ `ethernet-jazzy` は、`ethernet-spi` から分岐し、mROS-base/mros2-esp32の `main`（2026年12月28日時点、`d719064`）を取り込んで、Ethernetの起動処理と設定を直した作業用ブランチです（6-5）。`ethernet-spi` は変更せずに残します。mros2は、Jazzyに対応した[v0.7.0](https://github.com/mROS-base/mros2/releases/tag/v0.7.0)を参照します。

## 1. 目的と進め方

mROS-base/mros2-esp32の最新の `main` でJazzyとの双方向通信をWi-Fiで確認し、そのあと同じ環境にEthernet（W5500）の実装を載せて確認します。先にWi-Fiで通しておくと、失敗したときにJazzy側の問題かEthernet側の問題かを切り分けられます。

高瀬先生の[12月22日のコメント](https://github.com/mROS-base/mros2-esp32/pull/27)の依頼は、最新の `main` を基にEthernet実装を更新し、PRとして出すことです（PR 27の更新でも新規PRでも可）。

| テスト | 通信 | 使うコード | 合格の条件 |
| --- | --- | --- | --- |
| 1 | Wi-Fi | 最新の `main` ＋ [mros2 v0.7.0](https://github.com/mROS-base/mros2/releases/tag/v0.7.0) | ESP32とJetsonの両方で受信ログが出る |
| 2 | Ethernet（W5500） | テスト1 ＋ [mros2-esp32-eth1 の ethernet-jazzy](https://github.com/yamati-kz/mros2-esp32-eth1/tree/ethernet-jazzy) | 同上 |

注意点は2つあります。

- **Jazzyにはmros2 v0.7.0以降が必要です。** Jazzy対応（[PR 67](https://github.com/mROS-base/mros2/pull/67)）は、12月28日に公開されたv0.7.0に入りました。このブランチはv0.7.0を参照しますが、本家のmros2-esp32の `main` は、12月29日の時点でまだv0.6.0を参照しています。そのため、本家の `main` を使うテスト1では、手順4-1でv0.7.0に上げます。PR 67の報告では、この対応がないとJazzyのノードをまったく発見できません。
- **PR 27のブランチは、そのままではEthernetのテストに使えません。** ルートの `CMakeLists.txt` にEthernetのソースが登録されていないためです。登録済みの `ethernet-spi` から分岐した、このブランチを使います。

2026年12月28日と29日に、次のところまで実機で確認しました。詳しい結果は第7章にあります。

| 構成 | 状態 |
| --- | --- |
| ESP32-S3（Wi-Fi） | 合格 |
| M5Stack Basic（Wi-Fi） | 合格 |
| M5Stack Basic ＋ LAN Module 13.2（Ethernet） | 合格 |
| ESP32-S3 ＋ WIZ850io（Ethernet） | 未合格（W5500が応答しない） |
| M5Stack CoreP4X（Ethernet） | 合格（6-7のパッチが必要） |
| ESP32-P4-Function-EV-Board v1.5.2（Ethernet） | 合格（6-9。6-8の修正を加える） |
| M5Stack Unit PoE-P4（Ethernet） | 合格（6-6。6-8の修正を加える） |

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

- **Lenovo**（x86_64）：Dockerのイメージは、ダウンロードが約5 GB、展開後が約13 GBです。
- **ESP32ボード**：ESP32-S3は `/dev/ttyUSB0`、M5Stack Basicは `/dev/ttyACM1` に見えました。番号は接続する順番で変わるので、`ls -l /dev/serial/by-id` で確かめます。
- **テスト1**：2.4 GHz専用のSSIDを使います。5 GHzと共用のSSID（バンドステアリング）は避けます。
- **テスト2**：M5Stack Basic ＋ LAN Module 13.2、またはESP32-S3 ＋ WIZ850io（別に3.3 V電源が必要）と、LANケーブルを使います。配線が不要で、動作を確認できているM5Stackをおすすめします。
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
docker images mros2-idf
```

最後に `mros2-idf:v5.5.7` が表示されれば完成です。途中の `DEPRECATED: The legacy builder is deprecated` は警告なので、そのまま進めて問題ありません。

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

**`idf.sh` は、4-1でソースを取得してから実行します。** 先に実行すると、Dockerが管理者権限で空の `mros2-esp32` フォルダを作り、ソースを取得できなくなります。

## 4. テスト1（Wi-Fi）：ESP32に書き込む

### 4-1. ソースを取得し、Jazzy対応を入れる

フォルダ名 `mros2-esp32` はコンポーネント名として使われるので、変えないでください。

```bash
cd ~/mros2-esp32-jazzy
git clone --recursive https://github.com/mROS-base/mros2-esp32.git
cd mros2-esp32
git switch -c jazzy-test
git -C mros2 fetch --tags origin
git -C mros2 switch --detach v0.7.0
git -C mros2 submodule update --init --recursive
git -C mros2/embeddedRTPS rev-parse --short HEAD
```

最後の表示が `451763e` ならJazzy対応が入っています。本家の `main` がv0.7.0以降を参照するようになったら、`git -C mros2` の3行は要りません。

イメージとUSB接続の確認を兼ねて、チップの種類を調べます。

```bash
~/mros2-esp32-jazzy/idf.sh esptool.py -p /dev/ttyUSB0 chip_id
```

`Chip is ESP32-S3 ...` のように表示されます。

### 4-2. Wi-Fiを設定する

次のコマンドは、SSIDとパスワードを聞いて `wifi_secrets.h` に保存します。パスワードは入力しても画面に出ず、コマンドの履歴にも残りません。

```bash
read -rp 'SSID: ' S && read -rsp 'パスワード: ' P && printf '#define ESP_WIFI_SSID "%s"\n#define ESP_WIFI_PASS "%s"\n' "$S" "$P" > ~/mros2-esp32-jazzy/mros2-esp32/platform/wifi/wifi_secrets.h; unset S P; echo
```

SSIDやパスワードに `"` か `\` が含まれるときは、`nano` などで直接書き、その文字の前に `\` を付けます。

**名前の似た `wifi_secrets.example.h` には書かないでください。** こちらはGitの管理対象なので、誤って公開するおそれがあります。`wifi_secrets.h` は `.gitignore` の対象です。次のコマンドで何も表示されなければ、見本ファイルは変更されていません。

```bash
git -C ~/mros2-esp32-jazzy/mros2-esp32 status --short platform/wifi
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

この章のコマンドは、すべてJetsonで実行します。LenovoからSSHで入って実行してもかまいません。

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

mros2側のドメインIDは0に固定されています。新しいターミナルを開くたびに、この設定をやり直します。`RMW_IMPLEMENTATION` を `rmw_zenoh_cpp` にする設定ファイルを読み込むと、ESP32と通信できません。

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

2回目からは、5-1の設定のあと、次の2行だけで動きます。

```bash
source ~/mros2_ws/install/setup.bash
ros2 run mros2_echoreply_string echoreply_node
```

### 5-4. 合否を判定する

- [ ] Jetsonに `Subscribed msg: 'Hello from mros2-esp32 ...'` が出る（ESP32 → Jetson）
- [ ] ESP32のモニターに `subscribed msg: 'Hello from mros2-esp32 ...'` が出る（Jetson → ESP32）
- [ ] ESP32のモニターに `publisher matched` と `subscriber matched` の両方が出る
- [ ] 5分続けて動かし、番号が増え続ける

起動直後の数件は、互いを見つける前に送られるため、届かなくても問題ありません。

## 6. テスト2（Ethernet）：W5500で確認する

テスト1に合格してから進みます。使うボードで手順が分かれます。

- **M5Stack Basic ＋ LAN Module 13.2**：6-2 → 6-4
- **ESP32-S3-DevKitC-1 ＋ WIZ850io**：6-1 → 6-2 → 6-3
- **M5Stack Unit PoE-P4**：6-2 → 6-6
- **M5Stack CoreP4X**：6-2 → 6-7
- **ESP32-P4-Function-EV-Board**：6-2 → 6-9

### 6-1. ESP32-S3とWIZ850ioを配線する

電源を切った状態でつなぎます。[sub_uint16_ethernetのREADME](../workspace/sub_uint16_ethernet/README.md)と同じ配線です。

| ESP32-S3 | WIZ850io | 設定名 |
| --- | --- | --- |
| GPIO12 | SCK | SPI SCLK |
| GPIO11 | MOSI | SPI MOSI |
| GPIO13 | MISO | SPI MISO |
| GPIO10 | SCNn | SPI CS0 |
| GPIO4 | INTn | Interrupt |
| GPIO9 | RSTn | PHY Reset |

WIZ850io側のピンは、LANコネクタのある面を上、差し込み口を上に向けたとき、上から次の順に並びます。裏から見ると左右が逆になります。

- 左の列：GND、GND、MOSI、SCLK、SCNn、INTn
- 右の列：GND、3.3V、3.3V、NC、RSTn、MISO

WIZ850ioの消費電流は実測130 mAです。2025年1月の動作確認では、3.3 Vを三端子レギュレーターから供給しました。その場合は次の2点に注意します。

- ESP32、WIZ850io、レギュレーターのGNDをすべてつなぎます。
- レギュレーターの3.3 V出力と、ESP32の `3V3` ピンはつなぎません。

配線を終えたら、電源を入れる前に、テスターで各線の両端の導通と、3.3 VとGNDがショートしていないことを確認します。

### 6-2. Ethernet実装を載せる（Lenovo）

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32
git switch -c jazzy-eth-test
git fetch https://github.com/yamati-kz/mros2-esp32-eth1.git ethernet-jazzy
git merge --no-edit FETCH_HEAD
git submodule update --init --recursive
git -C mros2/embeddedRTPS rev-parse --short HEAD
```

`git submodule update` で、mros2をこのブランチが参照するv0.7.0にそろえます。最後の表示が `451763e` なら、Jazzy対応が入っています。あとで `ethernet-jazzy` の更新を取り込むときは、`git switch` を除いて同じコマンドを実行します。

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
- `sdkconfig.defaults` を上書きするので、Wi-Fiに戻すときは4-3をやり直します。

ログに `Ethernet Link Up` と `ETHIP:192.168.x.x` が出たら、Jetsonで5-1から5-4をもう一度行います。

### 6-4. M5Stack Basic ＋ LAN Module 13.2を使う場合（Lenovo）

配線は不要です。モジュール側の切り替えを、CS = G5、RST = G0、INT = G35にし、LANケーブルをルーターにつなぎます。6-2のあと、次を実行します。`/dev/ttyACM1` は、`ls -l /dev/serial/by-id` で確かめたポートに変えます。設定とビルド結果は、ESP32-S3用とは別のファイルに保存されます。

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

ログに `Ethernet Link Up` と `ETHIP:192.168.x.x` が出たら、Jetsonで5-1から5-4をもう一度行います。

同じM5StackをWi-Fiで試すときは、LANケーブルを抜き、4-2のWi-Fi設定を済ませてから次を実行します。LAN Moduleは付けたままで構いません。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32/workspace/echoback_string
cat > sdkconfig.defaults.m5stack_wifi <<'EOF'
CONFIG_LWIP_IPV6=n
CONFIG_MROS2_ESP32_NETIF_WIFI=y
EOF
PORT=/dev/ttyACM1 ~/mros2-esp32-jazzy/idf.sh idf.py -B build_m5stack_wifi \
  -DIDF_TARGET=esp32 -DSDKCONFIG=sdkconfig.m5stack_wifi \
  -DSDKCONFIG_DEFAULTS=sdkconfig.defaults.m5stack_wifi \
  build flash monitor
```

### 6-5. 起動処理と設定の修正点

2026-12-28に、次の点を直しました。

- IPアドレスを保存してから、接続完了を通知します。以前は順番が逆で、まれに起動に失敗する可能性がありました。
- リンクとDHCPの待ち時間に、Wi-Fi側と同じ180秒の上限を付けました。時間内にアドレスが取れなければ、`no IP address within ... ms` を出して起動を中止します。上限は `CONFIG_MROS2_ESP32_ETH_INITIAL_CONNECT_TIMEOUT_MS` で変えられます。
- 起動中にリンクが切れても失敗とせず、上限まで待ちます。
- Ethernetの設定項目を、`sub_uint16_ethernet/main` からコンポーネントの `Kconfig` へ移しました。どのアプリでも、ファイルをコピーせずに `sdkconfig` だけで切り替えられます。`menuconfig` では「Component config」→「mros2-esp32」にあります。
- Ethernetを選んだときは `wifi.c` をビルドから除きます。Wi-FiのないESP32-P4でもビルドできます。
- ESP32-P4では、RMIIの7本のピンを設定で変えられます（既定値は、ESP-IDFの既定値と同じ）。
- 確認した版は、ESP-IDF v5.5.7です。
- W5500を2台つなぐとき、それぞれのドライバーを使うように直しました（実機は未確認）。

### 6-6. M5Stack Unit PoE-P4を使う場合

ESP32-P4に内蔵のEthernetとIP101を使います。Ethernetのピンは既定値のままで動き、CoreP4Xのような電源の処理も要りません。チップv1.3で確認しました。

1. LANケーブルを、PoEではない普通のLANポートにつなぎます。PoEでの給電と、USBとPoEの同時接続は確認していません。
2. 書き込み用のUSB Type-Cポート（Download / OTG）とLenovoをつなぎます。隣のUSB Hostポートでは書き込めません。
3. Lenovoから見えない場合は、横のリセットボタンを長押しし、中の緑のLEDが光ったら離します。LEDが消えると書き込みモードです。

チップの版を調べ、今のプログラムを保存します。ポートは `ls -l /dev/serial/by-id` で確かめます。

```bash
PORT=/dev/ttyACM0 ~/mros2-esp32-jazzy/idf.sh esptool.py -p /dev/ttyACM0 chip_id
```

```bash
PORT=/dev/ttyACM0 ~/mros2-esp32-jazzy/idf.sh esptool.py -p /dev/ttyACM0 read_flash 0 0x1000000 /work/backup/poe_p4_factory_16MB.bin
```

6-2のあと、6-8の修正だけをパッチから取り出して当て、ビルドして書き込みます。6-9などですでに当てているときは、`git apply` の行を飛ばします。6-7のパッチを全部当てているときは、先に6-7の方法で戻します。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32
git apply --include=cmsis-esp32/lwip.c docs/corep4x/corep4x.patch
cd workspace/echoback_string
cat > sdkconfig.defaults.poe_p4 <<'EOF'
CONFIG_LWIP_IPV6=n
CONFIG_MROS2_ESP32_NETIF_ETHERNET=y
CONFIG_EXAMPLE_USE_INTERNAL_ETHERNET=y
CONFIG_EXAMPLE_ETH_PHY_IP101=y
CONFIG_LWIP_TCPIP_CORE_LOCKING=y
CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
EOF
PORT=/dev/ttyACM0 ~/mros2-esp32-jazzy/idf.sh idf.py -B build_poe_p4 \
  -DIDF_TARGET=esp32p4 -DSDKCONFIG=sdkconfig.poe_p4 \
  -DSDKCONFIG_DEFAULTS=sdkconfig.defaults.poe_p4 \
  build flash monitor
```

ログに `Ethernet Link Up` と `ETHIP:192.168.x.x` が出たら、Jetsonで5-1から5-4を行います。

- **チップの版**：上の設定は、v1.xなど3.0より前のチップ向けです。ESP-IDF v5.5.7の既定はv3.1以降向けなので、v3.1以降なら `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` を消します。v3.0なら、その行を `CONFIG_ESP32P4_REV_MIN_300=y` に変えます。
- **ピン**：MDC = 31、MDIO = 52、RST = 51と、RMIIの7本（CLK = 50、TX_EN = 49、TXD0 = 34、TXD1 = 35、CRS_DV = 28、RXD0 = 29、RXD1 = 30）は、[公式ページ](https://docs.m5stack.com/en/unit/Unit_PoE-P4)と既定値が一致します。PHYアドレス（1）は、[公式デモの設定](https://github.com/m5stack/M5Unit-PoE-P4-UserDemo)と一致します。
- 修正を戻す方法は、6-9と同じです。

### 6-7. M5Stack CoreP4Xを使う場合

ESP32-P4に内蔵のEthernetとIP101を使います。次の3つが必要です。1は設定だけで済み、2と3は [docs/corep4x/corep4x.patch](corep4x/corep4x.patch) にまとめてあります。

1. **RMIIのピンを設定する**：CoreP4Xは、CLK・TX_EN・TXD0のピンが既定値と違います。
2. **PHYの電源を入れる**：PHYの電源（L3B）は、IOエキスパンダー（M5IOE1）のPYG12で入れます。電源を入れ直した直後は出力がオープンドレインなので、プッシュプルに変えないと電源が入りません。その後、PHYのリセット（GPIO52）を解除してからEthernetを初期化します。
3. **通信のロックを直す**：6-8のPR 38の修正です。

出荷時のプログラムに戻せるように、書き込む前に全体を保存します。ポートは `ls -l /dev/serial/by-id` で確かめます。

```bash
PORT=/dev/ttyACM1 ~/mros2-esp32-jazzy/idf.sh esptool.py -p /dev/ttyACM1 read_flash 0 0x1000000 /work/corep4x_factory_16MB.bin
```

6-2のあと、パッチを当ててビルドし、書き込みます。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32
git apply docs/corep4x/corep4x.patch
cd workspace/echoback_string
cat > sdkconfig.defaults.corep4x <<'EOF'
CONFIG_LWIP_IPV6=n
CONFIG_MROS2_ESP32_NETIF_ETHERNET=y
CONFIG_EXAMPLE_USE_INTERNAL_ETHERNET=y
CONFIG_EXAMPLE_ETH_PHY_IP101=y
CONFIG_EXAMPLE_ETH_MDC_GPIO=31
CONFIG_EXAMPLE_ETH_MDIO_GPIO=36
CONFIG_EXAMPLE_ETH_PHY_RST_GPIO=52
CONFIG_EXAMPLE_ETH_PHY_ADDR=1
CONFIG_EXAMPLE_ETH_RMII_CLK_GPIO=32
CONFIG_EXAMPLE_ETH_RMII_TX_EN_GPIO=33
CONFIG_EXAMPLE_ETH_RMII_TXD0_GPIO=41
CONFIG_LWIP_TCPIP_CORE_LOCKING=y
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
EOF
PORT=/dev/ttyACM1 ~/mros2-esp32-jazzy/idf.sh idf.py -B build_corep4x \
  -DIDF_TARGET=esp32p4 -DSDKCONFIG=sdkconfig.corep4x \
  -DSDKCONFIG_DEFAULTS=sdkconfig.defaults.corep4x \
  build flash monitor
```

ログに `L3B on: ESP_OK`、`Ethernet Link Up`、`ETHIP:192.168.x.x` が出たら、Jetsonで5-1から5-4を行います。

- パッチは `echoback_string` の起動時にCoreP4Xの電源処理を加えます。他のボードで同じアプリを使うときは、`cd ~/mros2-esp32-jazzy/mros2-esp32` のあと `git apply -R docs/corep4x/corep4x.patch` で戻します。
- 画面には何も表示されません。
- 電源ボタンは、短く1回押すと起動、2回押すと電源オフです。長押しすると緑のLEDが点滅して書き込みモードになり、プログラムは動きません。
- ピンと電源の情報は、[CoreP4Xの公式ページ](https://docs.m5stack.com/en/core/CoreP4X)と[公式デモのソース](https://github.com/m5stack/M5CoreP4X-UserDemo)で確認しました。

### 6-8. 通信のロックの問題（mros2-esp32 PR 38）

mros2は、ESP-IDFの通信処理とは別のロックを使っています。そのため、2つのタスクが同時に送信することがあります。iory氏の[PR 38](https://github.com/mROS-base/mros2-esp32/pull/38)（12月28日時点で未マージ）が、これを同じロックに直しています。

3種類のボードで、修正の有無を比べました。送信間隔を10 msに縮め、2台から同時にpingを送った結果です。

| ボード | 修正なし | 修正あり |
| --- | --- | --- |
| ESP32-P4-Function-EV-Board（内蔵Ethernet） | 2回とも途中で通信が停止（1件目と281件目） | 2回とも抜けなし（計10,877件） |
| CoreP4X（内蔵Ethernet） | 2回とも途中で通信が停止 | 2回とも抜けなし（計10,877件） |
| M5Stack Basic ＋ LAN Module 13.2 | 3回で8,362件中134件が抜け（1.6%） | 5回とも抜けなし（計12,982件） |

- **内蔵Ethernetを使うときは、この修正を入れます。** CoreP4Xでは、毎秒1件でも修正なしで305件中18件が抜けました。
- M5Stack Basic ＋ LAN Module 13.2は、毎秒1件の5分間テストなら、修正なしでも抜けはありませんでした。
- 修正ありのM5Stackでは、同じ時間に送れる件数が約5%減りました。また5回中1回、pingの応答が最大約1秒遅れました（原因は不明）。
- PR 38とこのブランチは、どちらもルートに `Kconfig` を追加します。PR 38をそのままマージすると衝突します。

### 6-9. ESP32-P4-Function-EV-Boardを使う場合

ESP32-P4に内蔵のEthernetとIP101を使います。Ethernetのピンは既定値のままで動き、CoreP4Xのような電源の処理も要りません。基板v1.5.2、チップv1.3で確認しました。

1. LANケーブルをRJ45につなぎます。
2. Type-Cの3つのポートのうち、**USB Serial/JTAG** とLenovoをつなぎます。
3. 電源スイッチをONにします。Lenovoから見えない場合は、BOOTを押したままResetを押して離すと、書き込みモードになります。

チップの版を調べ、今のプログラムを保存します。ポートは `ls -l /dev/serial/by-id` で確かめます。

```bash
PORT=/dev/ttyACM0 ~/mros2-esp32-jazzy/idf.sh esptool.py -p /dev/ttyACM0 chip_id
```

```bash
PORT=/dev/ttyACM0 ~/mros2-esp32-jazzy/idf.sh esptool.py -p /dev/ttyACM0 read_flash 0 0x1000000 /work/p4ev_factory_16MB.bin
```

6-2のあと、6-8の修正だけをパッチから取り出して当て、ビルドして書き込みます。6-7のパッチを全部当てているときは、先に6-7の方法で戻します。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32
git apply --include=cmsis-esp32/lwip.c docs/corep4x/corep4x.patch
cd workspace/echoback_string
cat > sdkconfig.defaults.p4ev <<'EOF'
CONFIG_LWIP_IPV6=n
CONFIG_MROS2_ESP32_NETIF_ETHERNET=y
CONFIG_EXAMPLE_USE_INTERNAL_ETHERNET=y
CONFIG_EXAMPLE_ETH_PHY_IP101=y
CONFIG_LWIP_TCPIP_CORE_LOCKING=y
CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
EOF
PORT=/dev/ttyACM0 ~/mros2-esp32-jazzy/idf.sh idf.py -B build_p4ev \
  -DIDF_TARGET=esp32p4 -DSDKCONFIG=sdkconfig.p4ev \
  -DSDKCONFIG_DEFAULTS=sdkconfig.defaults.p4ev \
  build flash monitor
```

ログに `Ethernet Link Up` と `ETHIP:192.168.x.x` が出たら、Jetsonで5-1から5-4を行います。

- `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` は、3.0より前のチップ向けです。新しいチップの場合は6-6の「チップの版」を見て決めます。
- 修正を戻すときは、`cd ~/mros2-esp32-jazzy/mros2-esp32` のあと `git apply -R --include=cmsis-esp32/lwip.c docs/corep4x/corep4x.patch` を実行します。
- ピンは[v1.5.2の回路図](https://dl.espressif.com/dl/schematics/esp32-p4-function-ev-board-schematics_v1.52.pdf)で確認しました。基板v1.4では確認していません。ポートとボタンの位置は[公式ガイド](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32p4/esp32-p4-function-ev-board/user_guide.html)にあります。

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

6-5の修正後にも、同じM5Stackの構成で再テストし、合格しました（往復311件、310秒、抜け・エラー・再起動なし）。待ち時間の上限を3秒にした版では、IPアドレスが取れる前に時間切れになり、起動を中止することも確認しました。その後に `wifi.c` をビルドから除いた版（`8aeb2e7`）でも、5分間のテストに合格しました（往復312件、311秒、抜け・エラー・再起動なし）。修正後のWi-Fi版（`1abea26`、コードは `8aeb2e7` と同じ）も、ESP32-S3で5分間のテストに合格しました（往復315件、314秒、抜け・エラー・再起動なし）。M5Stack Basic（無印のESP32）のWi-Fi版も、同じコードで合格しました（往復314件、313秒、抜け・エラー・再起動なし）。

M5Stack CoreP4X（ESP32-P4 v3.2）は、6-7の変更を入れて5分間のテストに合格しました（往復312件、311秒、抜け・エラー・再起動なし）。このテストの時点では、電源の処理は出力方式の変更とPHYのリセット解除を含まない版でした。それらを加えた最終版では、電源を約9秒切ってからの起動と、短時間の双方向通信を確認しました。

ESP32-P4-Function-EV-Board（基板v1.5.2、チップv1.3）は、6-9の手順の構成で5分間のテストに合格しました（往復316件、抜け・エラー・再起動・リンク切れなし）。修正なしの版は、高負荷のテストだけを行いました（6-8）。RMIIのピンを設定できるようにした後の版でも、既定のピンのままで、短時間の双方向通信を確認しました。CoreP4Xは、同じピン設定をパッチで加えた版で合格しています。設定を本体に移した後は、ビルドだけを確認しました。

M5Stack Unit PoE-P4（チップv1.3）は、12月29日に6-6の設定で5分間のテストに合格しました（往復318件、約317秒、抜け・エラー・再起動・リンク切れなし）。使ったコードは `45e862b` に6-8の修正を加えたものです。同時に毎秒1回送ったpingも、300回すべてに応答がありました。電源はUSBから取りました。PoEでの給電、高負荷のテスト、6-8の修正なしとの比較は行っていません。

ESP32-S3 ＋ WIZ850ioの組み合わせは、12月28日の時点では未合格です。`w5500_reset: reset timeout` となり、W5500からSPIの応答がありませんでした。原因は調査中です。

12月29日に、このブランチのmros2をv0.7.0に上げました。上のテストで使った `bf06bd3` とv0.7.0の違いは `README.md` だけで、コードとembeddedRTPS（`451763e`）は同じです。v0.7.0に6-8の修正を加えた状態で、`echoback_string` の3構成（ESP32-P4の内蔵Ethernet、ESP32 ＋ W5500、ESP32-S3のWi-Fi）と、`m5stack_sample` を除く他のサンプル9個がビルドできることを確認しました。実機では、この版（6-8の修正入り）をUnit PoE-P4に書き込み、5分間のテストに合格しました（往復317件、約317秒、抜け・エラー・再起動・リンク切れなし）。同時に毎秒1回送ったpingも、300回すべてに応答がありました。v0.7.0での他のボードの確認は行っていません。

使ったコミットは、次のコマンドで控えます。

```bash
cd ~/mros2-esp32-jazzy/mros2-esp32
git log --oneline -1
git submodule status --recursive
```

PRには、この表に加えてESP-IDF v5.5.7、ROS 2 Jazzy、mros2 v0.7.0を使ったことを書きます。ログを貼る前に、SSIDなどが含まれていないか確認します。

## 8. うまくいかないとき

| 症状 | 確認すること |
| --- | --- |
| `permission denied`（Docker） | ログインし直したか。`id -nG` に `docker` が出るか |
| `/dev/ttyUSB0` が開けない | `ls -l /dev/serial/by-id` でポート名を確認する。別のモニターが使っていないか |
| 書き込みが `Connecting...` で止まる | BOOTボタンを押しながら書き込む |
| ソースの取得で `already exists` と出て、`mros2-esp32` の中身が空 | 先に `idf.sh` を実行している。空のフォルダだと確かめてから `sudo rm -r` で消し、取得し直す |
| `No module named 'jinja2'` | 3-2のイメージ `mros2-idf:v5.5.7` を使っているか |
| `w5500.mac` の `reset timeout` や `version mismatched` で再起動を繰り返す | W5500とSPIで通信できていない。3.3 V、GNDの共通化、SCLK・MOSI・MISO・SCNnの導通を確認する |
| 複数のアプリを並行してビルドすると `undefined reference` で失敗する | ビルドのたびに `platform/templates.hpp` が作り直され、上書きし合うため。1つずつビルドするか、`mros2-esp32` のフォルダを分ける |
| 設定を変えても反映されない | `sdkconfig.defaults` は、`sdkconfig` があると反映されない。`set-target` からやり直す。`-B build_m5stack` で作った場合は、`build_m5stack` と `sdkconfig.m5stack` を消してからビルドする |
| Wi-Fiにつながらず、`reason=15` を繰り返す | パスワードが違う可能性が高い。`wifi_secrets.h` を直し、ビルドからやり直す |
| Wi-Fiにつながらない（その他） | 2.4 GHzのSSIDか。値を `wifi_secrets.example.h` に書いていないか |
| ESP32-P4で `emac_esp32_init` の `reset timeout` が出て再起動を繰り返す | PHYから50 MHzのクロックが来ていない。PHYの電源、リセット、RMIIのCLKピンを確認する（CoreP4Xは6-7） |
| ESP32-P4で番号が抜ける、または途中で通信が止まる | 6-8の修正が入っているか |
| CoreP4Xで `waiting for download` と出て起動しない | 書き込みモードになっている。電源ボタンを短く1回押す |
| `Ethernet Link Up` が出ない | LANケーブルが両端とも挿さり、LEDが光っているか。モジュールの電源 |
| `ping` は通るが `matched` が出ない | `embeddedRTPS` が `451763e` か。5-1の環境変数、`ufw`、ルーターのマルチキャスト制限 |
| Jetsonが複数のLANにつながっていて、`matched` が出ない | ESP32と同じLANだけを残し、ほかを一時的に切る（12月28日は2つのLANにつないだままで通信できた） |

Jetsonでトピックが見えるかは、5-1の設定のあと、次のコマンドで直接確認できます。`/to_linux` と `/to_stm` が出れば見えています。

```bash
ros2 topic list --no-daemon --spin-time 5
ros2 topic echo /to_linux std_msgs/msg/String --qos-reliability best_effort
```
