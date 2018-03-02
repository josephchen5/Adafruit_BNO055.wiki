Welcome to the Adafruit_BNO055 wiki!

![BNO055](https://github.com/josephchen5/robot_sensors/blob/master/image/BNO055%20arduino接線.png)

## 使用arduino
* [參考官方網頁](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/arduino-code)

1. 下載 Arduino Driver https://github.com/adafruit/Adafruit_BNO055 放到 ~/Arduino/libraries
2. 下載 Adafruit_Sensor https://github.com/adafruit/Adafruit_Sensor 放到 ~/Arduino/libraries
3. 在Arduino IDE 執行  Adafruit_BNO055/examples/bunny/
## 使用processing
* [參考官方網頁](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/processing-test)
1. ~/Arduino/libraries/Adafruit_BNO055/OBJLoader 裡面的 OBJLoader.zip  解壓縮後放到 ~/sketchbook/libraries
2. 下載 G4P GUI library for Processing https://sourceforge.net/projects/g4p/files/?source=navbar  解壓縮後放到 ~/sketchbook/libraries
3. 執行 /home/joseph/Arduino/libraries/Adafruit_BNO055/examples/bunny/processing/cuberotate/cuberotate.pde