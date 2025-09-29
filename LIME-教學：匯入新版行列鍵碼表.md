# 前言
LIME 雖年久失修且已自 Google Play 商店下架，但它仍然是受到眾多本社團成員堅實擁護的安卓 (Android) 平台行列輸入法軟體 app。因為在 LIME 最終版本釋出後，本人仍持續維護行列鍵碼表並不時釋出新版，所以你若想套用這些新版鍵碼表到您的手機上，就必須自行匯入，而這就是本篇教學的目的。

本人已徵得 LIME 作者同意，將 LIME 最後一個版本（版號 v5.2.4-530）備份於[本人的 github 頁面](https://github.com/gontera/LIME-IME)。我在 Android 13 測試使用 LIME，功能雖大致正常，但建議在本站下載最新版的行列30 及行列10 鍵碼表；當您匯入取代內建於 LIME 的舊版鍵碼表後，將可享用最新的字集支援。

此外，因為 LIME apk 已無法安裝於 Android 15 系統及其後繼版本，網友 plateaukao 依據 LIME 釋出的原始碼，將其功能予以簡化後，改作為 [Sweet LIME](https://github.com/plateaukao/sweetlime)。本篇教學介紹在 LIME 匯入行列鍵碼表的方法，在 Sweet LIME 上同樣適用。

# 選擇鍵碼表的版本
本人所製作的行列30 鍵碼表區分為兩個版本：標準版 (array30-regular) 及大字集版 (array30-big)；行列10 鍵碼表區分為三個版本：標準版 (array10a)、大字集版 (array10b) 及全字集版 (array10c)，其差異僅在於蒐錄的字集範圍（也就是支援的總字數）不同。

**在一般場合下，只需下載標準版來匯入**；但若你需要完整的罕用字輸入範圍，則請下載大字集版。如果您選擇匯入大字版本到手機裡，因為手機內含的字型並未包含全數罕用字，以致於打字時會看到許多「〿」符號，這表示你的手機字型因為缺字，而使用「〿」符號來代替所對應的字。一旦您將在手機打好的文字貼到電腦上，應該就能完整顯示那些原本在手機上所無的字。

# 新版鍵碼表的下載網址
* 行列30： [https://github.com/gontera/array30/tree/master/OkidoKey](https://github.com/gontera/array30/tree/master/OkidoKey) （建議採用 for OkidoKey 的鍵碼表，標準版檔名為 array30-OkidoKey-regular-0.xx.cin、大字集版檔名為 array30-OkidoKey-big-0.xx.cin）
* 行列10： [https://github.com/gontera/array10/tree/master/LIME](https://github.com/gontera/array10/tree/master/LIME) （標準版檔名為 array10a-yyyymmdd.lime、大字集版檔名為 array10b-yyyymmdd.lime、全字集版檔名為 array10c-yyyymmdd.lime）

註：行列30 的標準版 (array30-regular) 與 行列10 的標準版 (array10a) 所蒐錄的字集範圍（字數）相同；而行列30 的大字集版 (array30-big) 與行列10 的全字集版 (array10c) 所蒐錄的字集範圍（字數）亦相同。

# 匯入步驟

1. 先下載鍵碼表，請擇一選擇下載。例如，在行列30 為 array30-regular 或 array30-big；行列10 則為 array10a、array10b 或 array10c。
1. 進入 LIME，選擇欲匯入的輸入法（即行列30請選擇「行列」，行列10請選擇「行列10」），點取「移除輸入法資料表」。為了讓 LIME 徹底忘掉先前殘留的記憶值（以便全面導入新版鍵碼表的定義），我建議不勾選「備份輸入法選字喜好」。
1. 再次點選進入欲匯入的輸入法（即「行列」或「行列10」），點取「匯入字根表」。
1. 選擇方才於「步驟1.」所下載的新版鍵碼表，大功告成！
1. 現在，你可以測試剛才的匯入成果了。
