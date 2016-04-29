##Step 0 什麼是PCM?
   [PCM (Pulse Code Modulation)](https://zh.wikipedia.org/wiki/%E8%84%88%E8%A1%9D%E7%B7%A8%E7%A2%BC%E8%AA%BF%E8%AE%8A)是一種類比音訊資料的儲存格式，PCM將訊號的強度依照同樣的間距分成數段（[取樣](https://zh.wikipedia.org/wiki/%E5%8F%96%E6%A8%A3))，然後用獨特的數位記號（通常是二進位）來量化。
(https://github.com/will127534/Arduino_Taiwan/wiki/%E8%A7%A3%E9%99%A4%E9%A9%85%E5%8B%95%E7%A8%8B%E5%BC%8F%E5%BC%B7%E5%88%B6%E7%B0%BD%E7%AB%A0)設定
   
   如果已經設定過了,到/software/Driver/再usbasp.inf按右鍵選安裝
   安裝完成之後,可以到裝置管理員確認  
   如圖:  

   ![](http://i.imgur.com/FkS5GOB.png)

## Step 2 安裝Arduino Board file
   把/software/Arduino plugin/底下的資料夾複製到Arduino IDE的資料夾底下  

## Step 3 \上傳/
   打開最經典的範例 Blink 位於檔案>範例>Basic>Blink  
   還有工具>板子  
     如果要用USB上傳,選擇Arduino_Taiwan(USB)  
     如果要用FTDI上傳,選擇Arduino_Taiwan(FTDI),另外也要選擇Com port  
   按下上傳,應該可以看到台灣中部的LED燈再閃爍了  