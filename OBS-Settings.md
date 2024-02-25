## Adding the overlay to OBS

This set of instruction is going to help you on adding and setting **OBS** to use the script.

### Step-by-step guide on how to add the overlay:

Adding the overlay to use with this script works as adding any overlay on it. But in order to provide a better compatiblity between the script and **OBS**, it's adivised to follow the notes below.

**NOTE: Remember that the order how the applications _Streamlabs Chatbot_ and _OBS_ are opened may affect in the final result. _ALWAYS_ open the chatbot before opening OBS, to prevent any issues with the overlay!**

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
      > **NOTE**:
      >
      > If this option is selected, be sure to set the **Clip volume** option on [Overlay settings in details](./Dashboard-Overlay-Settings) set to **100%**.
   1. The option `Refresh browser scene when scene becomes active` is checked
   1. Everything else is set as default

![OBS settings](./images/properties.png)

5. Set the volume level of the source created to your desired volume level, if you optioned to allow OBS to control the audio of the overlay source.
   1. In this case, make sure to set the volume level on the dashboard set to **100%**, before making any adjustments to the source volume level.

![Volume level](./images/volume.png)

6. Adjust the tracks settings the way you like, to make the audio from the overlay to be recorded on the channels you want, if you optioned to allow OBS to control the overlay of the source - you may need some knowledge on how tracks work on OBS if you wish make use of this advanced control.
