#### Summary

1. [Requirements](#requirements)

2. [Download the script](#download-the-script)

3. [Change the device identifier inside the script](#change-the-device-identifier-inside-the-script)

4. [Assign the script to the device inside FL Studio](#assign-the-script-to-the-device-inside-fl-studio)

5. [Troubleshooting](#troubleshooting)

## Requirements

- FL Studio 20.7.1 or greater
  - Released on June 23rd, 2020
  - Windows build 20.7.1.1773
  - macOS build 20.7.1.1094
  - MIDI Scritping API version 4
- Komplete Kontrol 2.3.0
- Maschine 2.10.1 (only necessary for Maschine devices)
- Download the latest firmware for your device on the [Drivers](https://www.native-instruments.com/en/support/downloads/drivers-other-files/) page.
- If there are any standalone drivers for your device, download them as well.

## Download the script

You can go to the [Releases](https://github.com/hobyst/flmidi-kompletekontrol/releases) page, go to the latest release, download the "Native-Instruments-Komplete-Kontrol.zip" asset and extract the file on the FL Studio scripts folder, located on:

- Windows: `Documents\Image-Line\FL Studio\Settings\Hardware\`
- macOS: `Documents/Image-Line/FL Studio/Settings/Hardware/`

But if you want a more automated install and update process, you can use Git and a terminal:

1. Download and install [Git](https://git-scm.com/downloads)

2. Open a terminal and run line by line:
   
   - Windows:
     
     ```batch
     cd "%USERPROFILE%\Documents\Image-Line\FL Studio\Settings\Hardware"
     
     git clone https://github.com/hobyst/flmidi-kompletekontrol.git --recurse-submodules "Native Instruments Komplete Kontrol"
     ```
   
   - macOS:
     
     ```bash
     cd "~/Documents/Image-Line/FL Studio/Settings/Hardware"
     
     git clone https://github.com/hobyst/flmidi-kompletekontrol.git --recurse-submodules "Native Instruments Komplete Kontrol"
     ```

Indifferently of whatever installation method you used, the folder structure inside the Hardware folder should look like this:

- ...

- `Native Instruments Komplete Kontrol/`
  
  - `.git/` (this folder will appear if you used the Git method)
  - `nihia/`
    - ...
    - `nihia.py`
    - ...
  - ...
  - `device_Komplete Kontrol.py`
  - `device_Komplete Kontrol (S-Series Custom MIDI Map).py`
  - ...

- ...

If inside the `nihia` folder there's no file called `nihia.py`, then you got the wrong asset file from the Releases page or you did `git clone` without the `--recurse-submodules` argument.

## Change the device identifier inside the script

Since the script is able to support multiple devices and some of them have differences in their behaviour, the script needs to know which kind of device you are using to make the controller behave properly. It would be possible to make FL Studio do this automatically, but because at the present time there's no way to retrieve the name of the MIDI device the script is running on, you will have to report this manually. As long as you don't change your controller or you use different devices from different series, this will be a one time action.

By default, the script is set to interface with Komplete Kontrol S-Series MK2 devices, Maschine MK3 and Maschine Studio devices. If you are going to use one of devices, you can skip this step and go to the [script assigning](#assign-the-script-to-the-device-inside-fl-studio) step.

1. Go to the folder where the script is located

2. Open it using a text editor (like Notepad) or a code editor (like Visual Studio Code)

3. Scroll down a few lines and you will find a section defined by a stack of hashes `#` and titled "User-editable constants for script customization". There, you will find a few lines that look like this:
   
   ```python
   # Tells the script which kind of device are you using
   # Possible values: "A_SERIES", "M_SERIES" or "S_SERIES"
   DEVICE_SERIES = "S_SERIES"
   ```

4. The `DEVICE_SERIES` variable is the one that tells the script which device is interfacing. Change the `"S_SERIES"` text to be the identifier matching your device as described on the hashed text. If you are using a device that doesn't belong to the Komplete Kontrol family or you have doubts then this table might help you:
   
   | Device                              | `DEVICE_SERIES` ID       |
   | ----------------------------------- | ------------------------ |
   | Komplete Kontrol S MK1 (not tested) | `A_SERIES`               |
   | Komplete Kontrol S MK2              | `S_SERIES`               |
   | Komplete Kontrol M                  | `A_SERIES` or `M_SERIES` |
   | Komplete Kontrol A                  | `A_SERIES`               |
   | Maschine MK3 (not tested)           | `S_SERIES`               |
   | Maschine Studio (not tested)        | `S_SERIES`               |
   
   Other devices haven't been tested neither there's an actual idea on how they talk to the software, but trying each profile to see what works the best might be an option as well.

5. Once set to the right value, just save the file and go to the next step.

If you are using more than one keyboard and they are from different series, on FL Studio you can go to View > Script output, click on the tab with the name of the device that is behaving badly (the main issue would be that the 4D Encoder doesn't act as expected) and modify the value of the `DEVICE_SERIES` variable at runtime by running this line on the interpreter:

```python
DEVICE_SERIES = "<the identifier of your device>"
```

You'll have to do this every time you launch FL Studio and only for that device, but you can also duplicate the `device_Komplete Kontrol.py` file, open the copy, change the value of the variable and change the `# name` field on the first line of the script so it doesn't get confused with the other one. Then, link that second script to the device that wasn't behaving correctly and that's it.

## Assign the script to the device inside FL Studio

1. Connect your keyboard to your computer

2. Launch FL Studio

3. Go to Options > MIDI Settings. You'll find something like this:
   
    ![](resources/installation/script-assignment-1.png)
   
   There will be from 2 to 3 MIDI devices with the Komplete Kontrol name on it for each keyboard connected. The one we are interested on is the one with the "DAW" tag on it. This port is used by NI devices to send and recieve commands to and from the DAW software the user is using to enable the deep integration features.

4. Click on the DAW device entries on both Output and Input lists and assign them a port. It can be any port you want, but it has to be the same on both.
   
    ![](resources/installation/script-assignment-2.gif)

5. Click on the Enable button to tell FL Studio to recieve MIDI signals from the keyboard. Do it both on the MIDI and the DAW devices. On S-Series, you do it on both the DAW device and the one that is just named "Komplete Kontrol - X".
   
    ![](resources/installation/script-assignment-3.gif)

6. Finally, select the DAW device on both Input and Output lists, open the "Controller type" menu and select the "Native Instruments Komplete Kontrol (user)" script.
   
    ![](resources/installation/script-assignment-4.gif)

Now the device should have entered into deep integration mode, and the mixer should show up on the screen of the device.

**Bonus for S-Series keyboards:** There should be a second MIDI script on the list called "Native Instruments Komplete Kontrol (S-Series Custom MIDI Map) (user)". You can link this script to the MIDI port of your keyboard (named "Komplete Kontrol - X") to use the white buttons at the top of the screen when the keyboard is on MIDI mode to trigger different actions inside FL Studio (you need to be using the default MIDI template from the Komplete Kontrol software in order for this optional script to work):

| Button | Action                                    |
|:------ |:----------------------------------------- |
| 1st    | Creates a new pattern and asks for a name |
| 2nd    | Shows the playlist                        |
| 3rd    | Shows the channel rack                    |
| 4th    | Shows the piano roll                      |
| 5th    | Shows the full-screen plugin picker       |
| 6th    | Shows the mixer                           |
| 7th    | Shows the MIDI settings                   |
| 8th    | Closes all windows                        |

## Troubleshooting

- **Powercycle your device:** As simple or stupid it might appear to be, turning your device off and on might solve some problems in certain situations. Try it first before doing anything more if you have any problems:
  
  - **S-Series:** These ones have a dedicated power on/off button on the back. Use it to turn your device off and back on.
  
  - **A-Series and M-Series:** These power on and off only by the USB power. To turn off and on your device, just unplug it from your PC and then plug it back.
  
  - If this does nothing, try restarting your PC as well.

- **There's no DAW MIDI port (Windows):** The DAW port is a virtual MIDI port created by the drivers of the keyboard when they detect a Komplete Keyboard connected. If it doesn't appear then it might be due to a corrupt driver install or an error on the initialization of the driver. Try to reboot your PC. If that doesn't work, then:
  
  - Disconnect any NI device from your PC
  
  - Go to the Windows Settings (or the Control Panel) and uninstall all of the Komplete Kontrol named elements on the Apps and Features list:
    
    ![](resources/installation/troubleshooting-1.png)
  
  - Restart your computer
  
  - Run Native Access as an administrator and re-install Komplete Kontrol
  
  - Run Komplete Kontrol as an administrator to finalize the installation of the drivers
  
  - Restart your PC once again
  
  - If the problem persists, contact Native Instruments to get technical support