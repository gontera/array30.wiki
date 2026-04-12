# 前言
[OpenVanilla](https://openvanilla.org/) 是 macOS 平台上頗受歡迎的輸入法軟體，其於發布當時雖已內含的本人製作的行列輸入法鍵碼表，但因本站的行列輸入法鍵碼表不時更新，如果您急欲體驗最新鮮的行列輸入法，則可參考本篇文件，自行匯入更新行列輸入法鍵碼表。

# 下載行列30 輸入法鍵碼表
請至本站的 [OpenVanilla 行列輸入法鍵碼表頁面](https://github.com/gontera/array30/tree/master/OpenVanilla)下載。（如圖 1）

<img width="750" src="https://github.com/gontera/array30/blob/master/pics/ov_ar30.png" />

▲圖 1：行列30鍵碼表的下載頁面

檔名說明如下：
  * array-shortcode.cin：一、二級簡碼表格。
  * array-special.cin：特別碼表格。
  * array30.cin：行列30 輸入法鍵碼表。

以目前最新的 v2026-1.02 版本為例，鍵碼表檔名為 array30-OpenVanilla-big-v2026-1.02-20260407.cin。請於下載後，將它重新命名為 array30.cin。同理，如日後一、二級簡碼或特別碼表格有更新時，也請將它們下載到電腦中，並分別更名為 array-shortcode.cin 及 array-special.cin。

# 更新輸入法鍵碼表
1. OpenVanilla 執行檔位於 ~/資源庫/Input Methods/OpenVanilla.app 中，請以 Finder 找到它後，以滑鼠右鍵點擊並選擇「顯示套件內容」。（如圖 2）
1. 打開 /Contents/Resources/DataTables/Array/，覆蓋檔案夾中相同名稱的檔案。（如圖 3）
1. 登出再登入，即可套用新版的鍵碼表。

<img width="750" src="https://github.com/gontera/array30/blob/master/pics/ov_contents.png" />

▲圖 2：OpenVanilla app 所在位置

<img width="750" src="https://github.com/gontera/array30/blob/master/pics/ov_ar30_replace.png" />

▲圖3：以新版 array30.cin 覆蓋同名的檔案
