# Quest-FOV-adb-shell-commands-
Here is a repo that has the following exact adb shell commands for changing the quest 2/3 recording FOV

the first two commands are ment to be input separately
  
debug.oculus.headsetOverride 1 and setprop debug.oculus.captureFovDegrees ANYVALUE

and the second all together

Second: setprop debug.oculus.headsetOverride 1 && setprop debug.oculus.captureFovDegrees 120 && setprop debug.oculus.eyeFovUp 60 && setprop debug.oculus.eyeFovDown 60 && setprop debug.oculus.eyeFovInward 60 && setprop debug.oculus.eyeFovOutward 60 this is the second command
