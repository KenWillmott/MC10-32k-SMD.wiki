Welcome to the MC10-32k-SMD wiki!
# Installation
## Overview
Details of the operation and installation of the memory upgrade are here. The project is very new, so mainly the installation details will be here for now.

The PCB design files are in the repository, so it's assumed that you have already used them to build a complete PCB, or else obtained one fully built from somewhere. So the following steps are for installing the board in the MC-10. Some steps, like removing the shields are not covered, but are described with other memory expansion devices documentation.

Also, only the minimal installation will be described first, with no VDG page selection and no battery backup.
## Steps
### Preparation
First, disassemble the case and save the screws. Disconnect the keyboard cables and remove the top, then remove the main PCB from the bottom case by removing the retaining screws. Using a hobby knife or fine screwdriver blade, carefully remove the small clips that hold the bottom shield to the PCB. Remove the shield. Now, using solder removal tools, disengage and remove the top shield.

You will see a piggyback IC U20 and some wires. Remove this IC and all the wires. Be careful not to damage the IC that it is mounted on.

With a heat gun and/or desoldering tools, remove RAM IC's U9 and U10, also nearby capacitors C24 and C25. Clean out the two outer rows of RAM mounting holes and place the expansion PCB on headers that connect both rows to the main board. It will look like this:
![IMG_20250707_163815706](https://github.com/user-attachments/assets/56464969-6741-45d9-ba6b-0743d32083fc)

### U4 Modifications
* Cut the trace that carries A14 from U1p23 to U4p13
* Jumper U4p2 to U4p14
<img width="1113" height="700" alt="image" src="https://github.com/user-attachments/assets/0239c546-bcd9-4025-b3a4-779d3ce49f5b" />
<img width="732" height="727" alt="image" src="https://github.com/user-attachments/assets/9440bea9-3108-4c04-b728-c693a95c98aa" />

### Jumpers
Install the seven wire jumpers that connect to vias or IC pins in various places on the board:

* Jump J1-U4 to U4 pin 13 ; 160mm
* Jump J1-A15 to U2 pin 22 ; 110mm
* Jump J1-A14 to via adjacent U1 pin 23 ; 110mm
* Jump J1-A13 to via adjacent U11 pin 10 ; 60mm
* Jump J1-A12 to via adjacent U12 pin 14 ; 45mm
* Jump J1-MS to U11 pin 12 ; 50mm
* Jump J1-MS to U11 pin 21 ; 50mm
<img width="950" height="652" alt="image" src="https://github.com/user-attachments/assets/b879b363-de4e-450d-97bd-3fae9a8f7eef" />

Your board may look somewhat like this:
<img width="1766" height="722" alt="image" src="https://github.com/user-attachments/assets/b29a43d8-146e-48ab-8312-34d0053a3c11" />

After completing these steps, the unit should work normally and report almost 16k of available memory in BASIC. Replace the bottom shield and re-insert the retainer clips that you removed. Do not replace the top shield unless you have taken special measures to reduce the PCB mounting height. You may want to replace it for the extra support that it gives the keyboard assembly. In that case, save yourself a lot of trouble and use only a minimum of solder on the tabs and do not twist them. Then you can remove it easily if necessary at a future date.
