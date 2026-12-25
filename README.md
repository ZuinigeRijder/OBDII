# OBDII
Torque Pro PIDs for Hyundai IONIQ 5 and Kia EV2

[Torque Pro](https://play.google.com/store/apps/details?id=org.prowl.torque&hl=en&gl=Us) is an application for Android tablets and smartphones that interfaces with OBD2 enabled devices (via bluetooth or USB) and provides visual feedback in the form of gauges and digital readouts of the various parameters and values provided. Torque Pro is normally used with ICE cars, but by adding new parameters it can also be used by the IONIQ 5 and Kia EV2. The advantage of Torque Pro is that it is really flexible in graphing and displaying data.

# Example screenshots Kia EV2

![alt text](https://raw.githubusercontent.com/ZuinigeRijder/OBDII/main/ScreenshotsKiaEV2/TorquePro/Middle.png)

![alt text](https://raw.githubusercontent.com/ZuinigeRijder/OBDII/main/ScreenshotsKiaEV2/TorquePro/Right.png)

![alt text](https://raw.githubusercontent.com/ZuinigeRijder/OBDII/main/ScreenshotsKiaEV2/TorquePro/Left.png)


# How to install
The [background](https://github.com/ZuinigeRijder/OBDII/blob/main/background.jpg) and dashboard [2300x1080.dash](https://github.com/ZuinigeRijder/OBDII/blob/main/2300x1080.dash) or dashboard [3200x1440.dash](https://github.com/ZuinigeRijder/OBDII/blob/main/3200x1440.dash) (choose the best screensize) can be imported into Torque Pro.
Save the background and dashboard in the internal storage of your phone (before importing):
```
Android/data/org.prowl.torque/files/dashboards
```

Copy appropriate .csv [TorqueKiaEV2_42kWh.csv](https://github.com/ZuinigeRijder/OBDII/blob/main/TorqueKiaEV2_42kWh.csv), [TorqueKiaEV2_61kWh.csv](https://github.com/ZuinigeRijder/OBDII/blob/main/TorqueKiaEV2_61kWh.csv) or [TorqueIONIQ5AWD74kWh.csv](https://github.com/ZuinigeRijder/OBDII/blob/main/TorqueIONIQ5AWD74kWh.csv) to smartphone and then import it in Torque Pro:
- TorquePro, gear icon, "Settings", "Additional PIDs/Sensors", top right hamburger menu, "Import CSV", open the *.csv file

# car scanner
According to car scanner the following Battery temperatures have the following meaning for the Kia EV2:
![alt text](https://raw.githubusercontent.com/ZuinigeRijder/OBDII/main/ScreenshotsKiaEV2/CarScanner/TemperaturesMore.png)
- B02 = rear>>
- B07 = Battery module
- B08 = Coolant in module
- B10 = Coolant out module
- B16 = rear>>
- B17 = battery bottom (not added as PID yet to .csv files)
- B18 = battery bottom (not added as PID yet to .csv files)

# Topics related to Torque Pro and OBDII:
- [Torque Pro PIDs for IONIQ 5 (English)](https://www.ioniqforum.com/threads/torque-pro-pids-for-ioniq-5.37793/)
- [Torque Pro PIDs for IONIQ 5 (German)](https://www.goingelectric.de/forum/viewtopic.php?p=1675932#p1675932)
- [Torque Pro PIDs for Kia Soul EV, Kona Electric and E-Niro EV (github)](https://github.com/JejuSoul/OBD-PIDs-for-HKMC-EVs/)
- [TorquePro PIDs for the IONIQ 5 with 74 kWh and 77 kWh battery (github)](https://github.com/Esprit1st/Hyundai-Ioniq-5-Torque-Pro-PIDs)
- [OBD database (github)](https://github.com/OBDb)

# Apps for reading OBDII:
- [Torque Pro](https://play.google.com/store/apps/details?id=org.prowl.torque&hl=en&gl=Us) (Android)​
- [Car Scanner ELM OBD2](https://play.google.com/store/apps/details?id=com.ovz.carscanner&hl=en&gl=Us) (Android and Apple)​
- [Soul EV Spy](https://play.google.com/store/apps/details?id=com.evranger.soulspy&hl=en&gl=Us) (Android)​
- [EVNotify](https://play.google.com/store/apps/details?id=com.evnotify.v3&hl=en&gl=Us) (Android and Apple)​
- [A Better Routeplanner ABRP](https://play.google.com/store/apps/details?id=com.iternio.abrpapp&hl=en&gl=Us) (Android and Apple)​
