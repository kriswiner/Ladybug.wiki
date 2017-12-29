The STM32L432KC MCU that is the heart of the Ladybug is specifically designed for low-power operation. Low-power operation can be achieved by making use of three basic ingredients: CPU clock speed, use of stop mode, and use of interrupts. Let's take a look at all three.

**Clock Speed**
The MCU includes the ability to run at various CPU speeds from 1 MHz to 80 MHz. The power expended will be roughly proportional to the CPU speed. So if it costs 5 mA to blink and led once a second at 80 Mhz, it will cost 500 uA to do the same task at 4 MHz. The clock speed is set in the Tools pull down menu of the Arduino IDE during sketch flashing and is fixed for that particular programming event. In the forthcoming Arduino core release, the CPU speed will be dynamically selectable in the Arduino program so this aspect of power management will become much more flexible. 

![clockspeed](https://user-images.githubusercontent.com/6698410/34447815-55d1db08-ec9c-11e7-9815-b299830e5bcd.jpg)

For lowest power, you could just set the CPU speed to 1 MHz and be done but there are tradeoffs to consider. First of all, the USB serial only works at 16 MHz clock speed and above. So for debugging, I usually use 80 MHz and then when I want to deploy a device that requires the lowest power consumption (because it is remotely located and/or battery powered) I reflash the "final" program at a 4 MHz clock speed. I choose 4 MHz because this is the lowest clock speed at which I2C will work reliably. The coming release of the revised Arduino core might change this, since I might then choose to run the clock at 1 MHz until I need to read an I2C sensor, etc, but it gives you an idea of the strategy here. 

You will have to test the minimum clock speed for your application since not everything works or works fast enough at 1 MHz or 4 MHz to accomplish your goals. For example, if you are doing calculation-intensive processing (like sensor fusion), you might need a higher clock speed to get it done in the time allotted between, say, between sensor data reads. Or if you are reading an I2S digital microphone at 48 kHz, you might need to generate a 3.072 MHz clock. Probably can't use a 1 MHz CPU clock speed in this case.

**Use of interrupts**
Generally it is good practice to make use of data ready interrupts in the management of sensors. The STM32L4 also has an RTC alarm that can be attached to an interrupt in case the devices managed by the STM32L4 (like the MS5637 pressure sensor) do not have an interrupt. The idea is to design the main loop such that if no device has issued an interrupt, the STM32L4 can remain in a low-power state (via STM32.stop();, next section). So something like:

     void loop()
     {
      if(sensor1_interrupt_flag)
        {read sensor1 and process data}
      if(sensor2_interrupt_flag)
        {read sensor2 and process data}
      ...
      if(RTC_alarm)
      {read sensor_x data and process data
       write data to SPI flash or SD card  
       send data via radio
      }

      STM32.stop();
     }

This ensures that unless the MCU has been notified that an interrupt has been recieved, the device will wait in its lowest power state. Of course, the sensors have to be managed appropriately either by making use of their low power capabilities or by using enable/disable of the sensors to get the appropriate sample rate or using the one-shot mode, etc. Similarly, peripherals like SPI flash and radios need to be properly managed as well to get the average system power down as low as it can be while still completing all of the tasks at the required frequency and accuracy.

**Stop mode**
The STM32.stop(); call at the end of the loop simply puts the STM32L4 into one of the low power states that maintains system RAM; i.e., preserves the state of the system. This means that when the STM32L4 is woken on the next interrupt, it can carry on as though it never went to "sleep". The power savings in this mode can be substantial if the sensors are managed properly. The MCU itself uses less than 2 uA in stop mode. So the longer the system can stay in this mode the lower will be the average power used.

This is just an outline of what can be done to achieve low average power usage and the details will depend on what mix of sensors and peripherals you choose in your application. [Here](https://github.com/kriswiner/Ladybug/tree/master/BME280_VEML6040) is a more or less complete example of one such device with some details of power savings achieved. You should be able to recognize the strategies mentioned above in the accompanying sketch.

As always, if you have questions about achieving low power using the STM32L4, ask at tleracorp@gmail.com.