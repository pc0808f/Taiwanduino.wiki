##Step 1 安裝驅動程式(Windows only)
   Windows 8 之後由於微軟的限制,安裝沒有簽章過的驅動程式需要先經過設定
   請先到[解除驅動程式強制簽章](https://github.com/will127534/Arduino_Taiwan/wiki/%E8%A7%A3%E9%99%A4%E9%A9%85%E5%8B%95%E7%A8%8B%E5%BC%8F%E5%BC%B7%E5%88%B6%E7%B0%BD%E7%AB%A0)設定,對於Mac與linux的用戶來說,可以不用安裝驅動程式,直接跳過這步驟就好
   
   如果已經設定過了,到/software/Driver/再usbasp.inf按右鍵選安裝
   安裝完成之後,可以到裝置管理員確認  
   如圖:  

   ![](http://i.imgur.com/FkS5GOB.png)

## Step 2 安裝Arduino Board file
   把/software/Arduino plugin/底下的資料夾複製到Arduino IDE的資料夾底下  
   OR,用Arduino Borads manager  
   https://will127534.github.io/Taiwanduino/package_Taiwanduino_index.json

## Step 3 \上傳/
   打開最經典的範例 Blink 位於檔案>範例>Basic>Blink  
   還有工具>板子  
     如果要用USB上傳,選擇Taiwanduino(USB),Programer選Taiwanduino  
     如果要用FTDI上傳,選擇Taiwanduino(FTDI),另外也要選擇Com port  
   按下板子的Reset鍵之後上傳,應該可以看到台灣中部的LED燈再閃爍了,順帶一提中部的Led就是pin D13  



