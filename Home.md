Welcome to the MC10-32k-SMD wiki!
# Installation
## Overview
Details of the operation and installation of the memory upgrade are here. The project is very new, so mainly the installation details will be here for now.

The PCB design files are in the repository, so it's assumed that you have already used them to build a complete PCB, or else obtained one fully built from somewhere. So the following steps are for installing the board in the MC-10. Some steps, like removing the shields are not covered, but are described with other memory expansion devices documentation.

Also, only the minimal installation will be described first, with no VDG page selection and no battery backup.
## Steps
### Preparation
First, disassemble the case and save the screws. Disconnect the keyboard cables and remove the top, then remove the main PCB from the bottom case by removing the retaining screws. Using a hobby knife or fine screwdriver blade, carefully remove the small clips that hold the bottom shield to the PCB. Remove the shield. Now, using solder removal tools, disengage and remove the top shield.

You will see a piggyback IC and some wires. Remove this IC and all the wires. Be careful not to damage the IC that it is mounted on.

With a heat gun and/or desoldering tools, remove RAM IC's U9 and U10, also nearby capacitors C4 and C5. Clean out the two outer rows of RAM mounting holes and place the expansion PCB on headers that connect both rows to the main board.

