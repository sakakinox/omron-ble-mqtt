# AtomS3 Lite オムロン BLE → MQTT

M5Stack AtomS3 Lite から既存の Mosquitto へ、オムロン 2JCIE-BU01 の測定値を送ります。既定のデバイス名・MQTTトピック・HAの登録IDは従来どおりです。

## ビルドと書き込み

- 既存の secrets.yaml をこのフォルダへコピーするか、secrets.example.yaml から作成します。実値や生成したbinはGitに入れません。MACの指定は不要です。以前の secrets.yaml に残っているMACのキーは無視されます。
- 既存のPython環境が ~/esphome/.venv の場合、リポジトリのルートで以下を実行します。

    ~/esphome/.venv/bin/esphome compile omron-mqtt.yaml

- 既にaoiが登録済みのセンサーをATOMから再登録せず、値だけ更新したい場合は、ビルド時に `-s omron_primary_mac <MAC>` を `compile` の前に指定できます。たとえば `~/esphome/.venv/bin/esphome -s omron_primary_mac 001122aabbcc compile omron-mqtt.yaml`。`omron_secondary_mac` は表示順を固定したいときだけ指定します。MACは小文字の16進12桁・コロンなしです。

- PlatformIOのビルド成功と今回の firmware.factory.bin の生成を確認後、USB書き込みします。ポートを聞かれたら /dev/cu.usbmodem… を選びます。

    ~/esphome/.venv/bin/esphome upload omron-mqtt.yaml --file .esphome/build/omron-atoms3/.pioenvs/omron-atoms3/firmware.factory.bin

- ESPHome 2025.5.2で後段の idedata 処理だけが失敗した場合も、今回生成された factory.bin を指定すればその処理を迂回できます。未更新のbinは使わないでください。現在はUSB書き込みのみです。

## LEDと動作

起動後1分間は全体の状態を表示します。通常は消灯。青はWi‑Fi待ち、橙はMQTT待ち、紫は直近3分間の測定値送信なし、緑は送信ありです。

v12ではボタンを押すと、Wi‑FiとMQTTがつながっているときに1台につき1秒ずつ、番号順で緑または紫を表示します。指定したセンサーを先に並べ、残りは自動登録順。未指定の枠は点灯せず詰めて表示します。自動登録は最大8台で、必要なら別にMACを最大2台指定できます。HAのMQTTトピック omron/atoms3/diagnostics の slot と mac が対応します。接続待ちなら青または橙を5秒表示します。

有効な測定データがない間は前回値を再送しません。電波強度で初回登録を制限しません。実機側のLED確認は未実施です。
