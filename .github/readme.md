
# AD9259 ADC source synchronous DDR interface (LVDS).

---

#### <mark>***Notes :*** 
***1. Works with 350MHz DDR clock.***

***2. Based on  [xapp524](https://docs.amd.com/v/u/en-US/xapp524-serial-lvds-adc-interface)*** 

---

## 1. Design considerations.


### 1.1. **AD9259 ADC :** 
Data sheet : **[AD9259](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9259.pdf)** 

* AD9259 ADC is Quad, 14-Bit, 50 MSPS with Serial LVDS 1.8 outputs.

    ![alt text](image-3.png){ width=45% } 

2. **AD9259 data and clock outputs timing.**  
When clkin to ADC9259 is 50MHz and output resolution is 14bit (2-s complement) :

    ![alt text](image-4.png){ width=90% } 

3. **AD9259 ADC parameters:**

    * serial data bit rate : $ {14}\cdot 50Mhz = 700Mhz $
    * D_A/B/C/D data outputs UI width : $ 1/700 \cdot 10^6=1.4285 ns$   
    * DDR clock frequency (DCO output) : $350Mhz$

    * There is typically $90^o$ shift in DCO clock relative to D_A/B/C/D data outputs (according to ADC's data sheet $t_{DATA} = \frac{UI}{2} \pm300$ ps)


### 1.2. **IDELAYE2 parameters in Kintex FPGA  and eye width measurement.**

* IDELAYE2 can move input data form 0 to 31 taps (32 positions).
* The single tap resolution depends of reference clock of IDELAYCTRL.
* IDELAYCTRL must be instantiated to calibrate IDELAYE2 blocks to compensate them for voltage/temperature changes. 
* IDELAYCTRL block needs reference clock input (REFCLK) that is typically 200MHz. REFCLK clock frequency options are limited. For example, we cannot use the 350 MHz DCO clock input from the ADC as REFCLK.
    The 7-series IDELAYCTRL REFCLK must be within one of these windows 
* DS182 gives the exact limits for each speed grade:
--             about 200 MHz (190–210), **supported on all speed grades**
--             about 300 MHz (290–310), faster speed grades only
--             about 400 MHz (390–410), fastest speed grades only
* According to DS182, average Tap Delay at 200 MHz = 78ps, at 300 MHz = 52ps, and at 400 MHz = 39ps.

* When REFCLK of IDELAYCTRL is 200Mhz, the IDELAYE2 full span is $2.5ns$ ($78ps \cdot 32 =  2.5 ns$), i.e. <mark>1.8*UI</mark> ($\frac{2.5ns}{1.4ns} = 1.8 \cdot UI$).

    However, this delay range is not sufficient in all cases. 
    Accurately measuring the full eye width requires crossing both edges of the eye, including the associated jitter regions. However, this condition is not always met. 
    1. When the available delay span intersects the jitter region twice, it is possible to measure the entire eye width. In this case, after finish the scan, sampling point will be set in the middle of the measured eye (middle of W area in following picture).

    ![alt text](image-1.png)


    2. Another situation appears when the scan starts somewere between one eye's borders and finishes between adjucent eye's borders, crossing the jitter region only once. In this case maximum jitter size  at eye end can not be grater than 0.2UI, otherwise the scan would cross the eye twice.  
    
    ![alt text](image-26.png)   
    

     Lets show what limits the maximum jitter value at the end of the eye. 
      Lets divide the scan region into two sub-regions A and B , according to the above picture. 
      Sub-regions A and B cross jitter area only once (and partially). Otherwise we would get the case of two jitter boundaries crossing.
      One of the following must occure : $A>B$ or $B>A$ or $A=B$. 
      Because the scan meets jitter region only once,  following takes place: 
    $$ \max \{A,B\} \geq \frac {scan\_span}{2}= 0.9\cdot UI $$ 
    So in this case, or A or B must be at least 0.9 UI.
 
  
    * If $B>A$ : 
    In this case the region of size $B\geq0.9UI$ is free of second jitter appearance. Let D be the region without data damage within B. So we can set the sampling point at the middle of region D:  
    $$\text {sampling point} = C+\frac{D}{2} $$
     
     


    *  Now if $A>B$ or $A=B$ :    
    $$
    \text {sampling point} = \frac{E}{2}
    $$         
    ![alt text](image-27.png)


### 1.2. **Three options to perform bit allingment.**
  

Bit alignment calibration will be used to bring the sampling clock to the middle of data eye. There are 3 options to perform bit alignment :
* <mark>**The first option**</mark> is to change position of the serial clock relative to serial data, and after it perform word alignment using FRAME_CLK from ADC as reference for bitslip operation, while do the same bitslip to all data inputs in each ISERDESE2 block.

    This approach in done in **[xapp524]( https://docs.amd.com/v/u/en-US/xapp524-serial-lvds-adc-interface)**.

    According to xapp524 the phase between clock output of BUFIO and DCLK input can be compensated using IDELAYE2 block and ISERDESE2 block.

    ![alt text](image-8.png)
        The appnote supposes that serial data and clock traces routing between AD9259 and FPGA inputs are well matched by PCB design (all data and clock traces have equal length and have no impedance discontinuties). 
        In addition, the appnote assumes that ***"the internal delay within FPGA from the package-pad to the D input of each ISERDESE2 is equal for all signals"***. This assumption should be verified, because so far, I have not found any other document that explicitly states the same idea.
        According to xapp524, the only problem under above assumptions is that both clock buffers BUFIO and BUFR insert large unknown delay to serial clock input path (relative to UI size of 1.4285 ns, in our case, see figures below). 
        So there is only a need to  compensate position of clock signal back relative to serial data, using IDELAYE2 block.     
        ![{alt text}](image-5.png){width=90%}
        ![{alt text}](image-6.png){width=90%}

* <mark>**The second option**</mark> is to calibrate position of  each serial data input signal separately relative to clock input (without change of clock input position from ADC). For this purpose we must use 4 different IDELAYE2 blocks with separate control logic for each serial data input. ***This option can be used in  general case when we can't garantee that all data signals have the same delay.*** I already showed that the total span of IDELAYE2 block (1.8UI) is anough to perform bit synchronization for any relative position between the data and clock.


* <mark>**The third option**</mark> combines two above options: calibration of clock input at first stage and calibration of each serial data signal relative to clock input at second stage. But it is redundant because the second option already solves the problem. 



This design uses the second option to perfrom the calibration because it is most general. 

The desired test pattern output of AD9259 is set with SPI interface block in FPGA. Note that there are no exist any requirements on relation between SPI clock and device main clock.  


## 2. Design microarchtecture.

Note: in this design The ADC sample clock comes from the FPGA (PLL → BUFG → ODDR). For a 14-bit ADC this is the biggest risk to performance. Jitter on the sample clock directly limits SNR, and that gets worse at higher analog input frequencies. A clock from an FPGA PLL typically has far more jitter than a dedicated low-jitter oscillator or clock chip. If the analog input is low-frequency, it may be acceptable. Otherwise, drive the ADC and FPGA from a clean clock source splitter. 

![alt text](image-2.png)

.
