OS-6 延伸題：AssignmentQueue by 8 LEDs
1. 實驗目標
本實驗旨在利用 Raspberry Pi Pico 結合 FreeRTOS 作業系統，透過 Queue (佇列) 機制實現任務間通訊（Inter-Task Communication）。由一個生產者任務產生隨機數值，發送至佇列後，再由消費者任務接收並驅動 8 顆 LED 顯示對應的二進制數值。

2. SOP (標準作業程序)
為了成功編譯並執行本專案，請遵循以下步驟：

環境配置：

確保電腦已安裝 ARM GCC Toolchain 與 CMake。

設定環境變數 PICO_SDK_PATH 指向你的 Pico SDK 安裝路徑。

專案初始化：

在 VSCode 中開啟 AssignmentQueue 資料夾。

執行 CMake: Configure 指令（快速鍵 Ctrl+Shift+P），並選擇編譯器為 GCC for arm-none-eabi。

編譯專案：

點擊下方狀態列的 Build 或按下 F7 進行編譯。

編譯完成後，於 build/ 資料夾中取得 main.uf2 檔案。

燒錄韌體：

按住 Pico 上的 BOOTSEL 鍵不放，接上 USB 線連至電腦。

將 main.uf2 拖放入電腦辨識出的 RPI-RP2 磁碟機中。

驗證結果：

觀察板載藍色 LED 是否閃爍。

確認外接的 8 顆 LED 是否每隔 3 秒隨機更換二進制顯示狀態。

3. 技術說明：Queue (佇列)
什麼是 Queue？
在 FreeRTOS 中，Queue 是任務與任務之間交換資料的主要機制。它具有以下特性：

FIFO (First-In-First-Out)：先進先出，確保資料的順序性。

Thread-Safe：內建鎖定機制，防止多個任務同時存取造成資料錯誤。

Blocking：當佇列為空時，接收任務可以進入阻塞狀態（不佔用 CPU），直到有新資料進入。

本專案中的運作邏輯
Producer (MainTask)：
使用 rand() 函數產生一個 8-bit 的隨機數，並呼叫 xQueueSend() 將數值推入 xAssignmentQueue。

Consumer (DisplayTask)：
使用 xQueueReceive() 持續監聽佇列。一旦收到數值，便呼叫 LED 驅動函數（如 CounterAgent::blink）更新燈號狀態。

4. 硬體接線參考
Blue LED: GPIO 0 (On-board)

LED 0-7: 分別接至 GPIO 2, 3, 4, 5, 6, 7, 8, 9 (需接限流電阻)
