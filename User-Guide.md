# [SLCB] ShoutOutClip User's Guide

## Introduction:

### Motivation:

### What the script will do:

### What the script won't do:

### Features:

## About the Script Commands:

### Importing Commands:

### Commands details:

## About the Script Interface:

## About the dashboard:

### Opening the dashboard:

### Dashboard details:

Whenever the **dashboard** is opened, no matter the way you chose to do so, a black window with some log actions will be displayed on screen. By any means close that window or the **dasbhboard** will be closed with it.

When you open the dashboard for the first time, some default/basic settings are created for use with the script.

The dashboard is formed by sections, as described below:

#### Script Settings:

#### Overlay Settings:

#### Manage Casters:

This tab is used to **add**, **edit** or delete casters to the script database.

##### Add new caster:

![Add new caster section](./images/add-caster.png)

1. **Caster's Twitch username**:

   Use this to enter the name of a caster you wish to save on the script database.

2. **Caster's custom message**:

   Use this to enter a custom message you wish to be sent for the saved caster.

   1. IF the field is left with the **DEFAULT** value, it will shout out the caster with the message set on [Script Settings](#script-settings).
   1. IF the field is left blank, no message will be sent on chat during a shoutout (this is useful for situations where Ai Generated shotuout messages are used)
   1. IF you wish to edit the message, it needs to follow some defaults:

      1. **{caster}** MUST be included on the message - this will be replaced on the message sent on chat by the caster shouted
      1. **{game}** MUST be included on the message - this will be replaced on the message sent on chat by the last game played by the caster shouted
      1. **{url}** MUST be included on the message - this will be replaced on the message sent on chat by the caster's Twitch profile url.
      1. Always add spaces **BEFORE** and **AFTER** each of those parameters for safety, preventing any possible misleading information:

      ```py
      # Bad example of message - missing space after {url}:
      Welcome {caster} which was playing {game} on {url}!

      # Good example of message - all required spaces are in place:
      My friend {caster} - (check their page on {url} ) - was last saw playing {game} on their channel!
      ```
3. Save caster:
    
    Use this to save the changes made above to the script database
4. Discard Changes:

    Use this to cancel the changes made above, by clearning all the fields before it's saved to the script database

##### Edit caster:

![Edit caster section](./images/edit-caster.png)

1. **Select a caster to edit**:
2. **Caster's Twitch username**:
3. **Caster's custom message**:
4. **Automatic shoutout caster?**:
5. **Save changes**:
    
    Use this to save the changes made above to the script database
6. **Discard Changes**:

    Use this to cancel the changes made above, by clearning all the fields before it's saved to the script database
7. **Delete caster**:

    Use this to remove permanently the selected caster from the script database

#### About:

This tab is used to display some basic and aditional information about the script.

## OBS Settings:

This set of instruction is going to help you on adding and setting **OBS** to use the script.

### Adding the Overlay:

Adding the overlay to use with this script works as adding any overlay on it. But in order to provide a better compatiblity between the script and **OBS**, it's adivised to follow the notes below.

**NOTE: Remember that the order how the applications _Streamlabs Chatbot_ and _OBS_ are opened may affect in the final result. _ALWAYS_ open the chatbot before opening OBS!**

1. Right-click on the script name `[SLCB] ShoutOutClip` on the **Scripts** tab on **Streamlabs Chatbot** and select the option `Insert Api Key`
2. Select the scene where you want to add the overlay
3. Add a new Browser Source on **OBS** on the selected scene with the name you want

![New scene](./images/new-scene.png)

4. On the source properties, make sure that:

   1. The option `Local file` is unchecked
   1. The option URL has a value that matches the format:

      `file:///<script_folder>/SLCB-ShoutOutClip/ShoutOutClip-Overlay/shoutout.html`

      replacing `<script_folder>` by the directory where your script is installed

   1. `Width` is set to your main screen witdh and `Height` is set to your main screen height (usually it's **1920 by 1080**)
      1. If you make use of wider screens, it's advised to set both width and height on the proportions indicated above.
   1. The option `Control audio via OBS` is chekced (optional)
   1. The option `Refresh browser scene when scene becomes active` is checked (optional)
   1. Everything else is set as default

![OBS settings](./images/properties.png)

5. Set the volume level of the source created to your desired volume level, if you optioned to allow OBS to control the audio of the overlay source.
   1. In this case, make sure to set the volume level on the dashboard set to **100%**, before making any adjustments to the source volume level.

![Volume level](./images/volume.png)

6. Adjust the tracks settings the way you like, to make the audio from the overlay to be recorded on the channels you want, if you optioned to allow OBS to control the overlay of the source - you may need some knowledge on how tracks work on OBS if you wish make use of this advanced control.

## Troubeshooting:

This is a quick information on how to trobleshoot some of the issues found during the execution of the script. If your issue is not listed here or the solution provided does not work for you, [contact the developer](https://rebrand.ly/vonDiscord) so we can try to find a solution for your specific case.

### Dashboard does not open:

The most common cause for the integrated dashboard not to open is mainly because there is more then a single Python install on the user machine or Python 2.7.13 did not created the necessary enviromental variables in order to work properly.

If you think that's the case, be sure to adjust the user and system variables as displayed below, by placing the correct instalation path as displayed on the images (the images assume that **Python 2.7.13** is installed on the root directory of **D:\\** drive and that the aditional version of Python in the current machine is **Python 3.12**).

1. **User Environment Variables Settings**:

![User Environment Variable](./images/user-env.png)

1. **System Environment Variables Settings** :

![System Environment Variable](./images/system-env.png)

- If you use a different operational system other than Windows, you may need to check the documentation of your operational system in order to set the environmental variables as displayed above.
- If you use Windows, have followed the ins

### The selected font is not displayed correctly on my overlay:

If you are dealing with this issue, it happend due to the nature on how **Python (and Tkinter)** detects fonts installed on your machine.

Some fonts variants and or styles may not be selected via the script **dashboard** and in this case they have to be added to OBS manually, using the small CSS file, provided with the script.

This file is accessible by clicking the button **OBS font fix** on the main script UI (the UI provided by Streamlabs Chatbot), under the section **Troubleshooting**.

Clicking there, it should open the file contents on your default text editor (usually **Notepad** - for windows users). If the file does not open automatically, please **[contact the developer](https://rebrand.ly/vonDiscord)**, for further instructions.

Just copy the content of that file and place it on the custom CSS option for the added source to the overlay, replacing the part `'Your font here'` by the font you desire, just like shown in the images below:

![OBS Custom CSS overlay settings 01](./images/custom-css-original.png)
![OBS Custom CSS overlay settings 02](./images/custom-css-edited.png)

That will then force OBS to render the overlay with the font described between the quotation marks, which in the example will be the font **Sansation**.

> ### **IMPORTANT:**
>
> **DO NOT CHANGE ANYTHING ELSE ON THE PROVIDED PRESET BECAUSE IT MAY BREAK THE OVERLAY.**

<hr>

###### <a name='fn_01'>1</a>: Keep in mind that the script loading is still affected by how many sounds are stored in the sounds folder

###### <a name='fn_02'>2</a>: Note that it's also possible to add any chat message using custom commands. To learn more, pleace refer the section [Creating Custom Commands](#creating-custom-commands) above.
