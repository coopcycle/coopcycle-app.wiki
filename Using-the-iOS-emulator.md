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

## Testing deep linking

The app is configured to handle [deep links](https://facebook.github.io/react-native/docs/linking), i.e it is able to open some links directly. At the moment, it is configured to open registration confirmation links, but more links may be added in the future. 

```
xcrun simctl openurl booted coopcycle://register/confirm/abcdef123456
```

Also check [React Navigation docs](https://reactnavigation.org/docs/deep-linking/#testing-deep-links) on how to test deep links. 