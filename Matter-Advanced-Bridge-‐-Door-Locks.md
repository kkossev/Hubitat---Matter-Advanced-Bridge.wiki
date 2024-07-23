
Implementing a second workaround (a virtual switch exposed via HE inbuilt HomeKit integration) now allows fully local lock/unlock control from Hubitat via Apple Home . The trick is to expose the lock device to Apple Home as a switch (not as a lock!) : 

![image](https://github.com/user-attachments/assets/76bfa565-0a38-4ef2-bb0a-5ea6ee99300c)

![image](https://github.com/user-attachments/assets/ca87c6d1-d6ac-45ec-a8f7-27a5b2ad0e84)

------------


Two simple Automations must be added in Apple Home : 

![image](https://github.com/user-attachments/assets/dec0b1c8-b05d-41a4-8e88-ae0dba46cd57)


Summary: 
* Locking and unlocking is performed using HE switch capability, exposed via HE inbuilt HomeKit integration. Hubitat 'lock' command turns the switch attribute on, 'unlock command' turns the switch off. Then the Home Kit automation controls the lock.
* Updating the lock status and the battery percentage is performed instantly, via the Matter interface.

The lock can be controlled from the EZ dashboard as well : 
![image|314x223](upload://5KiYpp7xMtA6WeNUZyPN06CUevh.png)



-----------

([back to Matter Advanced Bridge main page](https://github.com/kkossev/Hubitat---Matter-Advanced-Bridge/wiki/Matter-Advanced-Bridge-%E2%80%90-Home)
