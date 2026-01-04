M5NanoC6は**ESP32-C6**を搭載しているため、ArduinoフレームワークのMatterライブラリを使用して、アレクサに直接「照度センサー」として認識させることが可能です。

PlatformIOでのプロジェクト作成と、もっともシンプルなサンプルコードを提示します。

### 1. platformio.ini の設定

Matterを使用するためには、最新のArduino-ESP32コア（v3.0以降）と、Matter用のビルドオプションを指定する必要があります。

```ini
[env:m5stack-nanoc6]
platform = espressif32
board = esp32-c6-devkitc-1 ; M5NanoC6専用定義がない場合はこれを使用
framework = arduino
monitor_speed = 115200
build_flags = 
    -D ARDUINO_MATTER_SUPPORT
    -D CORE_DEBUG_LEVEL=5
lib_deps =
    # 必要に応じてM5NanoC6の公式ライブラリを追加

```

---

### 2. サンプルコード (main.cpp)

このコードは、M5NanoC6のGroveポート（G0ピン）に接続された光センサーの値を読み取り、Matter経由でアレクサに通知する最小構成です。

```cpp
#include <Arduino.h>
#include <Matter.h>
#include <MatterIlluminance.h>

// M5NanoC6 Grove Port A (Yellow: G0, White: G1)
const int LIGHT_SENSOR_PIN = 0; 

// Matterの照度センサーデバイスのインスタンス
MatterIlluminance matter_sensor;

void setup() {
    Serial.begin(115200);

    // 1. 光センサーのピン設定
    pinMode(LIGHT_SENSOR_PIN, ANALOG);

    // 2. Matterの初期化
    // デバイス名などを設定して開始
    Matter.begin();
    matter_sensor.begin("M5 Light Sensor");

    Serial.println("Matter Light Sensor is starting...");
    Serial.println("Alexaでデバイスを探して、ペアリングモードで追加してください。");
}

void loop() {
    // 3. センサー値の読み取り (0-4095)
    int raw_adc = analogRead(LIGHT_SENSOR_PIN);

    // 4. Matter(Lux)への変換 
    // ※簡易的な変換です。厳密にはルクス計算が必要ですが、アレクサのトリガー用ならこれで十分です
    // Matterの仕様では 10000 * log10(Lux) + 1 で扱うことが多いですが、
    // ライブラリ側で処理されるため、ここでは推定ルクス値を渡します。
    float lux = map(raw_adc, 0, 4095, 0, 1000); 

    // 5. アレクサ（Matterハブ）に値を送信
    matter_sensor.setIlluminance(lux);

    Serial.printf("Raw ADC: %d, Sent Lux: %.2f\n", raw_adc, lux);

    // Matterのバックグラウンド処理
    delay(5000); 
}

```

---

### 3. アレクサへの登録手順

1. **書き込み:** PlatformIOでビルドしてM5NanoC6に書き込みます。
2. **シリアルモニタ確認:** 起動すると、シリアルモニタにペアリング用の「Setup Payload（数字）」または「QRコードURL」が表示されます。
3. **アレクサアプリ操作:**
* 「デバイス」→「＋」→「デバイスを追加」→「その他」→「Matter」を選択。
* 「QRコードを持っていない」を選び、シリアルモニタに出ている**11桁のセットアップコード**を入力します。


4. **完了:** 成功すると「一番目のライトセンサー」として認識されます。

---

### 制作のポイント

* **最安のコツ:** M5Stack純正の「光センサーユニット」を使わず、数百円の「CdSセル（光可変抵抗）」と「10kΩ抵抗」をGroveケーブルに直接ハンダ付けすれば、さらに数百円安く作れます。
* **アレクサ側の設定:** アレクサアプリの「定型アクション」から、「デバイス」→「光センサー」を選択すると、「〇〇ルクス以下になったら」という条件でライトを点けるなどの自動化が組めます。

書き込み後、もしアレクサから見つからない場合は、M5NanoC6のフラッシュメモリを一度全消去（Erase Flash）してから再度書き込んでみてください（Matterの認証情報が残っているとペアリングできないことがあるためです）。

次に、具体的なルクス換算の計算式や、ケースへの収め方などについて知りたいことはありますか？