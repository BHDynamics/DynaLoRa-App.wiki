# User Guide

DynaLoRa-App is a cross platform desktop application, which means that it can be used in every OS that is built for. It will use native graphic interfaces and environments for saving data, connecting devices, etc. 
When you execute the application, the first thing you will see is this: 

* If no device is connected to the computer

[![Completo.png](https://i.postimg.cc/NMKcpKVx/Completo.png)](https://postimg.cc/ZBz2q5J9)

* If a device is connected to the computer

[![Inicio-Conectado.png](https://i.postimg.cc/yx9zCw7g/Inicio-Conectado.png)](https://postimg.cc/jns1z3wt)

The application is going to inform about everything related with the DynaLoRa-USB connected. If the device is disconnected from the computer, the app will show this message: 

[![Desconexi-n.png](https://i.postimg.cc/yYmzQ4f2/Desconexi-n.png)](https://postimg.cc/Mvp4H4JY)

Followed by this dialog: 

[![Something-went-wrong.png](https://i.postimg.cc/Zq7m88fR/Something-went-wrong.png)](https://postimg.cc/7C2jD2r8)

Now a tutorial of the UI's distribution and it’s functions.

[![Completo-conectado-daticos.png](https://i.postimg.cc/SKNqYTf3/Completo-conectado-daticos.png)](https://postimg.cc/nX5N615G)

In the application menu you will find different options: 

* **File**: This menu provides options related to the application’s functionality and log management. The options are: 

  * **Open Log**: Opens the selected text file and shows it’s content in the log text-box. The file format for the DynaLoRa-App has a “.log” extension.

  * **Save Log**: Saves the current log into a file located in the users home directory. Don’t worry about not finding this folder, the application will show the path in the information box situated in the bottom left corner of the window. 

  * **Save Log As**: Gives the user the option to save the current log in the folder or path they prefer, by selecting it in a dialog. 

  * **Clear Log**: Clears the current log and leaves the log text-box empty. 

  * **Exit**: This option is used to close the application. 

* **Device**: This menu provides options related to the DynaLoRa-USB device. Those options are: 

  * **Connect Device**: This option is to connect a device with the application. When a device is already connected, it will show a message informing about the state of the application.

  * **Disconnect Device**: This option gives the option of disconnecting the device that is currently connected. If no device is connected it will show an error message.  

  * **Info**: This option shows a message with technical information about the device that is connected to the application. If no device is connected, it will show an error message. 

* **Help**: This menu option is for getting access to the DynaLoRa-USB wiki, the application manual and reporting errors. The options are: 

  * **Report**: This option leads to the web of BHDynamics, where you can report any bug, fixes or additions that application needs. 

  * **Tutorials**: This options leads to the different tutorials and documentation of the different devices and also the application. 

  * **Info**: This option shows information about the application and it’s status. 

* _**View**: Currently under development._ 


## Sending Commands

When a DynaLoRa-USB device is connected with the app, it is possible to send commands to it. To do this follow this steps:

1. Choose between the different commands and click the button. This will display the command name in the box. 
2. Write the different parameters in the box provided for it.
3. Click **SEND** button or just press **ENTER** to send the command to the device. 
4. If the command is an auto-send type, the only thing to be done is to click the button of the command. 

After doing this, the command sent will be displayed in the Log text-box. Every response of the device will also be displayed. This text follows a specific format: **[Out]** Will appear before a line that represents the command sent; **[In]** Will be displayed before every message received from another device; and **[System]** will appear before every message sent by the device, telling it’s status, informing about an error, etc. 

## Commands

This section will aim to explain the different commands, the parameters they need and support and some special specifications. Some commands are auto-send. When the button of the command is pressed, the sending process will be made automatically. (Commands with this option will be marked with **(A)** near the name.)

    TX - Direct transmission 

This command transmits text. For using it, just write the text in the parameters field and click send button. 


    PLQ - Place in queue

This command places some message in the message queue. Just write the text to place in the queue and click the sending button. 

    
    TXQ - Send queue (A)

This command sends all messages placed in the queue, removing them from it at the same time. 

    
    FQ - Flush queue (A)

This command clears the queue. WARNING No text nor message will be sent with this command, this only clears the queue. 


    RX_ON - Listen for messages (A

This command sets the DynaLoRa-USB device to listen for new messages received from other devices. This option is not set to true by default. If a device is not receiving messages, please use this command to ensure that the device is set to receive messages. 

    RX_OFF - Listen for messages (A)

This command sets the DynaLoRa-USB device to stop listening for messages. If the device is not listening it won’t do anything. 
    
    RBT - REBOOT (A)

This command reboots the device. This will not erase the code from the device. If the RGB led is not green, use this command to reboot it. This can happen for many reasons, but using the command will reset everything and make the device work correctly again. For this command is important to uncheck the String-type 

