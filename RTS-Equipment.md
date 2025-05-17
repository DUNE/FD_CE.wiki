# Overview

The RTS uses a 4-axis commercial robotic arm commonly used for automation in industry supported by a custom-built aluminum frame. This is programmed using the SPEL+ language which includes the basic instruction set for the robot. Computer vision tools are provided by EPSON and are integrated with the robot controller to allow the robot to inspect its environment and find objects. The robot is equipped with custom end-of-arm tooling (EOAT) to pick and place chips, as well as manipulate sockets. Services for the EOAT and part of the vision system are coiled around the

The RTS equipment includes:
* **Robot system**
    * Manipulator: Epson table-top straight-arm 4-axis SCARA (Selective Compliance Articulated Robot Arm) manipulator, GX8-A652SSTD
    * Robot Control Unit (RCU): RC700D, controls the robot and interfaces with the PC and vision system.
    * Vision system: CV2 controls the two cameras, an up-facing camera mounted to the frame, and a down-facing camera mounted to the robot end-of-arm tooling
    * End-of-Arm Tooling (EOAT): Custom tooling is used to pick and place chips using a vacuum-powered straw, and two pneumatic prongs can actuate the clamping mechanism on each of the sockets the chips are loaded into. A down-facing camera is mounted to this tooling. Also known as the hand of the robot.
* **Electrical box:** contains electrical equipment for the vacuum system, powered by 110 VAC, and (if used) the light curtain system
* **Sinks:** The DAT boards are mounted in each sink, for sites to do future cold testing of electronics.
* **Cryogenics:** For cold testing, sites will have a dewar below the RTS, and covers for the sinks. _Not needed for warm testing._ 
* **Light curtain:** Currently only used at Fermilab, the light curtain is mounted onto the frame, and allows for an extra safety feature. 
* **Wam Interface Board (WIB):** The WIB will eventually be mounted on the RTS, Fermilab temporarily has it sitting on a table near the RTS. 

![RTS_equipment](https://github.com/user-attachments/assets/38dc2ca1-1c98-4b98-9c6f-2affca5773d3)

An overview of the RTS at Fermilab. The PC and E-STOP are connected to the RCU for manipulating the robot. 

![RCU_CV2](https://github.com/user-attachments/assets/0753c2cb-f9de-4ed0-9265-93ad8c1059d6)

A close up of the RCU (robot contrul unit) and CV2 (vision system) of the RTS.

![electricalbox_closed](https://github.com/user-attachments/assets/5ec290eb-f243-4889-b420-2eaea2d45d21)

The electrical box installed at Fermilab on the RTS frame and powered by 110 VAC. The power switch is located on the top side of the box. The low-voltage control cables are connected to the RCU and robot arm. The safety input cables are from the light curtain emitter/receiver, the E-STOP, and the safety latch release button. The safety output goes to the RCU. Note: for sites not using the light curtain, the E-STOP can connect direclty to the RCU. 

![electricalbox_open](https://github.com/user-attachments/assets/44dff0fb-f37e-4d45-a304-012638c6b347)

 Inside the electrical box installed at Fermilab, with key pieces of equipment highlighted.

<img width="506" alt="EOAT" src="https://github.com/user-attachments/assets/7553351a-e4d8-4319-bf17-ae38a37e7a68" />

A closeup view of the hand with tooling at BNL. The suction tube is used to pick up chips. The suction vacuum is created by a small vacuum pump located in the electrical box on the frame (see Fig. 7). The compressed air operated actuator is used to push open the chip sockets mounted on the DAT board. The down-facing camera is used to take pictures of serial numbers engraved on the chips.

For details of installation of equipment, please email Dean. 

# Socket layout and point-point definitions
Software defines position of DAT board sockets for chip testing.
Each board has 18 positions for chips
* 8 LArASIC
* 8 ColdADC
* 2 ColDATA

The numbering of the sockets in the robot software is consistent with the electronics testing software. Looking at a board with the two larger ColDATA boards at the top, the LArASICs and ColdADC are numbered 1-8 from left to right and the ColDATA 1-2 in the same direction.
In the robot software, the socket positions are defined uniquely on each board, such that the LArASICs occupy sockets 01-08; the ColdADCs occupy sockets 11-18; and the ColDATAs occupy sockets 21 and 22.
Some other global points are also defined, such as the "parked" position, the camera focal point, and the four corners of the two chip tray positions used to define pallets of 90 (15x6) chips each.

<img width="766" alt="DAT_Point_Layout_20250123" src="https://github.com/user-attachments/assets/f8da9384-d2bb-4ef4-bae3-f7edbae8abf7" />


The global point positions are as followed
0 - Camera
1 - Home
2-5 - Left tray corners
6-9 - Right tray corners
10 Is currently left empty (may be used for a recovery position TBD)


101-200 are reserved for the Left DAT board sockets
201-300 are reserved for the right DAT board sockets

Global point positions for the sockets can be calculated by adding 100 (200) for the Left (Right) DAT board, then 0, 10 or 20 for LArASIC, ColdADC and ColDATA chips respectively.

### Handedness
To reach different points on each DAT board, the handedness must be set correctly. The DAT boards are defined relative to the robot (Left is the left side of the robot from the robot's perspective) and so are reversed from the direction as viewed from the chip tray side. To place chips in the left board the robot should make Right Handed movements, to place chips in the right board it should make Left Handed movements.