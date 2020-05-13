If you are unable to reach the Jaco arm, the firmware may have become corrupted and needs to be re-installed. Use `lsusb` to confirm that the arm cannot be detected.

If the arm cannot be detected, plug it into a Windows laptop with Jacosoft installed, and see if the software is able to detect the arm (as indicated by the colored circles in the top-right corner of the Jacosoft window). If you do not have the Jacosoft software installed, download it [here](https://drive.google.com/open?id=0B1lFvpSQCcXpSS1GdGFFMGRYVkk).

**NOTE: Kinova has replaced Jacosoft with the Kinova Software Development Kit.**

If Jacosoft does not respond to the arm being plugged in, re-install the arm firmware using the following steps:

1. While the arm is powered off, use a paperclip or wire to short-circuit the two pins circled in red in the picture below. The short must stay in place during the procedure. 

![](https://github.com/HLP-R/hlpr_documentation/blob/master/troubleshooting/jaco_short.jpg)

2. Power up the arm, and launch Jacosoft. The arm should be detected, and a message in the top-right corner should state ''Boot Loader mode activated: Reprogram your Jaco''. 

3. Download the [firmware .hex file](https://github.com/HLP-R/hlpr_documentation/blob/master/troubleshooting/KR4451_6.1.16_JACO-7DOF-Spherical.hex). **Note** this is the firmware file most recently used by the GT RAIL lab for the 7DOF Jaco2 arm. If you are using a different arm or have a custom firmware file, you will need to locate the corresponding .hex file.

4. In the Diagnosis tab of Jacosoft, at the bottom, you will find a ''Update your Jaco'' section. Simply browse the .hex file and send it to the arm with the icon containing the blue arrow. This process should take a minute.

5. Once completed, Jacosoft will prompt a message that the operation is completed, and to reboot the arm. After rebooting the arm, it should work normally.