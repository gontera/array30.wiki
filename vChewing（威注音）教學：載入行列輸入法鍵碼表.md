[vChewing（威注音）](https://vchewing.github.io/)是由孫志貴先生以蘋果原生的 Swift 語言開發，專為 macOS 平台使用的輸入法軟體 app。顧名思義，vChewing 的最初目的，是為了注音輸入的使用者；自從 vChewing 3.5.1 版開始，透過軟體內的「CIN 磁帶模式」載入 cin2 格式的行列輸入法鍵碼表格檔案，亦可近乎完美地實作行列輸入法。

# 前置作業
1. 請至本人的 [github 頁面](https://github.com/gontera/array30/tree/master/cin2)下載 cin2 格式的行列輸入法鍵碼表（**建議下載「大字集版」**，即檔名有 "big" 的那一個）。
2. 自[威注音官網](https://vchewing.github.io/)下載威注音安裝檔，並請安裝威注音主程式。

# 設定說明
1. 請進入「威注音偏好設定」的「磁帶設定」頁籤，將先前下載的 cin2 格式鍵碼表載入（如圖1）。
2. 在威注音選單中，只勾選「模擬逐字選字輸入」一項（其他不建議打勾，如圖2），便能啟用行列輸入法。

![](https://github.com/gontera/array30/blob/a44d996b358433bb0c2a7fb1b96a0377fbfdeb98/pics/vChewing_pref.png)

▲圖 1：威注音的「磁帶設定」偏好設定

![](https://github.com/gontera/array30/blob/a44d996b358433bb0c2a7fb1b96a0377fbfdeb98/pics/vChewing_menu.png)

▲圖 2：威注音的輸入法選單