[vChewing（唯音）](https://vchewing.github.io/)（註：版號 4.1.2 之前的舊稱為「威注音」）是由孫志貴先生以蘋果原生的 Swift 語言開發，專為 macOS 平台使用的輸入法軟體 app。顧名思義，vChewing 的最初目的，是為了注音輸入的使用者；自從 vChewing 3.5.1 版開始，透過軟體內的「CIN 磁帶模式」載入 cin2 格式的行列輸入法鍵碼表格檔案，亦可完美實作行列輸入法；只要一個鍵碼表檔案，即可**完整實現行列一、二級簡碼、特別碼、* ? 查詢鍵**等行列30 輸入法的功能特色。

# 前置作業
1. 請至本人的 [github 頁面](https://github.com/gontera/array30/tree/master/cin2)下載 cin2 格式的行列輸入法鍵碼表（**建議下載「大字集版」**，即檔名有 "big" 的那一個）。
2. 自[唯音輸入法官網](https://vchewing.github.io/)下載唯音輸入法安裝檔並安裝之。

# 設定說明
1. 載入行列輸入法表格：請進入「唯音偏好設定」的「磁帶設定」頁籤，將先前下載的 cin2 格式鍵碼表載入（如圖 1）。
1. 設定行列簡碼的選字鍵：載入行列輸入法表格後，請接著進入「選字設定」頁籤，以鍵盤輸入的方式，將「選字鍵」自訂變更為「1234567890」（如圖 2）。
1. 最後的微調：在唯音的輸入法選單中，只勾選「模擬逐字選字輸入」一項（其他不建議打勾，如圖 3），完工！

![](https://github.com/gontera/array30/blob/master/pics/vChewing_pref1.png?raw=true)

▲圖 1：唯音的「磁帶設定」偏好設定

![](https://github.com/gontera/array30/blob/master/pics/vChewing_pref2.png?raw=true)

▲圖 2：唯音的「選字設定」偏好設定

![](https://github.com/gontera/array30/blob/master/pics/vChewing_menu.png?raw=true)

▲圖 3：唯音的輸入法選單