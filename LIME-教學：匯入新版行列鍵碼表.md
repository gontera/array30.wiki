# 前言
LIME 應該是目前 Android 平台最受歡迎的輸入法軟體框架，透過匯入網路上可取得的輸入法鍵碼表 (.cin)，即能夠在智慧手機上實作各種輸入法。支援 Android 16 的 LIME 6.x 在歷時多年後，終於在 github 更新上架，請至 github 的 [LIME IME 計畫網頁](https://github.com/lime-ime/limeime)下載更新。目前 LIME 6.x 的行列30 及行列10 已分別內建本站提供的 array30-regular-v2026-1.0 以及 array10a-v2023-1.0 最新版鍵碼表。惟如當使用者有擴充鍵碼表字集的需求，或是未來本站釋出鍵碼表更新時，請參考本篇文章自行下載新版鍵碼表並匯入 LIME 使用。

# 選擇鍵碼表的版本
本人所製作的行列30 鍵碼表區分為兩個版本：標準版 (array30-regular) 及大字集版 (array30-big)；行列10 鍵碼表區分為三個版本：標準版 (array10a)、大字集版 (array10b) 及全字集版 (array10c)，其差異僅在於蒐錄的字集範圍（也就是支援的總字數）不同。

**在一般場合下，只需下載標準版來匯入**；但若你需要完整的罕用字輸入範圍，則請下載大字集版。如果您選擇匯入大字版本到手機裡，因為手機內含的字型並未包含全數罕用字，以致於打字時會看到許多「〿」符號，這表示你的手機字型因為缺字，而使用「〿」符號來代替所對應的字。一旦您將在手機打好的文字貼到電腦上，應該就能完整顯示那些原本在手機上所無的字。

# 新版鍵碼表的下載網址
* 行列30 (v2026-1.0/1.02)： [https://github.com/gontera/array30/tree/master/OkidoKey](https://github.com/gontera/array30/tree/master/OkidoKey) （建議採用 for OkidoKey 的鍵碼表，標準版檔名為 array30-OkidoKey-regular-0.xx.cin、大字集版檔名為 array30-OkidoKey-big-0.xx.cin）
* 行列10 (v2023-1.0)： [https://github.com/gontera/array10/tree/master/LIME](https://github.com/gontera/array10/tree/master/LIME) （標準版檔名為 array10a-yyyymmdd.lime、大字集版檔名為 array10b-yyyymmdd.lime、全字集版檔名為 array10c-yyyymmdd.lime）

註：行列30 的標準版 (array30-regular) 與 行列10 的標準版 (array10a) 所蒐錄的字集範圍（字數）相同，支援字集皆至 **CJK Ext-A**；而行列30 的大字集版 (array30-big, v2026-1.02) 支援字集至 **CJK Ext-J**，行列10 的全字集版 (array10c, v2023-1.0) 支援字集至 **CJK Ext-G**。

# 匯入步驟

1. 先下載鍵碼表，請擇一選擇下載。例如，在行列30 為 array30-regular 或 array30-big；行列10 則為 array10a、array10b 或 array10c。
1. 進入 LIME，選擇欲匯入的輸入法（即行列30請選擇「行列」，行列10請選擇「行列10」），點取「移除輸入法資料表」。為了讓 LIME 徹底忘掉先前殘留的記憶值（以便全面導入新版鍵碼表的定義），我建議不勾選「備份輸入法選字喜好」。
1. 再次點選進入欲匯入的輸入法（即「行列」或「行列10」），點取「匯入字根表」。
1. 選擇方才於「步驟1.」所下載的新版鍵碼表，大功告成！
1. 現在，你可以測試剛才的匯入成果了。
