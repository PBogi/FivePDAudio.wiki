Follow these steps to ensure everything is working or gather information for me to help you.

[[_TOC_]]

## Check the issues page
[Click here](https://gitlab.pbogi.com/bogi/fivepdaudio/-/issues)

Maybe I am already aware of your issue.

If you find your problem and the issue is labelled "**need more information**", please follow the steps below and [send a bug report](#send-a-bug-report) with a detailed description.


## Refresh and restart
Many times, restarting can magically fix issues.

Also, FiveM seems to not always detect new files correctly, so using the ``refresh`` command before and after restarting can help

## Check if resource starts successfully
1.  Connect to the server and open the client console by pressing F8 on your keyboard
2.  Type ``start fivepdaudio`` (or ``restart fivepdaudio`` if it is already started)
3.  The output should look like this:

```
script:chat Started resource fivepdaudio
citizen-legacy-net-resources Required resources: fivepdaudio
citizen-scripting-core Creating script environments for fivepdaudio
script:fivepdaudio Loaded FivePDAudio_Client.net, Version=*VersionNumber*, Culture=neutral, PublicKeyToken=null into ScriptDomain_*SomeNumber*
script:fivepdaudio Loaded Newtonsoft.Json, Version=*VersionNumber*, Culture=neutral, PublicKeyToken=*SomeNumber* into ScriptDomain_*SomeNumber*
script:fivepdaudio Instantiated instance of script fivepdaudio.Main.
```

If you don't see all of these messages or get any error message, check the ``fivepdaudio`` folder. It should be named exactly like that (all in small letters!) and it needs to be located in the ``resources`` folder.

Try to delete the folder and extract it again from the zip file (follow the [installation instructions](Server-Admins/Installation)).

If the issue persists, please [send a bug report](#send-a-bug-report) with a detailed description of your issue.


## The resource starts, but I can hear nothing
If the resource is starting fine, but you are still not hearing anything, please follow these steps:

**Make sure your GTA volume is not too low**
*  Press ESC, go to Settings, Audio and check if "SFX Volume" is turned down completely

**Make sure your FivePDAudio volume is not too low**
*  Enter the following command in the chat-window (**T**) to reset the volume to default: ``/audio volume 0``
   * You should get the following message: ``[FivePDAudio] Volume set to 50%``
* Wait for the next callout (or call for backup)

**If you are still not hearing anything, enable debug messages**
* Enter the following command in the chat-window (**T**): ``/audio debug true``
* Open the client console (**F8**) and wait for the next callout (or call for backup)
* You should see output like this (can vary a little):
```
script:fivepdaudio Received callout information
script:fivepdaudio Finished creating playlist, adding it to dispatch queue
script:fivepdaudio Playing audio
script:fivepdaudio Stopped playing audio
```
[Send a bug report](#send-a-bug-report) with a detailed description of your issue. Include any error message and also the debug messages you get!

## Send a bug report
[Send me a message on GPM](https://gtapolicemods.com/index.php?/profile/9089-bogi/) and use the following template.
* Include as much information as possible but at least the information gathered in the previous steps.
* You can attach screenshots, videos or any other media containing helpful information
>>>
FiveM Artifact Version: \
FivePD Version: \
FivePD Audio Version: \
I followed every step on the Troubleshooting Wiki Page: \
Short Description: \
Error message(s) (if any): \
\
\
\
Debug output (if any): \
\
\
\
Detailed description: \
\
\
\
>>>