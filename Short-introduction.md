![Screenshot](https://github.com/DM5EA/hamlib2KPA500/blob/main/kpa500_remote.0.2.0.jpeg)

Explanation of the two application windows below.

### Main Window
This window mainly shows current information about the status of the KPA500. Some important data concerning the connected TRX are shown as well.

##### Band (TRX) and BAND (KPA500)
This line shows which band is active on the TRX as well as on the KPA500. They need to be the same. If for some reason that is not the case the displayed values turn red. If the KPA500 is switched off, the band shown is "-".

##### PWR 
This is the bar graph showing the output power towards the antenna. Once the KPA500 is switched on it starts to work. It even will show the pure output power of the TRX while the KPA500 is in STBY mode. Pay attention to the right part of the bar (yellow and red). This shows that to much output power is produced and may result in emergency switch to STBY. The bar graph reflects the PWR LED strip on the device itself.

##### SWR
This is the bar graph showing the SWR of the antenna. Once the KPA500 is switched on it starts to work. It even will show the SWR while the KPA500 is in STBY mode. Pay attention to the right part of the bar (yellow and red). This shows that the SWR is to bad and may result in emergency switch to STBY. The bar graph reflects the SWR LED strip on the device itself.

##### Temp, HV and Cur
These are status values of the temperature of the finals, the value of the high voltage and the current drawn by the PA.

##### Fault
This part shows any fault signaled by the PA. In case of an hard fault the button "Reset" clears the fault. Make sure to eliminate the reason of the fault before trying to reset. The values and texts shown are as per Elecrafts manual.



