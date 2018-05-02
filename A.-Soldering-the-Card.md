0. [**Optional**] Decide about your [output configuration](03.-Connecting-Consumers.md). If you don't use some of the ULN2803 chips because you'll connect your small power loads directly to the shift registers, close all eight solder bridges where you will **not** put a ULN2803 driver chip.

![Solder bridges](images/kicad_2018-05-01_22-53-10.png)
![Solder bridges in place](images/kicad_2018-05-01_19-39-53.png)

1. Solder 12 IC sockets (except where you closed the solder bridges) in place. **Do not yet solder the Teensy socket**

![Step 1](images/Solder_step1.png)

2. Next install 12 capacitors and solder

![Step2](images/Solder_step2.png)

3. Next install all screw terminals in place and solder. If you decide to **not** use a Teensy, there's no need for the upper row of terminals with the Teensy I/Os.

![Step3](images/Solder_step3.png)

4. If using the optional Teensy, install header risers and solder in place. On the inner pin row, only two pins are actually connected. You can align the header risers with a Teensy to make them perfectly straight during soldering, but take care of static electricity and don't overheat the Teensy.

![Step4](images/Solder_step4.png)

5. Install all IC's and make sure proper orientation of IC's on the board. Verify Pin 1 is in proper location.  

![Step5](images/Solder_step5.png)

6. Recheck all solder joints visually and double check all IC's orientation.

7. **Congrats,** you are now ready to wire up and test your new shift register output card.


Some tips for beginners:

- Always start with a clean and tinned tip on your soldering gun.  
- Use a 40W gun or, if you have an adjustable temp iron, use 330 °F (165 °C).
- Clean the tip of the soldering iron after every 10-15 pins soldered.
- Use an old toothbrush to clean soldered side of pcb when complete.
