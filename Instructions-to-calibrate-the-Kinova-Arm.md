_Ref Document: http://kinovarobotics.com/wp-content/uploads/2015/03/Kinova-SDK-User-Guide-1.0.6.pdf_


### Install Kinova Jaco2 arm SDK
If the installation throws an error of the permissions: run the commands inside the installSDK64.sh separately on the terminal. Especially,  give the permissions to the ./jaco2Install64_1.0.0 using: sudo chmod a+x ./jaco2Install64_1.0.0.
Initializing the arm to home position in angular control mode:
	g++ angular.cpp -I /opt/kinova/ -L /opt/kinova/ -o angular -ldl
./angular


### Position Calibration
Put the arm in admittance control mode. Open the development center GUI under /opt/kinova.  Open  the Admittance tab on the right panel. Run the launch code.
Eyeball the position of the actuators to be in perfect vertical position and each actuator in a 180 deg mode. (You can choose any other calibration position too. References are available in /opt/kinova/Guides/JACO_6DOF Advanced Specification Guide v1.0.2.pdf).
Note: You can monitor the angle of each actuator under the monitoring/angular tab
Under Advanced tab → Zeroing option: Specify the index of the actuator (base actuator index =16, rest incrementally away from the base). Update the zero position.
Turn off the arm. Turn it on again. Now run the angular.cpp again. It should take the arm to the set configuration (Check /opt/kinova/Guides/JACO_6DOF Advanced Specification Guide v1.0.2.pdf for the configuration). For a different initialization, you can modify the home position in the angular.cpp file.


### Torque Calibration
Check if at home position (all actuator at 180) all torque sensors are displaying nearly zero current values.
Modify the home position in the angular.cpp file to generate a range of motion for each actuator separately. For each actuator at each extrema, check if the current value is not oscillating too much. If not, you can update the torque sensor value under advanced → torque zero (Indexing again remains the same). 
Note: If there are some errors in the current values (torque values), the position calibration needs to be done again.


### Parameter Estimation:
Run the file gravity_z_estimation.cpp. It will run for 10-15 minutes and generate the parameter file. 
Note:  The arm will run on its own, but the operator must be ready to push estop button in case the arm collides with itself. In the case of collision, position calibration needs to be done again.


### Updating Bootloader hex file:
Follow the steps mentioned in the User-Guide
You need to run ActivateServiceConfiguration_Ubuntu64 under /opt/kinova/RobotConfiguration/ folder


