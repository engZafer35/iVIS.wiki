
iVIS



Kaynak
Tarih
Versiyon
İşlem
Zafer SATILMIŞ
2021-10-27
0.1
Döküman oluşturuldu


























1. Purpose	2
2. Block Diagram	2


1. Purpose
Purpose of the iVIS project is to create an intercom system to be used in vehicles such as military vehicles. It is planned to have one master and N client devices. Master device manages all client devices. Ethernet will be the communication type. A switch device will be used to connect N client devices to the system. But the switch device will not be subject to this project.
Master device is used by the Commander in the vehicle. Commander can connect a headset to the master device to hear all voices. Also the commander can transmit her speech with a microphone on the master device.  
In addition to having a microphone and a headset, the master device has a touch screen for user inputs. User-the commander- can edit all settings, enable or disable a client, mute or unmute a client. 
Also besides the above information, the master device has a storage area as sd card to save all speech. Also all system logs will be saved in this sd card. Thus, when an error occurs, since the error is stored, administration will be able  to investigate it.
2. Block Diagram
System block diagram is illustrated below. 

As the above block diagram we will improve for two devices, Master Device and Client Device. Master device receives all client voice data and merges them and sends the merged voice to the clients. Thus all clients receive all speech in the system. If one client is blocked by the master, it can not receive the merged voice data as well as cannot send its voice.
STM32F4 discovery board will be used for hardware. But this board doesn’t have eth port, lcd/screen socket and sd card socket. For solving these problems, some hardware modules will be used. Enc28j60 is for ethernet module, SD Card-SPI module is for SD Card socket. But there is no chance to connect a touch screen. Thus, a pc will be used to solve the screen problem. The PC and STM32F board will communicate via UART.

2. Software Units
Many SW units are required to both manage the hardware and run the application. 

