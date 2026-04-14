gcin for Windows 內建的行列輸入法表格，是本人多年前所提供的。因為 gcin for Windows 軟體已久未更新，如果想體驗行列輸入法新版（如 v2023-1.0 版）或是日後行列輸入法有更新時，可參考本頁面的方法自行匯入。

# 下載 .gtab 輸入法表格模組
請進入本人 github 網站的 [gcin 行列30輸入法鍵碼表頁面](https://github.com/gontera/array30/tree/master/gcin)（如圖 1），裡面副檔名為 .gtab 的東西，就是最新版的行列輸入法表格模組。

![下載 gcin 鍵碼表](https://github.com/gontera/array30/blob/master/pics/github_ar30_gcin.png)

▲ 圖 1：下載行列輸入法的 .gtab 表格模組

# 覆蓋 .gtab 檔案
以目前最新的 v2026-1.0/1.02 版為例，將從上一節下載的 .gtab 表格重新命名如下：
* ar30-regular-v2026-1.0-20260329.gtab：重新命名為 ar30.gtab。（此為 gcin 的「小行列」）
* ar30-big-v2026-1.02-20260407.gtab：重新命名為 ar30-big.gtab。（此為 gcin 的「行列」）

然後，把 ar30.gtab 及 ar30-big.gtab 複製進 C:\Program Files (x86)\gcin\table，並覆蓋同名的檔案；你可能需要輸入管理者密碼，以完成此步驟。

最後請重新啟動 gcin，以套用最新版的表格模組。