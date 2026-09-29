因為 macOS 並無內建行列10 輸入法，所以 Mac 使用者如果想要體驗行列10打字的樂趣，可透過 OpenVanilla 匯入本站提供的行列10 鍵碼表來實現。

## 選用輸入法鍵碼表的版本
本站的 [OpenVanilla 行列10 專區](https://github.com/gontera/array10/tree/master/OpenVanilla)提供了 3 個鍵碼表：標準版 (array10a)、大字集版 (array10b) 及全字集版 (array10c)，三者在支援的字集範圍不同，詳參本站[行列10 主頁面](https://github.com/gontera/array10)的說明。因為個人電腦處理器的效能及記憶體空間皆較手機高出甚多，建議選用全字集版 (array10c) 匯入 OpenVanilla，以得到最完整的字集支援。

接下來，我們將以行列10 全字集版為例進行說明。

## 匯入行列10 鍵碼表
1. 於 OpenVanilla 行列10 專區下載 `array10c-openvanilla-v2023-1.0-20230220.cin` 鍵碼表，並將它重新命名為 `array10c.cin`。
1. 於輸入法選單進入「OpenVanilla 偏好設定」，點選「加入新輸入法」並將 `array10c.cin` 匯入（如圖 1）。
1. 成功匯入後，進入「全行列10」的輸入法偏好設定，將「最大組字區（字根）長度」設定為 8（如圖 2）。
1. 於 OpenVanilla 輸入法選單點選「全行列10」（如圖3）。
1. 接下來，您就可以使用上排數字鍵輸入行列10 字根碼，輸入完畢請使用 Return/Enter 或空白鍵組字。

![OpenVanilla 加入新輸入法](https://github.com/gontera/array30/blob/master/pics/ov_import_table.png)

▲ 圖 1：匯入新輸入法

![全行列10 偏好設定](https://github.com/gontera/array30/blob/master/pics/ov_array10c.png)

▲ 圖 2：「全行列10」輸入法偏好設定

![OpenVanilla 輸入法選單](https://github.com/gontera/array30/blob/master/pics/ov_im_select.png)

▲ 圖 3：切換輸入法至「全行列10」

## 修改 plist，使行列10支援右側的數字鍵盤（大鍵盤專用，非必須）
如果您正在使用右側具有數字鍵盤的標準大鍵盤，可參考這一節的步驟，使行列10 完全使用數字鍵盤輸入文字，將帶來最完整的使用體驗。

1. 使用任一款文字編輯器（如「文字編輯」或 BBEdit 等）開啟 `~/資源庫/Preferences/org.openvanilla.OVIMTableBased.array10c.plist`。
1. 找出 `OnlyUseNumPadNumbersForRadicals` 字串，將其下一列的 `<false/>` 改為 `<true/>`（如圖 4），存檔後請重新開機。
1. 接下來，您便能使用右側的數字鍵盤打行列10 了，輸入完字根碼，可按下數字鍵盤右下角的 Enter 上字。

![修改 plist](https://github.com/gontera/array30/blob/master/pics/ov_plist_edit.png)

▲ 圖 4：修改 plist 檔案