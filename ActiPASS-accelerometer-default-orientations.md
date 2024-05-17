## Placement
ActiPASS expects accelerometers to be worn on the **front of the mid-thigh** position vertically aligned as seen in the picture.

![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/cd1455b9-e92e-474f-9776-9f433c28975f)

### [Axivity AX3](https://axivity.com/product/ax3)

- Label side outwards and the arrow pointing downwards (towards feet). The USB port also points downward for AX3 devices. This means X-axis is pointing downward  towards the foot and the z-axis goes towards skin. Please note that this orientation is different from original Acti4 recommended orientation.

   ![axivity ax3](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/17ca28e5-ffb6-45c1-8e79-54ad2b0f1c32)

### [Axivity AX6](https://axivity.com/product/ax6)

- Label side outwards and the arrow pointing downwards (towards feet). The USB port points upwards for AX6 devices.

   ![axivity ax6](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/3ff245ee-19fc-4bff-9ec2-397c8b9a0c6c)

### [ActivPAL devices](https://www.palt.com/pals/)

- Follow the manufacturer recomended orientation (label side outwards with human figure upright see picture ([copyright](https://twitter.com/activpal/status/545539702414401536)) below).

   ![activpal](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/083eaaed-62a6-48d9-9ff0-628c13b9465f)

### [ActiGraph GT3X+ and wGT3X+](https://theactigraph.com/wearable-devices)

- See the picture ([copyright](https://actigraphcorp.my.site.com/support/s/article/GT3X-and-wGT3X-device-orientation-Serial-numbers-starting-with-NEO-CLE1-and-CLE2)) below.**

   ![ActiGraph_orientation](https://actigraphcorp.my.site.com/support/servlet/rtaImage?eid=ka03q000000fzM7&feoid=00N0Z00000HI4Jp&refid=0EM3q000000ljyo)

### [SENS Motion](https://www.sens.dk/en/) or [MOTUS system with SENS Motion sensor](https://nfa.dk/da/forskning/strategiske-forskningsomraader/om-msb/om_msb_researchers)
- For SENS Motion system: [Follow recommended sensor placement](https://support.sens.dk/hc/en-us/articles/6901207727773-Assembly-and-positioning-of-sensor-and-patch). In the SENS Motion system, sensors are placed at the side of the thigh. This means, ActiPASS, for each batch, will prompt the user which thigh (right or left) the sensor was placed and do an axes-transformation such that raw-data appears to come from a front-thigh-worn sensor.
   
   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/f8371834-ad34-42db-a872-271db1b15f27)

- For MOTUS (former SurPASS) system: Sensor should be worn on the front of the mid-thigh position. Follow the guideline of the MOTUS app. No further user input is needed. 
   
   ![image](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/f22373eb-b927-4d7d-a4ef-1a280469986d)


### [ActiGraph Generic CSV format](https://github.com/Ergo-Tools/ActiPASS/blob/main/utils/readGenericCSV.m)

- The orientations should be similar to Axivity devices. This means X-axis is pointing downward towards the foot and the z-axis goes towards skin.

![axes-generic-csv](https://github.com/Ergo-Tools/ActiPASS/assets/26480941/cf1a7a8c-a4e4-4f81-bb76-9b554e494c35)

