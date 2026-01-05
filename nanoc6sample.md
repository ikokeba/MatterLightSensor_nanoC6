### M5Stack NanoC6のPlatformIOビルド設定について

M5Stack NanoC6はESP32-C6FH4 SoCを搭載した小型IoTボードで、Wi-Fi 6、Bluetooth 5.3、Zigbee/Thread/Matterをサポートしています。PlatformIOでのビルドは、Espressif 32プラットフォームを基盤に、ArduinoフレームワークまたはESP-IDFフレームワークを使用可能です。最新情報（2025年時点）では、Espressif Arduino Core 3.x以降でESP32-C6がサポートされており、PlatformIOでもこれを活用できます。M5Stack公式ライブラリ「M5NanoC6」がPlatformIO Registryで利用可能で、ボード定義も追加されています。<grok:render card_id="80b31c" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">9</argument>
</grok:render><grok:render card_id="156f3a" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">34</argument>
</grok:render><grok:render card_id="98f628" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">2</argument>
</grok:render>

#### PlatformIOの基本セットアップ手順
1. **VSCodeとPlatformIOのインストール**: VSCodeにPlatformIO拡張をインストール。M5Unified（M5Stackの統合ライブラリ）を使用する場合、ガイドに従って環境を構築。<grok:render card_id="26844d" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">0</argument>
</grok:render><grok:render card_id="ea3ad2" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">27</argument>
</grok:render>

2. **platformio.iniのサンプル設定**:
   NanoC6専用ボード定義（m5nanoc6）が利用可能。存在しない場合、ESP32-C6の汎用ボード（esp32-c6-devkitc-1-n4など）で代用可能ですが、ピン配置やライブラリで調整が必要。<grok:render card_id="4d34d2" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">31</argument>
</grok:render><grok:render card_id="dabf52" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">38</argument>
</grok:render>
   ```
   [env:m5nanoc6]
   platform = espressif32
   board = m5nanoc6  ; または esp32-c6-devkitc-1-n4
   framework = arduino  ; ESP-IDFを使う場合は espidf に変更
   upload_protocol = esptool
   monitor_speed = 115200
   lib_deps =
       m5stack/M5NanoC6@^1.0.0  ; M5NanoC6ライブラリ
       m5stack/M5Unified  ; オプション: 統合ライブラリ
   build_flags =
       -DARDUINO_USB_CDC_ON_BOOT=1  ; USBシリアル有効化
       -DBOARD_HAS_PSRAM=0  ; PSRAMなし
   ```
   - **board**: m5nanoc6が推奨。PlatformIOのボードリストに追加されていない場合、Espressifの最新プラットフォームを更新（`pio platform update espressif32`）。<grok:render card_id="6b3eef" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">2</argument>
</grok:render><grok:render card_id="b2e3a8" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">9</argument>
</grok:render>
   - **framework**: Arduinoでシンプル開発、ESP-IDFで高度な機能（Matter/Zigbee）。
   - **lib_deps**: M5NanoC6ライブラリを追加。PlatformIOのライブラリマネージャーでインストール。
   - **build_flags**: USB CDC有効化必須（NanoC6のシリアル通信用）。<grok:render card_id="075e03" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">8</argument>
</grok:render>

3. **ビルドとアップロード**:
   - PlatformIOターミナルで`pio run`でビルド、`pio run --target upload`でアップロード。
   - 初回接続時、ブートボタンを押しながらUSB接続（ブートローダーモード）。<grok:render card_id="cbfb6e" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">1</argument>
</grok:render>
   - 問題発生時: Arduino Core 3.2以上を確認（pioarduino forkで最新版取得）。<grok:render card_id="abe8ce" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">34</argument>
</grok:render>

Zigbee/Thread関連の場合、追加フラグ（`-DCONFIG_OPENTHREAD_ENABLED=1`など）が必要。<grok:render card_id="1bca6a" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">8</argument>
</grok:render> 最新のボードサポートはPlatformIOコミュニティで確認を。<grok:render card_id="b81943" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">2</argument>
</grok:render>

### Lチカ（LED点滅）のサンプルコード
NanoC6の青色LED（GPIO7）は標準デジタルピン制御で操作可能。M5NanoC6ライブラリを使って初期化。<grok:render card_id="929f40" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">10</argument>
</grok:render><grok:render card_id="06d3e3" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">45</argument>
</grok:render> 以下はPlatformIO/Arduinoフレームワークのシンプルな例（main.cppまたはsrc/main.cppに置く）。

