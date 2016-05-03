首先要提到的是,這張板子的目的  
其實這張板子是在Openlab.Taipei 週三來碗Arduino的聚會時,提出的idea  
我當初的目的是讓大家都能焊接出一個台灣形狀的Arduino相容版  

基本上,這個目的就先限制住了零件的選擇,我基本上只能選DIP的零件  
這時候我第一個想到的其實是用Attiny85的版本,畢竟國內外N堆人都曾經做過同樣的東西  

不過這時候CoWorker DC提到了想要加撥放器的功能,基本上就是PWM播放Wav檔案  
這時候Attiny85的問題就是Pin腳太少,不拔下來沒辦法燒錄,這時候剛好想起來之前Adafruit做過的[Trinkit pro](https://www.adafruit.com/product/2000)  
用的就是Atmega328 + V-USB的bootloader,做到類似Attiny85 USB開發板那種,用GPIO模擬USB HID  
然後以此作為上傳的通道  

又為了存放Wav檔,所以另外加了SPI Flash,然後再把其中一個PWM pin拉出來,配合2N2222 + 電阻 + 喇叭,做完撥放器的部分  
然後配合電容式觸控,就可以完成撥放器的功能了

於是最後就變成這樣了,電容觸控需要一堆1M歐姆,USB也需要幾個Zener+電阻,還有一個SPI Flash  
最後的Layout其實真的很緊迫,畢竟還需要留個PAD給電容觸控  

只有鵝鑾鼻+觸控點我確定是刻意挑位置放的,鵝鑾鼻其實是因為在Layout的時候剛好柯P在一日雙塔  
然後就...那我也來多個LED當燈塔好了,不過北端沒地方放了,所以只放了一個鵝鑾鼻  

