# Led drivers - IC to manage HUB75 led panels

## Multiplexers
| **ID code** | **Type** | **Brand**   | **Datasheet** | **Status** |  **Lib/Module**   |      **link**      |
|----------|:----------:|:------------:|:-------------:|:------:|:------------:|:-------------------|
| 74HC138 | 138 | [Chipone][Chipone] | yes | ![][s6] | DMD_RGB |  LNikon 40x20/s5 panel | 
| DP32019 | 138 | [Depuw][Depuw] | - | ![][s6] | DMD_RGB | [issue 23](https://github.com/board707/DMD_STM32/issues/23) |
| DP32020 | 595 | [Depuw][Depuw] | - | ![][s6] | DMD_SHIFTREG | [issue 38](https://github.com/board707/DMD_STM32/issues/38) |
| ICND3018 | 595? | [Chipone][Chipone] | yes | ![][s5] | hzeller lib |  [ESP32-HUB75-MatrixPanel-DMA/issues/437](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/437) |
| ICND2012 | 138 | [Chipone][Chipone] | yes | ![][s6] | DMD_RGB | my 64x32/s16 FM6126 panel |
| ICND2013 | 138 | [Chipone][Chipone] | yes | ![][s6] | DMD_RGB | [Arduino.ru](https://forum.arduino.ru/t/dmd-stm32-biblioteka-dmd-matricz-dlya-stm32-i-rp2040/8573/423?u=b707) |
| ICND2018 | 595 | [Chipone][Chipone] | yes | ![][s4] | DMD_SHIFTREG  | - |
| TC4538  | 138? | Fuman | yes | ![][s3]  | DMD_RGB |  [issue 79](https://github.com/board707/DMD_STM32/issues/79)  |
| SM5158  | 595 | [SunMoon Micro][SunMoon] | - | ![][s6] | DMD_SHIFTREG | [issue 104](https://github.com/board707/DMD_STM32/issues/104) |
| SM5166  | 138 | [SunMoon Micro][SunMoon] | yes | ![][s6] | DMD_RGB | my 128x64/s32 FM6353 panel, Foxjone 64x32/s8 panel |
| SM5266  | DE-595 | [SunMoon Micro][SunMoon] | yes |  ![][s0] | - | [ESP32-HUB75-MatrixPanel-DMA/issues/164](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/164) | 
| SM5368  | 595 | [SunMoon Micro][SunMoon] | yes | ![][s6] | DMD_SHIFTREG | [Arduino.ru](https://forum.arduino.ru/t/dmd-stm32-biblioteka-dmd-matricz-dlya-stm32-i-rp2040/8573/250?u=b707) | 
| MW5566P  | 595 | - | - | ![][s5] | DMD_SHIFTREG | [rpi-rgb-led-matrix.discourse.group](https://rpi-rgb-led-matrix.discourse.group/t/cannot-get-panel-to-display-anything/1156) | 
| VB5628  | 138 | [Suzhou Caigen IC Co.][VBase] | - | ![][s4] | - | [ESP32-HUB75-MatrixPanel-DMA/issues/645](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/645) | 
| VB5658  | 595 | [Suzhou Caigen IC Co.][VBase] | - | ![][s4] | - | - | 
| RT5957  | 595 | Raffar Corp. | yes | ![][s4] | DMD_SHIFTREG | [ESP32-HUB75-MatrixPanel-DMA/issues/121](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/121) | 
| HX6016 | 138 | ? | - | ![][s4] | DMD_RGB | [rpi-rgb-led-matrix.discourse.group](https://rpi-rgb-led-matrix.discourse.group/t/p5-1921-64x32-8s/1161) | 
| TC7258 | 138 | Fuman | yes | ![][s6] | DMD_RGB | my 64x32/s16 panel |
| TC7260 | 138 | Fuman | yes | ![][s4] | DMD_RGB | - |
| TC7262 | 138 | Fuman | yes |![][s6] | DMD_RGB | [issue 80](https://github.com/board707/DMD_STM32/issues/80)  |
| TC7263 | 138 | Fuman | - | ![][s4] | DMD_RGB | - |
| TC7558 | 595 | Fuman | yes | ![][s4] | DMD_SHIFTREG | [ESP32-HUB75-MatrixPanel-DMA/issues/448](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/448) |
| TC7559 | 595 | Fuman | yes | ![][s6] | DMD_SHIFTREG | [ESP32-HUB75-MatrixPanel-DMA/issues/806](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/806) |



## LED drivers 
| **ID code** | **Type** | **Brand**   | **Datasheet** | **Status** |  **Lib/Module**   |      **link**      |
|----------|:----------:|:------------:|:-------------:|:------:|:------------:|:-------------------|
| DP3216  | standard | [Depuw][Depuw] | = | ![][s6] | DMD_RGB | [Arduino.ru](https://forum.arduino.ru/t/dmd-stm32-biblioteka-dmd-matricz-dlya-stm32-i-rp2040/8573/250?u=b707) | 
| DP3246  |  dual latch/config  | [Depuw][Depuw]  | yes  | ![][s1] | - | [rpi-rgb-ledmatrix discourse group](https://rpi-rgb-led-matrix.discourse.group/t/qiangli-q2-5-128x64-output-is-white-bars/1187) | 
| DP3153  | S-PWM | [Depuw][Depuw] | yes | ![][s0]  | - | [rpi-rgb-ledmatrix discourse group](https://rpi-rgb-led-matrix.discourse.group/t/qiangli-32x32-p6-panel-with-dp3153s-dp32020a-b-no-output-on-rp2040/1191) |
| DP3264  | S-PWM | [Depuw][Depuw] | yes | ![][s7] |  DMD_SPWM | my 128x64/s16 panel |
| DP3265  | S-PWM | [Depuw][Depuw] | yes | ![][s7] |  DMD_SPWM | limited support as DP3264, see [issue 201](https://github.com/board707/DMD_STM32/issues/201) |
| DP3364  | S-PWM | [Depuw][Depuw] | yes | ![][s0]  | - | [issue 91](https://github.com/board707/DMD_STM32/issues/91) |
| ICND1065   |   S-PWM  | [Chipone][Chipone]   | - | ![][s7] |  DMD_SPWM | [PR 199](https://github.com/board707/DMD_STM32/pull/199) | 
| ICND2037   |   standard  | [Chipone][Chipone]  | yes  | ![][s6] | DMD_RGB | Foxjone 64x32/s8 panel |   
| ICND2038   |   dual latch/config  | [Chipone][Chipone]  | yes  | ![][s6] | DMD_RGB | my 64x32/s16 panel | 
| ICND2045   |   dual latch/config  | [Chipone][Chipone]   | -  | ![][s1] | - | [Chipone](https://www.chiponeic.com/qydt/363) |   
| ICND2055   |   S-PWM  | [Chipone][Chipone]   | - | ![][s7] |  DMD_SPWM | my 128x64/s32 panel |  
| ICND2153   |   S-PWM  | [Chipone][Chipone]   | -  | ![][s7] |   DMD_SPWM | Compatible with FM6353 code | 
| SM16127  | S-PWM ? | [SunMoon Micro][SunMoon] | - | ![][s0]  | - | - | 
| SM16169  | SM-PWM | [SunMoon Micro][SunMoon] | - | ![][s0]  | - | - | 
| SM16206  | standard | [SunMoon Micro][SunMoon] | yes | ![][s4]  | - | [Arduino.ru](https://forum.arduino.ru/t/dmd-stm32-biblioteka-dmd-matricz-dlya-stm32-i-rp2040/8573/225?u=b707) | 
| SM16207  | standard | [SunMoon Micro][SunMoon] | yes | ![][s6] | DMD_RGB | LNikon 40x20/s5 panel | 
| SM16208  | standard | [SunMoon Micro][SunMoon] | yes | ![][s6] | DMD_RGB | [Arduino.ru](https://forum.arduino.ru/t/dmd-stm32-biblioteka-dmd-matricz-dlya-stm32-i-rp2040/8573/250?u=b707) | 
| SM16227  | dual latch/config | [SunMoon Micro][SunMoon] | yes | ![][s6] | DMD_RGB | LNikon 80x40/s10 panel | 
| SM16237  | dual latch/config | [SunMoon Micro][SunMoon] | yes | ![][s6] | DMD_RGB | my 128x64/s32 panel | 
| SM16306  | standard | [SunMoon Micro][SunMoon] | yes | ![][s6] | DMD_RGB | [Arduino.ru](https://forum.arduino.ru/t/dmd-stm32-biblioteka-dmd-matricz-dlya-stm32-i-rp2040/8573/423?u=b707) |
| SM16380  | SM-PWM | [SunMoon Micro][SunMoon] | yes |  ![][s7] | DMD_SPWM | my 128x64/s32 panel |
| TC5020 | standard | Fuman | yes | ![][s6] | DMD_RGB | my 32x16/s8 panel | 
| DP5124 | standard | [Depuw][Depuw] | - | ![][s6] | DMD_RGB | [issue 83](https://github.com/board707/DMD_STM32/issues/83) |
| DP5125 | standard | [Depuw][Depuw] | - | ![][s6] | DMD_RGB | [issue 23](https://github.com/board707/DMD_STM32/issues/23) |
| DP5135 | standard | [Depuw][Depuw] | - | ![][s6] | DMD_RGB | [issue 125](https://github.com/board707/DMD_STM32/issues/125), [issue 145](https://github.com/board707/DMD_STM32/issues/145) |
| RUL6024 | dual latch/config | ? | - | ![][s6] | DMD_FM6126 | Compatible with FM6126 code |
| FM6047 | dual latch/config | Fuman | yes | ![][s5] | ? | [ESP32-HUB75-MatrixPanel-DMA/issues/836](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/836) |
| FM6124 | standard | Fuman | yes | ![][s6] | DMD_RGB | my 64x64/s32 panel | 
| FM6126 | dual latch/config | Fuman | yes | ![][s6] | DMD_FM6126 | my 64x32/s16 FM6126 panel |
| FM6353 | s-PWM | Fuman | - | ![][s7] |  DMD_SPWM | my 128x64/s32 FM6353 panel |
| FM6363 | s-PWM | Fuman | - | ![][s7] |  DMD_SPWM | my 64x32/s16 FM6363 panel |
| FM6373 | s-PWM | Fuman | - | ![][s7] |  DMD_SPWM | my 64x32/s8 FM6373 panel |
| SC6616 | standard | Silan | - | ![][s6] | DMD_RGB | my 64x32/s16 SC6616s panel |
| CNS7263 | s-PWM | Zhongke | - | ![][s0] | - | [ESP32-HUB75-MatrixPanel-DMA/discussions/936](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA/discussions/936) |
| MY9868 | standard | My-Semi | - | ![][s5] | DMD_RGB | [ESP32-HUB75-MatrixPanel-DMA/issues/835](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-DMA/issues/835) |



### Legend:

* ![][s6] - Tested with DMD_STM32 library
* ![][s5] - Tested with other HUB75 libraries
* ![][s7] - Experimental PWM driver support, only with DMD_STM32 special code
* ![][s4] - Supposed to work by datasheet
* ![][s3] - No data, reported as fail
* ![][s1] - Supposed to not support by datasheet
* ![][s0] - Confirmed as not compatible



## Appendix: Untested data

This section contains names of related chips, found on manufacturer's sites and generally in the net. The information about the driver's types may not be accurate.

### Chipone (ICND)

<details>
<summary>Click here to view</summary>

* [Multiplexers](https://www.chiponeic.com/tmpld) 

    * Type 138:   
        2012, 2013

    * SR (595) type:   
        2018, 2019, 3018, 3018

* [LED Drivers](https://www.chiponeic.com/pwmsg) 

    * Standard:  
        2037  

    * s-PWM:   
        1063, 1065, 1069, 2055, 2065, 2069, 2150, 2152, 2153, 2165, 2168, 2169, 3065, 3069
</details>

### Depuw (DP)

<details>
<summary>Click here to view</summary>

* [Multiplexers](http://www.depuw.com/productlist_50_86.html) 

    * Type 138:   
        32019

    * Type 595:  
        32020, 32029, 32030

* [LED Drivers](http://www.depuw.com/productlist_50_85.html) 

    * Standard:  
        3216, 3246, 5124, 5125 

    * s-PWM:  
        3264, 3265, 3269, 3295, 3299
</details>

### Fuman (FM / TC)

<details>
<summary>Click here to view</summary>

* [Multiplexers](https://www.superchip.cn/front/productLeftOther?id=28&&pid=2) 

    * Type 138:  
        7258, 7262, 7263 

    * Type 595:  
        7519, 7558, 7559

* [LED Drivers](https://www.superchip.cn/front/productLeftOther?id=27&&pid=2)

    * Standard:   
        5020, 6047(?)

    * EPWM:    
        6353, 6356, 6363, 6555, 6565, 6569
</details>

### Ledsic (LS)

<details>
<summary>Click here to view</summary>

* [Multiplexers](https://www.ledsic.com.cn/product?2) 

    * Type DE-595:  
        9735

    * Type 595:  
        9736, 9737, 9739

* [LED Drivers](https://www.ledsic.com.cn/product?1)

    * Standard:   
       

    * PWM:    
        9929, 9930, 9931, 9935, 9936, 9937, 9956
</details>

### Zhongke Xin IC (CNS)

<details>
<summary>Click here to view</summary>

[Description (CH)](https://m.isle.org.cn/news/detail/enterprises?lang=zh&id=554)

* Multiplexers 

    * Standard:  
      
    * Type 595:  
        3018, 3019

* LED Drivers

    * Standard:   
       

    * PWM:    
        7153, 7253, 7263
</details>


***

(C) 2024 board707

This table is a part of [DMD_STM32](https://github.com/board707/DMD_STM32) library. If you found this info helpful, do not forget to star my repository.

If you find any inaccuracies in this table, please let me know in the issue or discussion section. If you have experience using LED panels with chips that are not in the table, I would appreciate the information.

[s8]: img/dmdstm32_icon.jpg "Only DMD_STM32 library"
[s7]: img/special7_icon.jpg "Only special code"
[s6]: img/tested6_icon.jpg "Fully tested"
[s5]: img/tested5_icon.jpg "Tested"
[s4]: img/ndata4_icon.jpg "Supposed to work"
[s3]: img/ndata3_icon.jpg "No data"
[s1]: img/fail1_icon.jpg "Probably fail"
[s0]: img/fail0_icon.jpg "Failed"

[Chipone]: https://www.chiponeic.com/
[Depuw]: http://www.depuw.com 
[SunMoon]: http://www.chinaasic.com
[VBase]: http://www.vbase.com.cn/

