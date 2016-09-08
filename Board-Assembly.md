## Step 1 - Check the parts
![](https://farm8.staticflickr.com/7256/26884551105_05cdf265c7_z_d.jpg)  
  
**Parts List：**  
  
| NO 	|        item        	| count 	|        note       |             	|  
|:----:	|:------------------:	|:----:	|:--------------:	|:-------------:    	|   
|  1.  	| Taiwanduino PCB  	|  1 	|               	|                       |     
|  2.  	| Atmega328P IC      	|  1 	|               	| ![][IC_PDIP_28P.png]  |  
|  3.  	| 25AA512 IC        	|  1 	|               	| ![][IC_PDIP_8P.png]  |  
|  4.  	| 28PIN IC Socket         	|  1 	|               	| ![][CON_IC_SOCKET_28P.png] |  
|  5.  	| 8PIN IC Socket          	|  1 	|               	| ![][CON_IC_SOCKET_8P.png] |  
|  6.  	| 6PIN 2.54mm female header	|  1 	|               	| ![][CON_Female_Header_6P.png] |  
|  7.  	| USB Mini-B DIP Connector	|  1 	|               	| ![][CON_USB_MINI_DIP.png] | 
|  8. 	| Tact Switch	|  1 	|               	| ![][SW_6x6.png]      |  
|  9.  	| LED	        |  2 	| 1xRed  1xYellow	| ![][LED_3mm.png]     |  
|  10. 	| 3.3V Zener Diode    	|  2 	|               	| ![][D_DO-35.png]     |  
|  11. 	| 1N5819 Schottky Diode 	  |  1 	|               	| ![][D_DO-41.png]     |  
|  12. 	| 2N2222A NPN Transistor    |  1 	|          | ![][TR_TO-92.png]    |  
|  13. 	| 16MHz Crystal     	      |  1 	|      	| ![][XTAL.png]        |  
|  14. 	| 100μF 16V Electrolytic Cap|  1 	|     | ![][E_CAP.png]       |  
|  15. 	| 22pF Ceramic Cap      	  |  2 	| marked 22        	| ![][C_5mm_SMALL.png] |  
|  16. 	| 0.1uF Ceramic Cap     	  |  3 	| marked 104        	| ![][C_5mm_LARGE.png] |  
|  17. 	| 10Ω Resistor            	|  1 	|         | ![][R_10.png]        |  
|  18. 	| 10kΩ Resistor           	|  1 	|      	| ![][R_10K.png]       |  
|  19. 	| 1.5kΩ Resistor          	|  1 	|        	| ![][R_1.5K.png]      |  
|  20. 	| 68Ω Resistor          	  |  2 	|      	| ![][R_68.png]        |  
|  21. 	| 220Ω Resistor           	|  2 	|       	| ![][R_220.png]       |  
|  22. 	| 1MΩ Resistor            	|  7 	|      	| ![][R_1M.png]        |  
|  23. 	| 16Ω 1W Speaker         	  |  1 	| marked 16Ω 1W      	| ![][SPEAKER.png]     |  
|  24. 	| Potentiometer        |  1 	|               	| ![][VR_VERT_R09.png] |  
  

## Step 2  R14 Resistor & Crystal Resonator
The golden rule of soldering boards is solder from the lower parts to higher parts, so start with the lowest R14 & Crystal  
Look the PCB markings for the parts location.    
![](https://farm8.staticflickr.com/7502/26884549215_da426d4878_z_d.jpg)  

## Step 3 LEDs & both IC Sockets
**Be careful for the LED polarity**, positive lead is marked with the "Plus" sign 
and the notched side of the IC socket needs to match to the notched mark on PCB.
![](https://farm8.staticflickr.com/7395/26884548175_7dc7f79a56_z_d.jpg)

## Step 4 Zener Diodes
Bent the both zener diodes into 180 degree from the marked side.   
![](https://farm8.staticflickr.com/7422/26791034032_aa1ea322ab_m_d.jpg)  
**Be careful for the polarity **also, face the marked side inside. 
![](https://farm8.staticflickr.com/7652/26850546296_7741cb72dd_z_d.jpg)  

## Step 5 Ceramic Capacitors
solder all the ceramic capacitors.  
![](https://farm8.staticflickr.com/7081/26816993991_170c30590f_z_d.jpg)  

## Step 6 Resistors, Diode and Transistor
Bent all the other resistor like the picture below then solder.  
![](https://farm8.staticflickr.com/7769/26611478550_aa6183b3b1_m_d.jpg)  
**Be careful for the polarity of diode and transistor**, assemble it as the picture below.  
![](https://farm8.staticflickr.com/7020/26816962661_6b671c5a59_z_d.jpg)  

## Step 7 Potentiometer, Electrolytic Capacitor,Button and USB socket
**Be careful for the polarity of the capacitor**, solder the positive lead to the side marked with a "Plus" sign.  
![](https://farm8.staticflickr.com/7263/26611473570_5cf6c85564_z_d.jpg)  
![](https://farm8.staticflickr.com/7687/26278756614_4abe6f7c08_z_d.jpg)  

## Step 8 MCU and Speaker
Assamble the Atmega328 MCU to 28 pin socket, make sure the notched-end side is inline with the same notched-end mark on the PCB.
Also solder your speaker to JP3, note that it doesn't have polarity so solder it in the way you want :D.
![](https://farm8.staticflickr.com/7262/26611455670_e7bc85ddb6_z_d.jpg)

<!-- 3D示意圖連結對應 -->
  [C_5mm_LARGE.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/C_5mm_LARGE.png>  
  [C_5mm_SMALL.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/C_5mm_SMALL.png>  
  [CON_Female_Header_6P.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/CON_Female_Header_6P.png>  
  [CON_IC_SOCKET_8P.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/CON_IC_SOCKET_8P.png>  
  [CON_IC_SOCKET_28P.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/CON_IC_SOCKET_28P.png>  
  [CON_USB_MINI_DIP.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/CON_USB_MINI_DIP.png>  
  [D_DO-35.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/D_DO-35.png>  
  [D_DO-41.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/D_DO-41.png>  
  [E_CAP.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/E_CAP.png>  
  [IC_PDIP_8P.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/IC_PDIP_8P.png>  
  [IC_PDIP_28P.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/IC_PDIP_28P.png>  
  [LED_3mm.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/LED_3mm.png>  
  [R_1.5K.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/R_1.5K.png>  
  [R_1M.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/R_1M.png>  
  [R_10.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/R_10.png>  
  [R_10K.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/R_10K.png>  
  [R_68.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/R_68.png>  
  [R_220.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/R_220.png>  
  [SPEAKER.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/SPEAKER.png>  
  [SW_6x6.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/SW_6x6.png>  
  [TR_TO-92.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/TR_TO-92.png>  
  [VR_VERT_R09.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/VR_VERT_R09.png>  
  [XTAL.png]: <https://raw.githubusercontent.com/dcadc/TaiwanDuino_Components/master/rendered/SIZED_TRANSPARENT_BG/XTAL.png>  