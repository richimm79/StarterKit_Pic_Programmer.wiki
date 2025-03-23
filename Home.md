Welcome to the StarterKit_Pic_Programmer wiki!

Please refer to the PIC In-Circuit programming document to understand the meaning of the following content.

This project is not intended to be a professional tool.
There are many programmers on the market and is senseless to create another one.
Use this as a didactic project to understand how the In-Circuit programming works.

This project is a full In-Circuit PIC10 programmer using the StartKit as cpu for logic signal generation.
You need the Adapter circuit to connect the StarteKit to the PIC10 cpu (see the KiCad project for schema and PCB).
This adapter will work in two different ways.
- the socket can be use to insert the PIC device that needs programming. This is clearly a "non In-Circuit" option.
- in the socket can be inserted a plug that connect to the target board. This is the In-Circuit option.
I'm planning to create a 3D printer plug for rapid attach on the target board.
This plug will get the signals from the socket.

The application to install on the PIC10 is stored in main.c the static variable HEX_file as a string.
To update the app:
- open your hex file
- add the " on every start and end of line
- copy the and replace the content in the HEX_file variable.
- compile and upload to the StartKit

Switch SW1 will execute the programming function.
Switch SW3 will execute the verify function.

NOTE: in the future the hex file will be read from a flash USB key as a file stored on it.
other methods may be implemented like bluetooth or wifi.

You may create your own branch.
Up to now there is no restriction in wath can be changed.
I just ask to not introduce modern programming paradigms.
Keep code simple so that anyone can read and understand.

This programmer can be expanded to other PIC microcontroller and also to none Microchip products.

Create a pull-request if you wish to merge it into main.
