## Simulating location

You can simulate a static location on the emulator. 

Go to _Debug > Location > Custom location_ and enter the desired coordinates. 

---

To simulate a ride with a [GPX file](https://mapstogpx.com/mobiledev.php), you will need to run the emulator through XCode. 

- Click on _File > Add Files to "CoopCycle"_, and choose a GPX file from your computer
- Click on _Product > Run_ to launch the emulator. 
- Go to _Product > Scheme > Edit Scheme_
- In the _Options_ tab, check _"Enable Location Simulation"_, and choose the GPX file in the _"Default Location"_ dropdown
- Click on _Product > Run_ to launch the emulator again. 