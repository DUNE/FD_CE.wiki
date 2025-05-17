Here is documentation for the code used to pilot the robot, this includes the manipulator, the end-of-arm-tooling, and the vision system. 

# Robot Manager
The robot manager is a useful tool to get started working with the robot. You can find the robot manager in the top bar of the RC+ 7.0 software. Within the robot manager, you can turn the motors on and off, make manual movements to the robots positions, and teach robot points. Points are saved in the robot, such that it can return to the exact position from anywhere else. To use the RTS robot program, you will need to teach the robot a number of points. First, make a new points file in RC+ for your site called `points_{SITENAME}.pts`.
![RobotManager](https://github.com/user-attachments/assets/bde26530-5c4b-4f4b-bdfd-c89db68b9ea6)

You can start by making a 'Park' or `P_Home` position to test the robots movement. You can open the robot manager by clicking the first small robot arm icon in the tool bar at the top of the screen, it should be next to the grayed out stop button. In the first tab for `Control Panel`, turn the motors on and make sure the robot is in low power mode. Then, go to the second tab named `Jog & Teach`. In the Jog & Teach panel there are buttons to drive the robot around either through world coordinates (X, Y, Z, U) or joint coordinates (J1, J2, J3, J4), or other user defined coordinates. The current position is also indicated in the top right in world, local or pulse coordinates, where the pulses are the pulses sent to the motors to move the different joints. Also note the arm handedness is displayed. The `Jog Distance` gives you control over whether the robot will move continuously or in small increments which is useful for precisely steering the arm around.

Set the robot speed to `Low` and move the arm to some point clear of any collisions, like above the camera or trays but where you can easily access the camera. At the bottom of the page use the Teach section to teach `P1` in `points_{SITENAME}.pts` and name it `P_Home`. Now move the robot elsewhere. Open the command window (The `>` in a box next to the robot manager on the tool bar), type `LoadPoints points_{SITENAME}.pts` and then type 'Jump P_Home'. The robot will lift the end of arm tooling up and then move to the park position. You can also use 'Move P_Home' which will not lift up the end of arm tooling, but Jump is safer so that it is away from any equipment while moving. The Z height of the jump can also be defined or limited.

The different motion commands are
* Jump - First ascends in Z before moving in (X, Y, U) and descending in Z to the defined point.
* Go - Move each of the joints simultaneously till to the defined points coordinates. Path is generally unpredictable.
* Move - Move in a straight line to the defined point with a constant tool velocity. More predictable than Go and so preferred, though cannot perform some motions.
* Arc/Arc3 - Moves in a circular motion to the defined point, interpolating with some midpoint.

For now we will be moving the robot at low speeds and accelerations, these can be set in the command window with
```
Accel 1, 1
Speed 1
```



# I/0 Pins
![IOmonitor](https://github.com/user-attachments/assets/e6c8eef5-aa31-4f51-9b6a-80f1badd78b6)

There are many input and output pins used for the RTS. You can view their status by clicking on the I/0 tab of the RC+ software. Below is a list of the pins and their definitions.\
Outputs:
```
9 - Vacuum pump relay
10 - Vacuum solenoid valve
11 - Socket actuator solenoid valve
12 - Backlight for up-facing camera
13 - Down-facing illuminator (not currently used)
```
Inputs:
```
8 & 9 - Complimentary outputs of the contact sensor
10 - Vacuum switch: 0 = Vacuum is OK, 1 = Vacuum is weak
11 - Pressure switch: 0 = Pressure is not OK, 1 = Pressure is OK
I/O are accessed in the code as follows
```
These pins can be accessed as in the following examples
```
' Turn on and off the backlight
On 12
Off 12

' Check a vacuum has been made after contact and a chip can be picked up and set a boolean
If Sw(10) = 0 Then 
    isVacuumOk = True

' Alternatively robot motions can be controlled until a switch is turned on/off
Go Here -Z(23) Till Sw(8) = On Or Sw(9) = Off 'Move the hand down 23 mm until contact sensor is triggered (with redundancy)
```
 

# Helpful functions to get started
You may need to test certain functions to ensure the points are defined correctly before running a full test of the software. Here are a few key functions that you can use to test the functions of the RTS software.
* Jump/Move: Jump moves the robot safely by first pulling up the end of arm tooling. Move will not move the end of arm tooling up before moving.
* JumpToTray: after defining a tray, you can use JumpToTray to jump to a specific chip position
* PumpOn/Off: To start working with the endo-of-arm tooling, you need to do PumpOn first to get the pressure right, before using the vacuum or compressed air. you can use 
* VacuumValveOn/Off: Will turn the vacuum on/off to pickup/drop chips
* PlungerOn/Off: Will turn on/off the plunger that opens the sockets in order to pickup/place chips. Two rods will come out that can open/close the socket. 
* PlaceChipInSocket/PickupChipFromSocket: Start with chip in tray and pickup from socket. This requires the camera calibration to be working properly before you can place chips using this function. 
* Pickup: Moves down until there is contact, turns plunger on, turns vacuum on, moves up to take out chip, turns plunger off
* PickupFrom Tray/PlaceinTray

# Vision sequences and calibration
The RTS includes two cameras, the upward-facing camera located between the robot arm base and the chip trays, and the downward-facing camera connected to the EOAT. The upward-facing camera is used to adjust the position of chips for smooth placement in the trays and sockets, and to check the pins on the chips. The downward-facing camera is used to take pictures of chips which are then used to analyze the chip serial number. Vision sequences are defined for certain tasks for each robot, and identify different shapes and objects in the camera's field of view. For example, `Stinger_Find` is used with the upward-facing camera to find the position of the stinger on the EOAT. Calibrations are used to convert the camera pixels to millimeters in the robot units. 

In order to use the cameras, you will first need to calibrate each camera.
* Find the focal point of the camera: Move a chip with the EOAT above the upward-facing camera. Adjust the height and/or the camera focus until the chip and pins are in focus. Teach this height and position as `P_Camera`. Place the chip back down.
* Copy sequence and calibration: Copy the `Stinger_Find` sequence and `UF_Calib_Stinger` calibration, renaming them to something specific to your site. In your copy of `UF_Calib_Stinger`, in the sequence tab select the name of your copy of `Stinger_Find`.
* Calibrate the camera: Move the EOAT to the `P_Camera` position. In your copy of `Stinger_Find`, select 'reteach points' so that the model corresponds to the position of your camera and EOAT stinger. Do the same with your copy of `UF_Calib_Stinger`. Then run your copy of `UF_Calib_Stinger` calibration. This will move the EOAT small amounts, running your copy of `Stinger_Find` over and over again, to correlate the robot millimeter units to the camera pixels. 

If this is successful, you will be able to run vision sequences and receive results in millimeters rather than pixels. 

# Getting started teaching points - Work in Progress!
# RTS points
<img width="451" alt="RTS_PointLayout" src="https://github.com/user-attachments/assets/481bb4f2-54eb-49d8-9bcb-d6c2ce1325ed" />

Points are defined as 10mm above the point of contact with a chip in the tray or socket. This section will go through several helper functions which will let you calculate, set and save relevant camera-point offsets in a csv file. There are several points for us to define aside from the P_Home point we taught earlier.
* Chip trays: The RC+ 7.0 software has a useful tool called Palette, that allows you to define a chip tray such that the robot knows each position on a chip. You will need to teach each corner of the chip tray, these are named in ??? as ???. 
* Sockets: Define the socket positions. (what is the z offset supposed to be??)
* Camera up: This is where the upward-facing camera can take a picture of a chip held by the end-of-arm tooling.
Note the points also define a handedness and EOAT orientation or U coordinate.


Before beginning this process, make a copy of the site_example.csv file in the repository and change the path defined as `SITE_FILE` in `SiteSelection.inc`. This should be the only hardcoded value but is unfortunately unavoidable if you want to properly set all of the correct site specific values from a file when running programs in RC+ not through the command line.

In the `site.csv` file put change the paths listed is REPO_DIR, PROJ_DIR and RTS_DATA to the directory where your repository where the site.csv lives, the path of the robot software project which should be something like `C:\EpsonRC70\Projects\...\RTS_Robot` (you could have directly cloned the repo here or copied the robot specific directory over), and the location you would like the files relating to the vision routines and chip operations to be stored.
Once this is done, you will need to run the SelectSite function in the RC+ command window, you will get a warning about the offsets not being correctly set as they are all 0. - we will do that now.

There are several helpful functions and vision sequences to use which can use to teach the points needed for the different functions. You will first need a points file in the project called `points_{SITE}.pts` (replacing `{SITE}` with your institution like MSU or BNL). In the robot manager you can use the jog and teach tab to steer the arm around and define known points.
There are two points we can use to determine the offsets between the defined points when the vacuum straw or `stinger` is in position at the point, and the position of the robot where the defined point is centered in the focal plane of the down facing camera. Note, we actually will define the points as 20 mm above the chip or features we are trying to find as to avoid collisions.
To do this, we can define two points in which the camera is focused on some static feature of the RTS in two orientations. A useful point for this is the screw in the center of the tray shelf, as this is also roughly the same diameter as the stinger which will become useful.
We can define points P10 and P11 as these are otherwise unused as `PScrewDFLeft` and `PScrewDFRight` in which the screw is in the centre of the image for the orientation of the EOAT where the camera is toward the left or right tray.
![TrayScrew](https://github.com/user-attachments/assets/6b01c764-cfc8-49dc-81f4-1f77005be16f)

Once these two points are taught, the `SetSiteValues` function will use the midpoint of these points to find the position when the stinger is aligned above the screw, before moving the tool down in the Z direction until the contact sensor is engaged. This will then be used to find the difference in the EOAT height in Z between the point of focus and the point of contact. These values will automatically be stored in the `site.csv` file defined in `SiteSelection.inc`

Once this is done, this will make it easier for us to align and teach the other necessary points for the operation of the RTS, and make use of some helper functions which will keep track of the offsets of the camera image with respect to the stinger for different rotations of the EOAT.
`MoveFromPointToImage(Angle, RotateFirst)` and `MoveFromImageToPoint(Angle, RotateFirst)` will allow you to do these movements easily, as well as incorporating any rotation of the hand when moving to the camera focused position.

## Tray points

To define the trays, we need to make points for the chips at the four corners of each tray. The `Pallet` command will then define all of the other points on a grid after we specify how many rows and columns there are.
The four corners are defined like so:
- P1: Bottom Left
- P2: Bottom Right
- P3: Top Left
- P4: Top Right
From the view of the robot, so the "top" points are closest to the user stood in front of the RTS. For each tray we will use different handedness for the arm, using Right handedness to reach the left trays and left handedness to reach the right tray.
For each tray we need to make sure we don't over extend the robot, so for the left tray we will always have the camera side of the EOAT towards the side of the RTS i.e. left for the left tray and right for the right tray. Be mindful of the `U` and `Ag(4)` values, i.e. the `U` coordinate of the position in terms of world coordinates, and the angle of the 4th joint (the rotation). To prevent straining the cabling for the EOAT, it is preferred that points are close to the default position of the EOAT in which the two cleats are aligned and there is a single vertical loop in the cabling. NB - If you are still using the old cabling with the spiral wrap there should be one turn of the cable around the shaft of the arm so that the cable is not over strained or too loose.
As the camera is the opposite side of the cleat, both camera angles which position the camera to the outside of the RTS and above the chips will be around 180 degrees from the default so choose whichever is slightly closer to the preferred Ag(4) value.
![TrayPointAlign](https://github.com/user-attachments/assets/c84c76dc-7e78-4d41-999f-8e977cfcf05f)
<img width="434" alt="RTS_BestOrientations" src="https://github.com/user-attachments/assets/eef7ae74-5995-47ae-8c65-99d66455c132" />


Create a copy of `TrayPointAlign` sequence in the vision guide and call it something like `{SITE}TrayAlign`, click on the Geom01 box so that the actual square geometry appears in the window, don't worry if it doesn't align perfectly just yet, first we want to make sure that the camera is in focus above the chip.  Use the `MoveFromImageToPoint(0,0)` command to move the stinger above the chip, then use the command
```
Go Here -Z(50) Till Sw(8) = On Or Sw(9) = Off
```
to move down until contact is made with the chip, if contact isn't made you can do this again for different Z values until it is. Make sure Sw(8) is On and Sw(9) is Off in the I/O manager. Once contact is made, move up in Z by 10mm and teach this point. Then use the MoveFromPointToImage(0,0) command to go back to where the image is focused. If you have set up the offsets correctly, the image should be clear. If you want to make any adjustments to the focus, remember to go back and do the offset setting step with the screw images. Asjust the box in the vision sequence to line up with the slot of the tray - not the chip!. Be aware that the JEDEC trays may have slightly different profiles and so you may want to draw different boxes for each JEDEC tray type you come across.

The point numbers and names of the tray corner points should be.
```
P2 : Tray_Left_P1
P3 : Tray_Left_P2
P4 : Tray_Left_P3
P5 : Tray_Left_P4
P6 : Tray_Right_P1
P7 : Tray_Right_P2
P8 : Tray_Right_P3
P9 : Tray_Right_P4
```
With the first point taught, you can more easily steer the robot to each corner point, and use the MoveFromImageToPoint and MoveFromPointToImage commands to teach these. If you want to be exact you should also do the full procedure of making contact with the chip, then moving 10mm up in Z to define the point each time to account for any small differences across the plane of the two chip trays.

## Socket points
![SocketPointAlign](https://github.com/user-attachments/assets/738c844f-df7a-4735-a77a-35691bc6706b)

Once all the chip trays have been taught, we can move on to the sockets. Again, we need to use Right Handed points for the Left DAT board and Left Handed points for the Right DAT board.
Create a site specific copy of SocketAlign (LARASIC and COLDATA) or SocketAlignLarge (COLDATA).
Socket points are labeled as `Socket_L_NN` or `Socket_R_NN` where `L` and `R` indicate the DAT board. The digits NN, are the DAT-specific socket numbers, which are 01-08 for LArASIC positions, 11-18 for ColdADC, and 21 & 22 for COLDATA. Numbering on the left DAT board increases from back to front, and on the right DAT board from front to back. The point numbers must be set to 101-121 on the left board, and 201-221 on the right board for the robot code to work, i.e. `P(216)` is Socket_R_16, or the 6th ColdADC chip socket on the right DAT board (See diagram)
Manually load a chip into one of the sockets.
Use the copy of socket align to roughly line up with the sockets.
Here the camera should be oriented such that the rest of the EOAT cannot cause any collisions, if you have multiple socket types on the same board nearby you may also want to orient the tool so that the camera will not collide with the other sockets when moving up and down.

Collision of the rest of the EOAT with the sink is mainly a concern for the first and last LArASIC and ColdADC chip sockets on each board, and collision of the camera with the sockets is mainly a concern for the LArASIC and ColdADC sockets which are closer together.

In most cases, 
- LARASIC, orient the camera so that it is toward the center of the RTS and toward the robot.
- COLDADC, orient the camera so that it is toward the side of the RTS and away from the robot.
- COLDATA, orient the camera so that it is toward the side of the RTS and away from the robot.
Double check this has no cases which may introduce a collision.

Again we should be careful of the `U` and `Ag(4)` values here, keeping `Ag(4)` closest to its default value.

Note, we want the point defined as 20 mm above contact, and this will put the focal plane of the image in line with the chip - not the top of the socket, or the mezzanine board, or the DAT board.

Follow the same procedure as used for the tray positions, with the MoveFromImageToPoint, move down until contact is made, move up 10mm, teach the point, MoveFromPointToImage, then adjust the boxes in the sequence copy to fit your image. Use this to steer to the other sockets, align and teach the points. If you don't have chips loaded you will not be able to do the contact check but this should be okay, you may want to adjust the Z values accordingly later.