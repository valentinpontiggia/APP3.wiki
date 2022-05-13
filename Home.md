Welcome to the APP3 wiki!

## 11/03

* We started to work with the electronic stuff : the thermistance, the resistance, cables, and Arduino Yun card.
* Founding the datasheet of the thermistance, we gathered a lot of useful informations about it in order to do the temperature calculations.
* We worked on the connections with the Arduino card, and experimented our first tries to connect Arduino with wiFi.

## 25/03

* We worked on the arduino code : the temperature we can read on the terminal isn't relevant and vary really fast.
* We have after some modifications a temperature more or less acceptable but we have like 3 degrees of difference with the real temperature. Quentin is now working on the equation of the temperature trying to fix this problem.
* Valentin started to code the web page on HTML/CSS. We will have to understand how to collect our temperature data from arduino to put it on the website.

## 01/04

* We successed to fix the temperature problem on the arduino code and this is now very accurate
* We met some problems : the arduino password to configure it had been changed and we didn't arrive to access into arduino configuration
* Valentin's computer took some water and got down. This has slowed us down for the continuation of the project.

## 15/04

* After some problems for Valentin to log in into school's computer (no network connection) we stayed blocked facing a new issue : the port of the arduino wasn't recognized by the computer.
* This problem lasted all the session whereas it didn't occur the last times and we hope it won't block us the next session.
* We read the documentation to create the bridge and started thinking how to implement it but we couldn't do it efficiently because of the equipment issue.
* To conclude this session, we weren't very efficient and unfortunately without the electronical equipment we can't really progress at home.
This session made us more motivated to go further for the following sessions.

## 06/05

* This session was more efficient because we understood all the steps we needed to do to go further in our project.
* We also fix the problems with the port of the arduino which wasn't recognized.
* We started to implement the bridge and to try it with the arduino Yun wifi.
* Now if we success to do all the steps written in the "Notice_arduino_yun" doc the only thing left to do will be to get our data from the thermistance and see it on the computer.

## 07/05

* Analog input  
http://myArduinoYun.local/arduino/analog/2 : analogRead(2);

* We succeed to implement the Bridge and we wrote the Arduino code to manage to get our Temperature printed on a Internet webpage.

Trouver la température : http://arduino.local/arduino/analog/0

* Our only issue is that the code doesn't success to upload and then the temperature can't be updated in real time.

* Reprendre le code de analogCommand avec "if command == "analog" lancer boucle pour afficher la température.