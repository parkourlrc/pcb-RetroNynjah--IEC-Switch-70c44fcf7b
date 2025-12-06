# IEC Switch	
A switch for Commodore 8-bit computers that allows connection of six IEC disk devices (six cables) to two computers.
The chains can be switched on an off individually.
It doesn't allow more devices to be active at the same time but it allows devices to be connected and disconnected without touching any cables.
I.e. if you have three devices that are all using device number 8 you can activate one at a time using switches without disconnecting the other two.  
The switch by the front input toggles connection between ccomputer on the rear input and a computer on the front input.

<img src="enclosure/rev1/images/iec-switch.jpg" alt="Photo" width="600"/><br/>

## Components
The only components on the PCB are eight female 6-pin DIN connectors and seven latching switches (E-Switch PBH6U). A suitable part is PBH6UEENAG1DBLK.  
<img src="pcb/rev1/images/pcb_rev1.png" alt="PCB render" width="600"/><br/>

## Enclosure
A suitable enclosure can be built using PCBs. All gerbers are included in this repository.

<img src="enclosure/rev1/images/enclosure_rev1_front.png" alt="Enclosure front" width="600"/><br/>
<img src="enclosure/rev1/images/enclosure_rev1_sides.png" alt="Enclosure side" width="300"/><img src="enclosure/rev1/images/enclosure_rev1_sides.png" alt="Enclosure side" width="300"/><br/>
<img src="enclosure/rev1/images/enclosure_rev1_top_bottom.png" alt="Enclosure top" width="600"/><br/>
<img src="enclosure/rev1/images/enclosure_rev1_top_bottom.png" alt="Enclosure bottom" width="600"/><br/>
<img src="enclosure/rev1/images/enclosure_rev1_back.png" alt="Enclosure back" width="600"/><br/>

### Parts list
|Part            |Qty        |Comments                                 |
|--------------- |---------- |--------                                 |
|Top/Bottom PCB  |2          |                                         |
|Side PCB        |2          |                                         |
|Front PCB       |1          |                                         |
|Back PCB        |1          |                                         |
|Stand-off       |4          |M3 40 mm female-female, brass or plastic |
|Stand-off       |4          |M3 5 mm male-female, brass or plastic    |
|Rubber feet     |4          |With screw mounts suitable for M3 screws |
|Screw           |8          |M3 7 mm. For bottom feet and top         |

<img src="enclosure/rev1/images/enclosure-parts.jpg" alt="Enclosure parts" width="600"/><br/>

### Assembly 
1. Mount four rubber feet on bottom PCB and secure with screws and 5mm stand-offs.  
2. Install PCB over stand-offs and secure with 40 mm stand-offs from top
3. Add front, back and sides and lock with top PCB
4. Secure top PCB using four screws

All solder pads should be facing inward and can be used to secure enclosure pad using solder. This shouldn't be necessary and complicates disassembly.
