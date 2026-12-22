# Open-Source MIDI Platform

以 Arduino 相容硬體為核心的開源 MIDI 平台，為音樂科技教育、電子音樂創作與互動裝置原型提供可理解、可修改、可擴充的硬體基礎。平台整合 MIDI 控制、General MIDI 音源與多種輸入模組，可作為獨立音源，也可連接傳統 MIDI 或 USB-MIDI 設備。

本專案源自國立清華大學音樂科技相關碩士論文《Development of an Open-Source MIDI Platform for Music Technology Education》（2025）。論文 PDF 收錄於 [`fb261002012007.pdf`](fb261002012007.pdf)。

## 功能特色

- 支援 5-pin DIN MIDI IN、OUT 與 THRU。
- 支援 USB-MIDI 裝置模式，並可搭配 USB Host Shield 2.0 連接 USB-MIDI 控制器。
- 內建 General MIDI 音源，可將 MIDI 訊息轉成音訊輸出。
- 提供 Grove 與 Arduino Shield 擴充介面，方便連接感測器與其他模組。
- 提供旋鈕、按鍵與電容觸控鍵盤等模組，支援控制變化、打擊墊與音符輸入等互動方式。
- 硬體設計檔與韌體範例開放，適合學習 MIDI、Arduino 韌體及基本電子電路。

## 系統架構

平台由三個部分組成：

1. **核心控制板**：以 ATmega32U4（Arduino Leonardo 相容架構）為主控，整合 MIDI 通訊、SAM2195 General MIDI 音源，以及 Grove、Shield 擴充介面。
2. **輸入模組**：類比旋鈕與數位按鍵各提供 8 個輸入，透過多工器減少所需的微控制器腳位；觸控模組以 MPR121 提供 12 個觸控通道，每個模組可設定不同 I²C 位址，最多可串接 4 個模組，形成 48 鍵輸入。
3. **USB 主機擴充板**：採用 MAX3421E 的 USB Host Shield 2.0，讓核心控制板可以連接 USB-MIDI 鍵盤或控制器。

## Repository 內容

| 目錄／檔案 | 內容 |
| --- | --- |
| `00.Firmware/` | Arduino 韌體範例，目前包含 `Demo` 與 `Demo2` |
| `01.MainBoard/` | 核心控制板 Altium 設計檔、電路圖與 PDF 輸出 |
| `02.KEYs/` | 觸控鍵盤模組設計檔與 PDF 輸出 |
| `03.PADs/` | 數位打擊墊／按鍵模組設計檔與 PDF 輸出 |
| `04.KNOBs/` | 類比旋鈕模組設計檔與 PDF 輸出 |
| `fb261002012007.pdf` | 系統設計與研究說明論文 |

## 韌體範例

- `00.Firmware/Demo/`：讀取最多四個 MPR121 觸控模組，將觸控與釋放轉成 MIDI Note On／Off，並以按鍵切換音域。
- `00.Firmware/Demo2/`：展示 MPR121、旋鈕、按鍵與 USB Host Shield 2.0 的整合；包含 USB-MIDI 到序列 MIDI 的轉送程式。

韌體使用 Arduino IDE 或相容的 Arduino 工具鏈建置。請依所使用的範例安裝相應函式庫，包括 MIDI Library、USB Host Shield 2.0、Adafruit MPR121，以及 Arduino `Wire`／`SPI` 函式庫。硬體腳位與接線請先對照各目錄中的電路圖；USB Host Shield 2.0 另需連接 Shield 與 ICSP 的 SPI 腳位，並依論文說明配置 SS 與 INT 腳位。

> `Demo` 與 `Demo2` 是不同用途的範例，使用前請檢查各自程式中的腳位、MIDI 通道及模組位址設定，並按實際接線調整。

## 研究展示結果與限制

論文展示系統使用四個 MPR121 模組組成 48 鍵觸控鍵盤，並搭配旋鈕及按鍵模組控制 General MIDI 音源。以硬體訊號量測的 MIDI Note On 至音訊輸出延遲約為 **10 ms**。

觸控鍵盤目前只有觸碰／放開狀態，沒有力度感應；平面鍵盤也沒有黑白鍵高度差，演奏手感因此受限。論文提出後續可發展模組化教材、進行教具測試，並在音樂科技教育場域推廣教案。

## 參考資料

- 論文：[`fb261002012007.pdf`](fb261002012007.pdf)
- [Arduino MIDI Library](https://github.com/FortySevenEffects/arduino_midi_library)
- [Arduino MIDIUSB](https://github.com/arduino-libraries/MIDIUSB)
- [USB Host Shield 2.0](https://github.com/felis/USB_Host_Shield_2.0)
- [Adafruit MPR121 Library](https://github.com/adafruit/Adafruit_MPR121)

## 授權

本專案包含硬體設計及韌體範例，但目前 repository 未提供明確的專案授權條款。若要散布、修改或用於商業用途，請先確認各檔案與第三方函式庫的授權；專案維護者可於此處補上適用的硬體與軟體授權資訊。
