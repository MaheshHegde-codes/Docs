Step 1 : Select the root clocks..

          ECO --> 
	 If ECO Selected:
│    │    ├─ Enable ECO pins
│    │    ├─ Configure ECO trim values ( trim values are needed to calibrate the phy characteristics like voltage, load capacitance etc.. of external osc with our MCU)
│    │    └─ Wait for ECO_READY

		IMO --> directly can be used..


--> IMP -- Always path 0 ( IMO clock) is used as the default boot clk from the SROM since no other clocks are configured at Power on reset..
SO we are not modifying the path --> but it can be configured after the CM0 jump, but not recommended.


<img width="1090" height="286" alt="image" src="https://github.com/user-attachments/assets/b41e466e-e7af-4113-be38-474d10efb407" />

