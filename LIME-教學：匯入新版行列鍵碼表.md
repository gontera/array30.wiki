# 前言
LIME（萊姆輸入法）應該是目前 Android 平台最受歡迎的輸入法軟體框架之一，透過匯入網路上可取得的輸入法鍵碼表 (.cin)，即能夠在智慧手機上實作各種輸入法。支援 Android 16 的 LIME 6.x 在歷時多年後，已同時在 [Google Play 商店](https://play.google.com/store/apps/details?id=org.limeime)、[蘋果 App Store](https://apps.apple.com/tw/app/id6784694460) 及 [github](https://github.com/lime-ime/limeime/releases) 同時上架。目前 LIME 6.x 的行列30 及行列10 已分別內建本站提供的最新「標準版」鍵碼表 (array30-regular/array10a) 。惟如當使用者有擴充鍵碼表字集的需求，或是未來本站釋出鍵碼表更新時，請參考本篇文章自本站逕行下載鍵碼表匯入 LIME 使用。

# 選擇鍵碼表的版本
本人所製作的行列30 鍵碼表區分為兩個版本：**標準版 (ar30reg)** 及**大字集版 (ar30big)**；行列10 鍵碼表區分為三個版本：**標準版 (array10a)**、**大字集版 (array10b)** 及**全字集版 (array10c)**，其差異僅在於蒐錄的字集範圍（也就是支援的總字數）不同。想查詢目前 LIME 載入的行列30/行列10 版本，請進入 LIME app 的「輸入法」頁籤，點選輸入法名稱（行列30/行列10）即可。

<img width="300" src="https://github.com/gontera/array30/blob/master/pics/lime_ar30_version.png" />

▲圖：查詢輸入法鍵碼表的版本（以行列30 為例）

**在一般場合下，只需下載標準版來匯入**；但若你需要完整的罕用字輸入範圍，則請下載大字集版。如果您選擇匯入大字版本到手機裡，因為手機內含的字型並未包含全數罕用字，以致於打字時會看到許多「〿」符號，這表示你的手機字型因為缺字，而使用「〿」符號來代替所對應的字。一旦您將在手機打好的文字貼到電腦上，應該就能完整顯示那些原本在手機上所無的字。

# 新版鍵碼表的下載網址
* 行列30 (v2026-1.0)：[https://github.com/gontera/array30/tree/master/LIME](https://github.com/gontera/array30/tree/master/LIME)。標準版檔名為 array30-LIME-regular-v2026-1.0-20260623.lime，大字集版檔名為 array30-LIME-big-v2026-1.0-20260623.lime。
* 行列10 (v2023-1.0)：[https://github.com/gontera/array10/tree/master/LIME](https://github.com/gontera/array10/tree/master/LIME)。標準版檔名為 array10a-v2023-1.0-20260614.lime、大字集版檔名為 array10b-v2023-1.0-20260614.lime、全字集版檔名為 array10c-v2023-1.0-20260614.lime）

為便於瞭解，特將行列10 及行列30 鍵碼表支援 Unicode CJK 字集範圍的情形，彙整如下表：

|字集範圍|行列10 (v2023)|行列30 (v2026)|
|-----|-----|-----|
|Unicode CJK|array10a/b/c|ar30reg/ar30big|
|CJK Ext-A|array10a/b/c|ar30reg/ar30big|
|CJK Ext-B|array10b/c|ar30big|
|CJK Ext-C|array10c|ar30big|
|CJK Ext-D|array10c|ar30big|
|CJK Ext-E|array10c|ar30big|
|CJK Ext-F|array10c|ar30big|
|CJK Ext-G|array10c|ar30big|
|CJK Ext-H|-|ar30big|
|CJK Ext-I|-|ar30big|
|CJK Ext-J|-|ar30big|

# 匯入步驟

1. 先下載鍵碼表，請擇一選擇下載。例如，在行列30 為 array30-LIME-regular 或 array30-LIME-big；行列10 則為 array10a、array10b 或 array10c。
1. 進入 LIME，選擇欲匯入的輸入法（即行列30請選擇「行列」，行列10請選擇「行列10」），點取「移除輸入法」。為了讓 LIME 徹底忘掉先前殘留的記憶值（以便全面導入新版鍵碼表的定義），我建議關閉「刪除時備份已學習記錄」。
1. 再次點選進入欲匯入的輸入法（即「行列」或「行列10」），點取「匯入 .CIN / .LIME」。
1. 選擇方才於「步驟1.」所下載的新版鍵碼表，大功告成！
1. 現在，你可以測試剛才的匯入成果了。（請長按 LIME 鍵盤的空白鍵，切換到方才匯入的行列30/行列10輸入法）
