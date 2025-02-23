**RS485 TO ETH (B)**\
(There are more options how to make integration work, this is only one of them)

1. Buy Bridge\
[RS485 TO ETH (B)](https://www.waveshare.com/wiki/RS485_TO_ETH_(B))
(both w/wo POE versions should work)

2. Connect Bridge to Unit\
You can use twisted pair cable.
[Wiring](https://github.com/veista/nilan/wiki/Wiring-for-CTS602)

    ![Bridge end](https://github.com/user-attachments/assets/310c7570-635b-43d4-9e9d-3ea7c022cfc1)
![Unit end](https://github.com/user-attachments/assets/51148dd7-0c4c-4695-8c7d-90f6ef50f832)\
Power light should shine red and Link light should shine green at this stage.

3. Configure Bridge\
Default IP address of the bridge is [http://192.168.1.200](http://192.168.1.200). If you are able to reach it, modify it according to the image below:\
![Web configuration](https://github.com/user-attachments/assets/82511342-266b-410d-bb5c-f0999eb9823b)

    If you are not able to reach it, one of possible causes is that your local network is on different subnet. Download [software provided by Waveshare](https://www.waveshare.com/wiki/RS485_TO_ETH_(B)#Software_Preparation) and try to set it up there.\
    ![For example VirCom configuration](https://github.com/user-attachments/assets/82dca7c5-188f-47ad-b76a-3722210d7514)

    Serial settings can be found in [Nilan Protocol description](https://www.en.nilan.dk/Files/Files/Engelsk/Downloads/7.%20Modbus%20-%20BACnet/CTS602_w_HMI350T_Modbus.pdf) [among Nilan documents](https://www.en.nilan.dk/downloads?pagesize=20&Folder=%5B7.%20Modbus%20-%20BACnet%5D).

4. Install Integration\
Copy the [nilan folder](https://github.com/veista/nilan/tree/master/custom_components/nilan) into "custom_components" folder in your HA ("File editor" add-on may help. "custom_components" folder should exists, where the configuration.yaml file is placed (usually homeassistant/configuration.yaml). If it does not exist, create the folder.).\
Restart HA.\
Add Nilan from Integrations.

    If you do not want to install it manually, you can install it from HACS.

5. Add Unit to HA\
Add device in Nilan Integration. In TCP Configuration, fill in IP Address and Port like in Bridge configuration. If default Unit ID does not work, turning on logging may help.\
Link indicator light on bridge should shine blue now.




