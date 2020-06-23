If you're having a problem with Background Music that the developers can't reproduce, it can be helpful to get debug-level logs (more detailed log messages) and attach them to your [issue](https://github.com/kyleneideck/BackgroundMusic/issues).

# Option 1: Install a snapshot version

Install the latest snapshot version from the [releases page](https://github.com/kyleneideck/BackgroundMusic/releases). It'll be named something like `1.2.3-SNAPSHOT-abc1234`. Snapshot versions have all the latest changes, but don't get tested much.

When the installation finishes, option-click on the Background Music icon to reveal the Debug Logging menu item and select it. Then continue from [Getting the log messages](#getting). After you've finished with that, you'll want to disable debug logging because it uses a bit of CPU and could cause audio glitches.

You only get debug logs for `Background Music.app` this way. We're still working on it for BGMDriver and BGMXPCHelper (the virtual audio driver and a helper program), but in the meantime you can install a debug version if you want the complete logs.

# Option 2: Install a debug version

The most recent debug version is currently [0.4.0-DEBUG-f20dd57](https://github.com/kyleneideck/BackgroundMusic/releases/tag/0.4.0-DEBUG-f20dd57), but you may want to check the [releases page](https://github.com/kyleneideck/BackgroundMusic/releases) to see if there's a newer one.

After you've finished getting logs, you'll want to uninstall the debug version and reinstall a non-debug version. (The latest snapshot version from [Releases](https://github.com/kyleneideck/BackgroundMusic/releases), probably.) You don't want to use a debug version all the time because they're compiled without optimization, so you can get audio glitches when there's high CPU load.

# <a id="getting"></a> Getting the log messages

Paste this command into Terminal.app and press enter:

```
log stream --info --predicate 'process == "coreaudiod" or process == "Background Music" or process == "BGMXPCHelper" or composedMessage contains[cd] "Background Music" or composedMessage contains "BGM"'
```

Close Background Music and reopen it and you should see the log messages printed in Terminal.app. Reproduce your bug, copy all of the log messages and attach them to your issue.

## Console.app

It doesn't work quite as well, but you can also use Console.app to read the logs. Search for messages from the `Background Music` and `coreaudiod` processes:

<img width="414" alt="image" src="https://user-images.githubusercontent.com/2290968/41070001-c00b8856-6a33-11e8-915e-5bdd14838e33.png">
