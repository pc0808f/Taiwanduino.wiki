##Step 0 什麼是PCM?
   **[脈衝編碼調變 (Pulse Code Modulation - PCM)](https://zh.wikipedia.org/wiki/%E8%84%88%E8%A1%9D%E7%B7%A8%E7%A2%BC%E8%AA%BF%E8%AE%8A)**是一種類比音訊資料的儲存格式，PCM將訊號的強度依照同樣的間距分成數段（[取樣](https://zh.wikipedia.org/wiki/%E5%8F%96%E6%A8%A3))，然後用獨特的數位記號（通常是二進位數值）來[量化](https://zh.wikipedia.org/wiki/量化_(信號處理))。

   [![](http://i.imgur.com/Njs88PY.png?1)](http://i.imgur.com/Njs88PY.png)
   >一個週期的sine波被量化成0到255的8位元數值

   既然叫做脈衝"編碼"調變，最種要的當然就是所謂的"編碼"。在本次範例裡，我們使用的是最簡單的 **unsigned 8 bit PCM** 進行編碼。也就是如上圖把音樂的波行縮放至0到255，總共256個位階的資料。

   **取樣頻率 (Sampling Frequency)** 即每一秒內所紀錄或播放的資料點(samples)數。在這個範例中，我們使用 **8KHz 的取樣頻率**，代表每一秒的音訊是由 *8000筆資料* 所組成。

   Audacity是一支相當優秀的音訊處理軟體，以下說明會教你如何使用Audacity搭配二進位編輯器匯出 8KHz 取樣率的 unsigned 8 bit PCM 格式

## Step 1 啟動 Audacity
   如果您還沒有安裝Audacity音訊編輯程式，請參考 安裝Audacity
   
   

## Step 3 \上傳/
   打開最經典的範例 Blink 位於檔案>範例>Basic>Blink  
   還有工具>板子  
     如果要用USB上傳,選擇Arduino_Taiwan(USB)  
     如果要用FTDI上傳,選擇Arduino_Taiwan(FTDI),另外也要選擇Com port  
   按下上傳,應該可以看到台灣中部的LED燈再閃爍了  