```cpp
#include <Arduino.h>  // 必須
#include <M5NanoC6.h>  // M5NanoC6ライブラリ

#define BLUE_LED_PIN 7  // NanoC6の青LEDピン

void setup() {
  M5NanoC6.begin();  // ボード初期化（シリアルなど）
  pinMode(BLUE_LED_PIN, OUTPUT);  // ピンを出力に設定
}

void loop() {
  digitalWrite(BLUE_LED_PIN, HIGH);  // LEDオン
  delay(1000);  // 1秒待機
  digitalWrite(BLUE_LED_PIN, LOW);  // LEDオフ
  delay(1000);  // 1秒待機
}
```

- **ビルド方法**: 上記のplatformio.iniを使用。ライブラリ依存を追加。
- **動作**: LEDが1秒間隔で点滅。デバッグ用にシリアル出力追加可能（`Serial.println("Blink");`）。

### Matterを使う場合のサンプルコード
NanoC6はESP32-C6のMatterサポートを活用可能で、照明デバイスなどのエンドデバイスとして動作。Espressifのesp-matter SDKをPlatformIOで統合（ESP-IDFフレームワーク推奨）。<grok:render card_id="aabc60" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">26</argument>
</grok:render><grok:render card_id="39899b" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">37</argument>
</grok:render><grok:render card_id="084af9" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">39</argument>
</grok:render> MatterはThread/Zigbee over IPで、照明アプリ例としてLEDをMatterコントローラ（Home Assistantなど）から制御。

#### platformio.iniの設定例（ESP-IDF使用）
```
[env:m5nanoc6-matter]
platform = espressif32
board = esp32c6-devkitm-1  ; NanoC6に近いボード（調整必要）
framework = espidf
lib_deps = 
    espressif/esp-matter  ; Matter SDK（PlatformIOでインストール）
build_flags = 
    -DIDF_TARGET_ESP32C6
    -DCONFIG_MATTER_ENABLE=1
    -DCONFIG_OPENTHREAD_ENABLED=1  ; Threadサポート
monitor_speed = 115200
```

- **セットアップ**: esp-matterリポジトリをクローンし、PlatformIOプロジェクトに統合。ESP-IDF 5.1以上必須。<grok:render card_id="80efa8" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">39</argument>
</grok:render><grok:render card_id="9dea26" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">43</argument>
</grok:render>

#### 基本的なMatter Lighting Appのサンプルコード
Espressifのlighting-app例をNanoC6向けに適応（main/app_main.cpp）。LEDをMatterでオン/オフ制御。<grok:render card_id="d9298d" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">37</argument>
</grok:render> フルSDKインストール後、以下のような構造。

```cpp
#include <app/server/OnboardingCodesUtil.h>
#include <app/server/Server.h>
#include <core/CHIPError.h>
#include <lighting/LightingManager.h>
#include <platform/CHIPDeviceLayer.h>
#include <platform/ESP32/ESP32Utils.h>

#define LED_PIN 7  // NanoC6の青LEDピン

static LightingManager sLightingManager;

CHIP_ERROR AppTask::Init(void) {
    // ESP32デバイスレイヤー初期化
    CHIP_ERROR err = chip::DeviceLayer::PlatformMgr().InitChipStack();
    if (err != CHIP_NO_ERROR) return err;

    // Matterサーバー初期化
    err = chip::Server::GetInstance().Init();
    if (err != CHIP_NO_ERROR) return err;

    // LEDマネージャー初期化
    sLightingManager.Init(LED_PIN);

    return CHIP_NO_ERROR;
}

void AppTask::LightingActionEventHandler(AppEvent *aEvent) {
    // MatterイベントでLED制御
    if (aEvent->Type == AppEvent::kEventType_Lighting) {
        sLightingManager.Toggle();
    }
}

int main(void) {
    // アプリタスク起動
    AppTask::GetInstance().StartAppTask();
    return 0;
}
```

- **動作**: Matterコントローラからデバイスをコミッションし、LEDをリモート制御。フル実装はesp-matter/examples/lighting-appをベースにカスタム。<grok:render card_id="458fdd" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">43</argument>
</grok:render>
- **注意**: Matter開発にはESP-IDFツールチェーンとQRコード生成ツールが必要。テスト時はHome AssistantのMatterアドオン使用。<grok:render card_id="3a5cc1" card_type="citation_card" type="render_inline_citation">
<argument name="citation_id">37</argument>
</grok:render> 詳細はEspressifドキュメント参照。
