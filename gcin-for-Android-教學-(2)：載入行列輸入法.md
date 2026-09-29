當您安裝好 gcin 或 gcinfree 之後，應該可以在你手機裡的 app 清單中找到「gcin 輸入法設定」，請點擊進入（畫面如圖1）。

<img width="300" src="https://github.com/gontera/array30/blob/master/pics/gcin_app.png" />

▲圖1：「gcin 輸入法設定」app 畫面。

再接續進行下列步驟：
1. 進入「下載輸入法」選擇所要載入的輸入法模組。在此處我們勾選「行列」及「行列10」（如圖2），按擊左下角的「下載」鈕之後，你將發現 ar30.gtab 及 array10a.gtab 檔名文字已變為綠色字，代表行列輸入法模組已成功下載。
1. 點選輸入法模組檔名前面的圓點，做為當你啟動 gcin 輸入文字時的內定的輸入法。
1. 最後點擊右下角的「儲存」，即完成載入。

<img width="300" src="https://github.com/gontera/array30/blob/master/pics/gcin_im_list.png" />

▲圖2：已下載的輸入法模組呈現綠色，請將它們打勾並選擇其中一個（圓點）做為啟動 gcin 時的內定輸入法，再按下「儲存」完成掛載。

下面這一段訊息很重要，因為 **gcin 資料庫後台提供的「行列」及「行列10」版本已倒退回早期有問題的版本**，敬請參考下列說明，檢視您所載入「行列」或「行列10」是否為舊版；如為舊版，強烈建議您儘速更新 gcin 輸入法表格為 ar30-regular (v2026-1.1) 及 array10a-gcin-v2023-1.0。

> 經聯繫 gcin 作者，獲知其不同意從輸入法資料庫後台置入行列 ar30-regular (v2026) 新版，更發現作者已調整 gcin 後台資料庫收錄的行列輸入法版本。本人已逐一檢視 gcin 內含的行列輸入法版本；截至 2026/04/14 為止，檢測結果如下：
> 1. 行列30 (ar30, ar30-regular)：已降版為與 Windows XP 相容，僅支援 Unicode CJK 統一表意字元，約 2 萬字，刪除對 CJK Ext-A 的支援。
> 2. 大行列30 (ar30-big)：為 v2026-1.02 版。
> 3. 行列10 (array10a)：已降版為 2010 年發行的最初版本，該版本有「的」(53) 誤植為 (51)，以及「鬥」(33) 誤植為 (31) 的問題。
>
> 本人特別在此呼籲：**如果你正在使用 gcin for Android，請儘速參考本站 [gcin for Android 教學 (3)：掛載新版行列輸入法模組](https://github.com/gontera/array30/wiki/gcin-for-Android-%E6%95%99%E5%AD%B8-(3)%EF%BC%9A%E6%8E%9B%E8%BC%89%E6%96%B0%E7%89%88%E8%A1%8C%E5%88%97%E8%BC%B8%E5%85%A5%E6%B3%95%E6%A8%A1%E7%B5%84)一文，下載最新版本的 .gtab 表格（行列30 為 ar30-regular.gtab、行列10 為 array10a-gcin-v2023-1.0-20230214.gtab），自行將 .gtab 表格匯入 gcin 使用。**
>
> 那麼，要如何檢測您 gcin 行列30 或行列 10 的版本呢？其實不難，請在 gcin 行列30 中輸入 CJK Ext-A 的首字「㐀」(4- 1- 8^) 做為測試基準，如果候選字區沒有出現這個字，則表示你 gcin 行列30 是舊的版本。另請在 gcin 行列10 中輸入 (51) 或 (31)，如果候選字區出現「的」或「鬥」，則表示你的 gcin 行列10 是舊版。

在打字過程中如需變更使用的輸入法（如：切換為「注音」），請長按螢幕鍵盤右下角「Enter 鍵」（如圖 3），就可以選擇接下來要使用的輸入法了（如圖 4）。

<img width="300" src="https://github.com/gontera/array30/blob/master/pics/gcin_kb1.png" />
<img width="300" src="https://github.com/gontera/array30/blob/master/pics/gcin_kb2.png" />

▲圖3（左）：螢幕鍵盤，長按右下角的 Enter 鍵可進入切換輸入法的選擇畫面。<br>
▲圖4（右）：點擊要接下來要使用的輸入法名稱。

gcin 提供的功能設定細項很多，在圖 1 的「設定」按鍵裡（上述「下載輸入法」按鍵的右邊），如經過適當設定，搭配實體藍牙鍵盤將有十分接近於 Windows 的文字輸入體驗（包括完整的一、二級簡碼及特別碼。也就是說，你在 Windows 上能打多快，在 Android 上面就能打多快！）。