Only push to the develop branch if you're confident that the changes work. Stage your work-in-progress on other branches.

Please test both clean flash and OTA works before you push to PhoneLab develop branch. Here are the steps:

- Find the latest release release version here: https://docs.google.com/spreadsheets/d/1_mfTQRBopVhhBvIo2xsw30r6FzsIWatBmLZCaFuEhdc/pubhtml

- Switch all branch to `phonelab/cm-13.0/release-x.x.x`, do a clean `dist build`

- Save the target and image files somewhere: `out/dist/{cm_shamu-target_files-x.x.x.zip, cm_shamu-img-x.x.x.zip}`

- Switch all repos to phonelab/cm-13.0/develop branch, do a clean `dist` build.

- Generate OTA package:
 ` ./build/tools/releasetools/ota_from_target_files -i previous-target-files.zip current-target-files.zip ota.zip`

- Clean flash the previous image file.

- Adb sideload the ota package.

- Test if platform after OTA works.