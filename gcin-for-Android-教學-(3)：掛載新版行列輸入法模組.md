行列輸入法支援的鍵碼表仍持續更新中，在這一篇裡，將為您說明將最新版行列輸入法模組載入 gcin 的方法。

> 經聯繫 gcin 作者，獲知其不同意從輸入法資料庫後台置入行列 (ar30-regular) v2026 新版，更發現作者已調整 gcin 後台資料庫收錄的行列輸入法版本。本人已逐一檢視 gcin 內含的行列輸入法版本；截至 2026/04/14 為止，檢測結果如下：
> 1. 行列30 (ar30, ar30-regular)：已降版為與 Windows XP 相容，僅支援 Unicode CJK 統一表意字元，約 2 萬字，刪除對 CJK Ext-A 的支援。
> 2. 大行列30 (ar30-big)：為目前最新的 v2026-1.02 版。
> 3. 行列10 (array10a)：已降版為 2010 年發行的最初版本，該版本有「的」(53) 誤植為 (51)，以及「鬥」(33) 誤植為 (31) 的問題。
>
> 本人特別在此呼籲：**如果你正在使用 gcin for Android，請儘速從本人的 github 頁面下載最新版本的 .gtab 表格（行列30 為 ar30-regular-v2026-1.0、行列10 為 array10a-gcin-v2023-1.0），並參考本教學頁，自行將 .gtab 表格匯入 gcin 使用。**
>
> 那麼，要如何檢測您 gcin 行列30 或行列 10 的版本呢？其實不難，請在 gcin 行列30 中輸入 CJK Ext-A 的首字「㐀」(4- 1- 8^) 做為測試基準，如果候選字區沒有出現這個字，則表示你 gcin 行列30 是舊的版本。另請在 gcin 行列10 中輸入 (51) 或 (31)，如果候選字區出現「的」或「鬥」，則表示你的 gcin 行列10 是舊版。

# 下載 .gtab 輸入法模組
首先進入本人 github 的 gcin [行列30](https://github.com/gontera/array30/tree/master/gcin) 或[行列10](https://github.com/gontera/array10/tree/master/gcin) 輸入法鍵碼表頁面（如圖 1），裡面有副檔名為 .gtab 的東西，就是最新版的行列輸入法模組。

<img width="750" src="https://github.com/gontera/array30/blob/master/pics/github_ar30_gcin.png" />

▲圖1：選擇想要下載的行列輸入法模組版本 (.gtab)

## 行列30 (v2026-1.0/1.02)
* 標準版 (regular)：收錄 Unicode 內碼為 4 位數 16 進位之中日韓 (CJK) 漢字，包括 Unicode CJK 以及 Ext-A 字集範圍，合計約 27,000 字。gcin 內建輸入法對應的模組是 ar30.gtab，建議使用這個版本即可。
* 大字集版 (big)：完整收錄 Unicode CJK Ext-A/B/C/D/E/F/G/H/I/J 字集範圍的中日韓漢字，gcin 內建輸入法對應的模組是 ar30-big.gtab。因為此版本支援字數超過 10 萬字，已遠超出手機字型所蒐錄的字數範圍，如將此版本輸入法模組掛載進手機，除了浪費手機的記憶空間外，且當你輸入罕用字時，可能會看見許多「〿」符號，代表你手機的字型沒有定義該字（也就代表您的作業系統有缺字）。

## 行列10 (v2023-1.0)
* 標準版 (array10a)：收錄字集範圍為 CJK 統一表意字元以及延伸 A 區 (CJK Ext-A)，與行列30 的標準版 (ar30-regular) 相同；建議匯入此版本即可。
* 大字集版 (array10b)：除了標準版的內容外，並增加收錄 CJK Ext-B。
* 全字集版 (array10c)：除了大字集版的內容外，並增加收錄 CJK Ext-C/D/E/F/G。除非有特殊需求，否則不建議匯入手機使用。

為便於瞭解，特將行列10 及行列30 鍵碼表支援 Unicode CJK 字集範圍的情形，彙整如下表：

|字集範圍|行列10 (v2023)|行列30 (v2026)|
|-----|-----|-----|
|Unicode CJK|array10a/b/c|ar30-regular/big|
|CJK Ext-A|array10a/b/c|ar30-regular/big|
|CJK Ext-B|array10b/c|ar30-big|
|CJK Ext-C|array10c|ar30-big|
|CJK Ext-D|array10c|ar30-big|
|CJK Ext-E|array10c|ar30-big|
|CJK Ext-F|array10c|ar30-big|
|CJK Ext-G|array10c|ar30-big|
|CJK Ext-H|-|ar30-big|
|CJK Ext-I|-|ar30-big|
|CJK Ext-J|-|ar30-big|

（註：有關 Unicode 中日韓漢字進一步的資訊，可參考[維基百科的說明](https://zh.wikipedia.org/wiki/%E4%B8%AD%E6%97%A5%E9%9F%93%E7%B5%B1%E4%B8%80%E8%A1%A8%E6%84%8F%E6%96%87%E5%AD%97)）

# 匯入 gcin
在這個例子中，我以標準版的行列30 輸入法模組為例進行示範（檔名為 ar30-regular-v2026-1.0-20260329.gtab），請下載輸入法模組並將它傳入手機裡，再進行下列步驟：
1. 點開「gcin 輸入法工具」app，進入「下載輸入法」畫面。
1. 點擊螢幕底部的「新增」按鍵，選擇方才下載的 ar30-regular-v2026-1.0-20260329.gtab（如圖 2），按下「儲存」將輸入法模組存入手機中。
1. 對於既有的舊版 ar30.gtab，你可選擇保留或刪除；如果不想保留，請於勾選後按「刪除」鍵，即可刪除舊有模組並清出手機空間。
1. 將步驟 2 匯入手機的新版模組打勾，再按一次「儲存」（如圖 3）以完成載入，即可於螢幕鍵盤中切換使用。

<img width="300" src="https://github.com/gontera/array30/blob/master/pics/gcin_upload_ar30reg.png" />
<img width="300" src="https://github.com/gontera/array30/blob/master/pics/gcin_ar30_checked.png" />

▲圖2（左）：裝載行列輸入法模組 .gtab 檔案。<br>
▲圖3（右）：將要掛載的輸入法模組打勾，按「儲存」即完成載入。