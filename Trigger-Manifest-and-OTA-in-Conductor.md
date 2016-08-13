Trigger manifest update:

    $ adb shell am broadcast -a edu.buffalo.cse.phonelab.conductor.ManifestTask.Check

Trigger OTA update:

    $ adb shell am broadcast -a edu.buffalo.cse.phonelab.conductor.PlatformUpdateTask.Check