# 前言
LIME 雖年久失修且已自 Google Play 商店下架，但它仍然是受到眾多本社團成員堅實擁護的安卓 (Android) 平台行列輸入法軟體 app。因為在 LIME 最後版本釋出後，本人仍持續維護行列鍵碼表並不時釋出新版，所以你若想套用這些新版鍵碼表到您的手機上，就必須自行匯入，而這就是本篇教學的目的。

本人已徵得 LIME 作者同意，將 LIME 最後一個版本（版號 v5.2.4-530）備份於[本人的 github 頁面](https://github.com/gontera/LIME-IME)。我在 Android 13 測試使用 LIME，功能雖大致正常，但建議在本站下載最新版的行列30 及行列10 鍵碼表；當您匯入取代內建於 LIME 的舊版鍵碼表後，將可享用最新的字集支援。

# 選擇鍵碼表的版本
本人所製作的行列輸入法鍵碼表，區分為兩個版本：標準版及大字集版，兩者收錄的字集範圍不同。在一般場合下，你只要下載標準版來匯入即可；但若你需要完整的罕用字輸入範圍，則請下載大字集版。（不過，你手機亦可能會因為內建字型並未包含全數的罕用字，以致於打字時會看到許多「〿」符號，這表示你的手機字型缺少那個「字」並且系統將自動改以顯示「〿」符號代替。一旦將手機打好的文字貼到電腦上，應該就能正常顯示那些原本在手機上缺少的字）

# 新版鍵碼表的下載網址
* 行列30： [https://github.com/gontera/array30/tree/master/OkidoKey](https://github.com/gontera/array30/tree/master/OkidoKey) （建議採用 for OkidoKey 的鍵碼表，標準版檔名為 array30-OkidoKey-regular-0.xx.cin、大字集版檔名為 array30-OkidoKey-big-0.xx.cin）
* 行列10： [https://github.com/gontera/array10/tree/master/LIME](https://github.com/gontera/array10/tree/master/LIME) （標準版檔名為 array10a-yyyymmdd.lime、大字集版檔名為 array10b-yyyymmdd.lime）

# 匯入步驟

1. 先下載新版鍵碼表，請擇一選擇下載「標準版」或「大字集版」。
1. 進入 LIME，選擇欲匯入的輸入法（即行列30請選擇「行列」，行列10請選擇「行列10」），點取「移除輸入法資料表」。為了讓 LIME 徹底忘掉先前殘留的記憶值（以便全面導入新版鍵碼表的定義），我建議不勾選「備份輸入法選字喜好」。
1. 再次點選進入欲匯入的輸入法（即「行列」或「行列10」），點取「匯入字根表」。
1. 選擇方才於「步驟1.」所下載的新版鍵碼表，大功告成！
1. 現在，你可以測試剛才的匯入成果了。
