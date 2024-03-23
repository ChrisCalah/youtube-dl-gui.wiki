Welcome to the youtube-dl-gui wiki!

# Fixing issue [#107](https://github.com/StefanLobbenmeier/youtube-dl-gui/issues/107) on main branch 

# Step 1: Understand the code and where the bug is
Assuming [#107](https://github.com/StefanLobbenmeier/youtube-dl-gui/issues/107) is correct

[FfmpegUpdater.js](https://github.com/ChrisCalah/youtube-dl-gui/blob/master/modules/FfmpegUpdater.js) is used in [main.js](https://github.com/ChrisCalah/youtube-dl-gui/blob/master/main.js).
[main.js](https://github.com/ChrisCalah/youtube-dl-gui/blob/master/main.js) instantiates the class FfmpegUpdater and uses function checkUpdate()

CheckUpdate() can be considered the main function of [FfmpegUpdater.js](https://github.com/ChrisCalah/youtube-dl-gui/blob/master/modules/FfmpegUpdater.js) 
CheckUpdate() first confirms whether or not Ffmpeg is preinstalled

It then obtains the local version and the remote version



log 3/23: It turned into a project to understand someone else's code more than anything!