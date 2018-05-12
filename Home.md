# Welcome to the Auto-watering-system wiki!

## About this project
This is a system that detecting soil environment and the atmosphere. There are tow parts. First one is for plants. Another part is showing the current atmosphere information for people. The first part is the auto watering system. There is a humidity sensor testing plants' soil humidity. If the soil is too dry, then the watering system will open the water gate to watering the plants. The second part is the atmosphere testing system. This system will show 3 information on the LCD board, they are temperature, atmosphere temperature and the time. 

## How does this project work?
* For first part, I'm using Soil humidity sensor with two servos. 
![Soil humidity sensor](https://github.com/Junqian1996/Images/blob/master/1-750x750.jpg)

For the first part, it including a soil humidity sensor to detect the humidity percentage of the soil, the humidity sensor will generate a value between 0 to 700. Then divides the value with 700 get a number between 0 to 100 as the humidity percentage, 0 means the soil is completely dry, and 100 means the humidity sensor is in the water. For auto watering, it needs a critical value for open the gate and close the gate. The critical point here is 31 percent. The gate here is two servo, they are like a electronic clamp. If the soil humidity sensor detects a value higher then 31 percent, then they will keep the gate closed, other wise, they will open until the humidity sensor get a value higher the 31 percent. 

![DHT11 ](https://github.com/Junqian1996/Images/blob/master/DHT11-Pinout-for-three-pin-and-four-pin-types-2.jpg)
Second part is the atmosphere detecting. Three parts. First one is DS3231 Clock Module. With the DS3231 library, it can simply read out the current time information. On the clock Module, there is a battery, what does this battery do is keep running time in the chip, so although the chip disconnect with the power, the time will keep running, so it doesn't have to calibrate the time every time. One thing need to me mention is battery on the clock module might run out of the power if it does not connect to the power for a long time, but the battery is rechargeable. 
The second chip for this part is DHT11 temperature and humidity sensor. For this chip, I can easily read the atmosphere temperature and humidity information based on DHT11 library. 
Last part is a LCD display, to show all the information by left scroll display.  
*The DS3231 Clock module. 
![DS3231](https://github.com/Junqian1996/Images/blob/master/abuiabacgaagqozisauohue0-auw6ac46ac.jpg)

##Some issues
Overall, this project works pretty well, one problems is the gate of the watering system. The gate I built is using two servos. I originally using one servo, but the problem comes out immediately, one servo is it is not tight enough. So I used two servos rotating at opposite direction, let them against with each other, make sure the tube, which is the watering gate does not leak.  

## Reference code:

rtc.begin();
rtc.setDOW(THURSDAY);     Set Day-of-Week to SUNDAY
rtc.setTime(0, 51, 00);   Set the time to 12:00:00 (24hr format)
rtc.setDate(10, 5, 2018); Set the date , month, 

This is the code for DS3231 clock module, rtc.begin is the code for call the clock module on, the three line code under there is the code for calibrating the time. 

 