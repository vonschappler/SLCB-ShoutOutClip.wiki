## Dashboard Interface

![Dasboard interface](./images/dashboard.png)

### Opening the dashboard:

The dashboard can be opened in two different ways:

<details>
<summary>Using command lines (provides a better user experience - in my opinion)</summary>

To open the dashboard using Windows Powershell type the code below when it opens, if you have just one version of Python (Python 2.7.13) installed on your machine:

```powershell
# if just python 2.7.13 is installed on your machine
cd <slcb_install>/Services/Scripts/SLCB-ShoutOutClip/ShoutOutClip-GUI; python ShouOutClip_App.py

# if two or more versions of python is installed on your machine
cd <slcb_install>/Services/Scripts/SLCB-ShoutOutClip/ShoutOutClip-GUI; py -2 ShoutOutClip.py
```

**NOTES**:

1. Remember to replace <slcb_install> by the folder path where your Streamlabs Chatbot is installed before running any of those commands.

2. If you prefer using the normal Command Prompt, the commands above need to be used in sightly different way (each command on its line, instead of linked with a ';'):

```powershell
cd <slcb_install>/Services/Scripts/SLCB-ShoutOutClip/ShoutOutClip-GUI

python ShoutOutClip_App.py
```

or (if you have other versions of python installed with python 2.7.13)

```powershell
cd <slcb_install>/Services/Scripts/SLCB-ShoutOutClip/ShoutOutClip-GUI

py -2 ShoutOutClip_App.py
```

- Tip: In order to make this folder typing on the Command Prompt / Windows PowerShell, make use of the tab key to auto-complete folder names

3. Remember to ALWAYS open either Windows PowerShell or the normal Command Prompt as administrator in order to use the dashboard as an stand-alone application

</details>

<details>
<summary>Using Streamlabs Chatbot:</summary>
Opening the dashboard using Streamlabs Chatbot is a lot eaiser than using the command lines. But there is a catch to it, this will "lock" the bot execution for as long as the dashboard is opened.

To open the dashboard using Streamlabs Chatbot, you can either:

1. **Click on the button `Open Dashboard` in the Script GUI inside the Scripts tab of the chatbot**; or

2. **IF you have already imported and enabled the commands provided with the script to your Commands tab, just type the command `!shoutdb` on the bot's chat console tab**.
</details>

<hr>

### Dashboard details:

Whenever the **dashboard** is opened, no matter the way you chose to do so, a black window with some log actions will be displayed on screen. By any means close that window or the **dashboard** will be closed with it.

When you open the dashboard for the first time, some default/basic settings are created for use with the script.

The dashboard is formed by sections, as described below:

#### [Script Settings](./Dashboard-Script-Settings):

This page allows you to customize the general script behavior.

#### [Overlay Settings](./Dashboard-Overlay-Settings):

This page allows you to customize the displayed overlay on OBS.

#### [Manage Casters](./Dashboard-Manage-Casters):

This page allows you manage the saved casters on the script database, if there is any saved caster.

#### About:

This page displays some aditional information about the script.

<hr>

### Tips and tricks:

1. Always remember to click on those buttons:

   1. **Save Settings** on **Script settings** page to save any chages made before moving between pages
   1. **Create Backup** on **Script settings** page to create a backup of the new saved settings if you wish to keep those settings saved and allow easy settings import whenever updating the script (in case your settings happen to be overwritten)
   1. **Save Settings** on **Overlay settings** page to save any chages made before moving between pages
   1. **Create Backup** on **Overlay settings** page to create a backup of the new saved settings if you wish to keep those settings saved and allow easy settings import whenever updating the script (in case your settings happen to be overwritten)

2. After all necessary/desired changes are done to each of the pages, remember to **restart** the script on **Streamlabs chatbot** and to **refresh** the overlay added to **OBS**, before using the script.

   Restarting the script can be done in two different ways:

   1. Using the command **!shoutrst** on your **Twitch chat** or on **Console** tab on **Streamlabs Chatbot**

   2. Enabling and disabling the script on **Scripts** tab on **Streamlabs Chatbot**

3. If you try to restart the script while having the dashboard opened either by using the command **!shoutdb** or by clicking the button **Open dashboard** on **Streamlabs chatbot**, nothing will happen. The reason for this is explained [above](#opening-the-dashboard), under **Using Streamlabs Chatbot** section.
