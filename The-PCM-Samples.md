##Step 0 什麼是PCM?
   **[脈衝編碼調變 (Pulse Code Modulation - PCM)](https://zh.wikipedia.org/wiki/%E8%84%88%E8%A1%9D%E7%B7%A8%E7%A2%BC%E8%AA%BF%E8%AE%8A)**是一種類比音訊資料的儲存格式，PCM將訊號的強度依照同樣的間距分成數段（[取樣](https://zh.wikipedia.org/wiki/%E5%8F%96%E6%A8%A3))，然後用獨特的數位記號（通常是二進位數值）來[量化](https://zh.wikipedia.org/wiki/量化_(信號處理))。

   [![](http://i.imgur.com/Njs88PY.png?1)](http://i.imgur.com/Njs88PY.png)
   >一個週期的sine波被量化成0到255的8位元數值  

   既然叫做脈衝"編碼"調變，最種要的當然就是所謂的"編碼"。在本次範例裡，我們使用的是最簡單的 **unsigned 8 bit PCM** 進行編碼。也就是如上圖把音樂的波行縮放至0到255，總共256個位階的資料。  

   **取樣頻率 (Sampling Frequency)** 即每一秒內所紀錄或播放的資料點(samples)數。在這個範例中，我們使用 **8KHz 的取樣頻率**，代表每一秒的音訊是由 *8000筆資料* 所組成。  

   Audacity是一支相當優秀的音訊處理軟體，以下說明會教你如何使用Audacity搭配二進位編輯器 (Notepad++ HEX Viewer外掛模組) 匯出 8KHz 取樣率的 unsigned 8 bit PCM 格式成所需要的陣列  

## Step 1 啟動 Audacity
   如果您還沒有安裝Audacity音訊編輯程式，請參考 安裝Audacity  
   ![啟動 Audacity](http://imgur.com/gcwEHjR.png)  

## Step 2 匯入音訊
   開啟上方選單列的 [檔案] → [匯入] → [音訊]  
   ![匯入音訊](http://imgur.com/AOZ0tp8.png)   

   選定您要轉換的音訊檔，完成後按下 [確定] 來匯入  
   ![選定您要轉換的音訊檔](http://imgur.com/gcwEHjR.png)  

## Step 3 轉換為單聲道
   至上方選單列 [軌道] → [立體聲音軌轉換為單聲道]  
   ![轉換為單聲道](http://imgur.com/hF9odD3.png)  

## Step 4 選擇與縮放工具
   至上方六格工具欄內，選擇 [I] 符號的選擇工具  
   ![選擇工具](http://imgur.com/sBlwAoy.png)  
   
   如果需要縮放波形圖，也可以使用縮放工具，或按鍵盤上的 [Ctrl] 配合滑鼠滾輪來縮放  
   ![縮放工具](http://imgur.com/SkOraBn.png)  

## Step 5 選取區段
   使用選擇工具選定要轉換為 PCM Samples 的區段  
   ![選取區段](http://imgur.com/Xopcg0X.png)  

## Step 6 分割並新增
   開啟上方選單列的 [編輯] → [Clip Boundaries] → [分割並新增]  
   ![分割並新增](http://imgur.com/yKpp028.png)  

## Step 7 刪除原音軌
   按下原來音軌左上角的 [X] 來刪除音軌  
   ![刪除原音軌](http://i.imgur.com/vGP6AnK.png)  
   
## Step 8 移動選擇的音軌
   開啟上方選單列的 [軌道] → [當對齊時移動選擇部分] → [起點對齊原點]  
   ![移動選擇的音軌](http://i.imgur.com/hliOmnp.png)  
   
## Step 9 更改專案取樣頻率
   至左下角 [專案頻率(赫茲)] 選單 更改匯出時的取樣頻率為 8000 (Hz)  
   ![更改專案取樣頻率](http://i.imgur.com/ftDn7LN.png)  
   
## Step 10 匯出音軌
   至上方選單列選擇 [檔案] → [匯出音訊]  
   ![檔案 → 匯出音訊](http://i.imgur.com/RCFkztJ.png)  

   變更存檔類行為：其他非壓縮格式檔案  
   ![變更存檔類行為](http://i.imgur.com/wQDMCXb.png)  

   然後按下 [選項] 按鈕，更改  
   標頭：WAV (Microsoft)  
   編碼：Unsigned 8 bit PCM  
   ![格式選項](http://i.imgur.com/KGfICma.png)  

   更改完成後，輸入新檔名並按下 [存檔]  
   您會看到以下 [編輯後設資料] 視窗，不要變更，按 [確定] 即可  
   ![存檔](http://i.imgur.com/ZzXkWrX.png)  

   
## Step 11 啟動 Notepad++
   如果您還沒有安裝 Notepad++ 文字編輯器，請參考 安裝 Notepad++   
   ![啟動 Notepad++](http://i.imgur.com/eXWI84C.png)  
   
## Step 12 安裝 Hex-Editor 外掛
   至上方選單列 [外掛模組] → [Plugin Manager] → [Show Plugin Manager]  
   ![Show Plugin Manager](http://i.imgur.com/O0e30E0.png)  

   在 Plugin Manager 視窗，找到 HEX-Editor 的選項打勾  
   然後記得按下右下角的 [Install] 按鈕  
   ![Install Plugin](http://i.imgur.com/ybRAybi.png)  
   
   出現以下提示視窗請選擇 [是] 安裝程式會自動重新啟動您的 Notepad++  
   ![Restart NP++](http://i.imgur.com/AvD3Var.png)  
   重新啟動以後就安裝完成了  
   
## Step 13 開啟匯出的 .wav檔 
   按下左上角的 [開啟舊檔] 按鈕  
   ![刪除原音軌](http://i.imgur.com/DVXBMTP.png)  

   選定您要先前匯出的.wav檔，完成後按下 [開啟]   
   ![選定您要先前匯出的.wav檔](http://i.imgur.com/bvMcluj.png)  
   
   ![剛剛匯出熱騰騰的wav檔](http://i.imgur.com/fgVw34U.png)  

## Step 14 開啟 HEX-Editor 外掛
   開啟後會是亂碼沒錯，不過不要緊張，這時就派出我們準備已久的道具 "HEX Editor"  
   至上方選單列 [外掛模組] → [HEX-Editor] → [View in HEX]  
   ![HEX Editor](http://i.imgur.com/0NiwibR.png)  

## Step 15 找到data
   如果您先前有匯出正確的格式，可以在第 3 行第 5 ~ 8 列的位置  
   找到 "data" 四個字元的16進位碼 "64 61 74 61"  
   ![找到data](http://i.imgur.com/PvXRdRz.png)  
   
   data往左代表Microsoft WAV格式的檔頭，就如同一個容器一般  
   data往右的字元，會有一組二進位的 Samples 大小紀錄(Subchunk1Size)，位在第 3 行第 9 ~ c 列的位置  
   Samples 大小紀錄之後才會是PCM Samples 詳細說明請[點此](http://soundfile.sapp.org/doc/WaveFormat/)  
   ![Samples 大小紀錄](http://i.imgur.com/8sG6GMK.png)  
   
   如果您先前有繪出正確的格式，可以在第 3 行第 5 ~ 8 列的位置  
   找到 "data" 四個字元的16進位碼 "64 61 74 61"  
   ![找到data](http://i.imgur.com/PvXRdRz.png)  

## Step 3 \上傳/
   打開最經典的範例 Blink 位於檔案>範例>Basic>Blink  
   還有工具>板子  
     如果要用USB上傳,選擇Arduino_Taiwan(USB)  
     如果要用FTDI上傳,選擇Arduino_Taiwan(FTDI),另外也要選擇Com port  
   按下上傳,應該可以看到台灣中部的LED燈再閃爍了  