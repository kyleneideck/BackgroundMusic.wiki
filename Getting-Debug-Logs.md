If you're having a problem with Background Music that the developers can't reproduce, it can be helpful to get debug-level logs (more detailed log messages) and attach them to your [issue](https://github.com/kyleneideck/BackgroundMusic/issues).

You can't turn on debug logging in normal builds of Background Music yet. We're still working on that, but in the meantime you can install a debug build. The most recent debug build is currently [0.2.0-DEBUG-5f31f54](https://github.com/kyleneideck/BackgroundMusic/releases/tag/0.2.0-DEBUG-5f31f54), but you may want to check the [Releases](https://github.com/kyleneideck/BackgroundMusic/releases) page to see if there's a newer one.

After you've installed a debug build, open `/Applications/Utilities/Console.app` and search for messages from the `Background Music` and `coreaudiod` processes:

<img width="414" alt="image" src="https://user-images.githubusercontent.com/2290968/41070001-c00b8856-6a33-11e8-915e-5bdd14838e33.png">

Then clear the log, reproduce your bug, copy the log messages and attach them to your issue. (There will be some unrelated messages from `coreaudiod`, but you don't need to bother taking them out.)

After you've finished, you'll want to uninstall the debug build and reinstall a release build. (The latest snapshot build from [Releases](https://github.com/kyleneideck/BackgroundMusic/releases), probably.) You don't want to use a debug build all the time because they're compiled without optimization, so you can get audio glitches when there's high CPU load.