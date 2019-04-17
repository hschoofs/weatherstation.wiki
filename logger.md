#How it works
The weather station used was build by Theodor Friedrichs. It consists of eleven sensors and a datalogger.
Since the existing datalogger is not connected to the internet, a raspberry pi is used to transmit the data to a database.
The raspberry is connected to the datalogger via usb. In order to get the data from the datalogger, the raspberry has to send 
an ascii telegram including the channel number of the required sensor. The combilog datalogger will response with a similar 
telgram, which has to be formatted in order to send it to the database. After collecting all the sensor values and the time, 
the script is going to send the data to the database through an sql command. The raspberry is set to read and send a 
new set of data every ten seconds. Since the clock on the pi is synchronized via NTP, it will set the RTC-clock of the datalogger 
every 8640 iterations. This is just to make sure that the time values are always accurate.

##how to set it up
-install raspian on your raspberry pi
-make sure you have at least python 3.5 installed
-install psycopg2 (http://initd.org/psycopg/download/)
-make sure that the access informations for your postgresql database are correct
-check the documentation of your weatherstation to find out what has to be in your ascii request telegrams
-save the datalog.py script on your raspberry
-for exectuing after startup navigate to /etc and insert "sudo python3 {{path_to_your_file}}/datalog.py" into rc.local file
-after connecting the raspberry pi to the datalogger via usb, you might have to change the serial port in the serial configuration
-start script and check log file (combi.log) if any errors occur

