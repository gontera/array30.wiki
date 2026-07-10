[ibus-array](https://github.com/lexical/ibus-array) 是筆者推薦使用的 Linux 行列輸入法軟體，ibus-array 0.3.0 使用的行列鍵碼表版本已更新至 v2026-1.02。如果您的 ibus-array 版號是 0.3.0 或者更新，則無需自行更新行列輸入法資料庫（除非未來行列輸入法的鍵碼表有再更新）。當然，未來如 array.db 再有更新時，您也能使用相同的方式自力更新。

# 找出 array.db 檔案的路徑
以 Fedora Linux 為例，ibus-array 的資料庫檔 array.db 係位於 `/usr/share/ibus-array/tables` 檔案夾中，這個路徑可能依據您使用的 Linux 發行版本而有所差異，您必須自行找出該檔案在您 Linux 系統中的真實路徑。您可打開 GNOME Nautilus（中文版譯為「檔案」），在根目錄 (/) 下點按放大鏡按鈕，再輸入 "array.db" 關鍵字做搜尋（如圖 1），請將找到的路徑記下，以備稍後使用。

![尋找 array.db 的路徑](https://github.com/gontera/array30/blob/master/pics/arraydb.png)

▲圖 1：使用 GNOME Nautilus 找尋 array.db 所在路徑

# 下載新版本 array.db
此處我們借用 fcitx5-array 的資料庫檔 array.db。ibus-array 與 fcitx5-array 皆使用 SQLite 格式的 array.db 資料庫檔，兩者不僅檔名相同，而且 array.db 亦能互通使用。fcitx5-array 的 array.db 的下載網址為 [https://github.com/ray2501/fcitx5-array/blob/master/data/array.db](https://github.com/ray2501/fcitx5-array/blob/master/data/array.db)。

# 更新 array.db
接下來，只要將方才下載的 array.db 資料庫檔案，覆蓋原先 ibus-array 使用中的同名檔案即可。請打開「終端機」輸入：

`sudo cp array.db /usr/share/ibus-array/tables/array.db`

以覆蓋原先的 array.db；在此之後，您便已立即完成套用新版鍵碼表（免登出再登入）。如果您的 array.db 並非位於 `/usr/share/ibus-array/tables`，則請在上述的終端機指令中替換 array.db 資料庫檔案的真實路徑，也就是輸入：

`sudo cp array.db /資料庫檔案的真實路徑/array.db`