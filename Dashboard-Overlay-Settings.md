## Overlay Settings in details:

### Overlay Playground:

![Overlay playground](./images/overlay-playground.png)

Clicking this button will open a HTML page known as the **Overlay playground**.

This page has the sole purpose to help the user to customize the general appearance of the **ShoutOut** overlay, so they can understand each configuration which can be applied to the overlay, as well as previewing it, before setting the values added there to the dashboard.

There it's possible to change all the features/values for the presentation of the overlay before start applying them to the rest of the GUI.

> **NOTE**:
> It's highly advisible that before playing with the overlay settings in this section that you take some time to use and understand the playground, so it will make it easy to understand what each option changes on its appearance.

<hr>

### General Settings:

![Overlay general settings](./images/overlay-general.png)

1. **Overlay font**:

   Use this to select the text styling for the overlay. Note that due to the way python and javascript detects fonts on your computer, some of the fonts you find on the playground **MAY NOT BE DISPLAYED HERE**.

   In that case, select the closest font to your style and make the adjustments suggested [here](./Troubleshooting/#the-selected-font-is-not-displayed-correctly-on-my-overlay) to make the final result look exactaly the same as from what was previewed on the **Overlay playground**.

2. **Animation style**:

   Use this to set the desired animation style from wich the overlay will show up on the screen.

3. **Clip volume**:

   Use this option to set the base overlay volume for the clips. Just be sure to check the aditional information provided on [Adding the overlay to OBS](./OBS-Settings) in case you desire OBS to control the overlay volume instead of controlling it via the overlay.

4. **Display clip video with shoutout?**:

   Use this option to hide both the clip and clip information from the ShoutOut overlay for automatic ShoutOuts.

5. **Display clip information when the clip is displayed on shoutouts?**:

   Use this option to hide ONLY the clip information if the option above is enabled.

<hr>

### Overlay visual style settings:

![Overlay Visual Settings](./images/overlay-settings.png)

1. **Top text color**:

   Use this option to set the text color from the top section of the overlay.

2. **Top back color**:

   Use this option to set the background color from the top section of the overlay.

3. **Bottom text color**:

   Use this option to set the text color from the bottom section of the overlay.

4. **Bottom back color**:

   Use this option to set the background color from the bottom section of the overlay.

5. **Images back color**:

   Use this option to set the background color from the images (adversied channel profile and last game image) displayed with the overlay.

> **The options bellow will have effect on the overlay ONLY if the clip and/or clip information are displayed with the overlay, reason they are separated on the dashboard from the other overlay visual settings with the teal line!**

6. **Display border around clip?**:

   Use this option to select if a border will be displayed around the clip.

7. **Information divider color**:

   Use this option to select the color of the thin line which divides the clip video from the clip information.

8. **Information text color**:

   Use this option to set the text color from the clip information section of the overlay.

9. **Information back color**:

   Use this option to set the background color from the clip information section of the overlay.

> **NOTES**:
>
> 1. **back color** in this page stands for **background color**. It was optioned to shorthand this word so everything could fit nicely on this dashboard.
> 2. Any color value can either be copied from the overlay playground, written manually as seen on the overlay playground or set using the buttons **Select text color...** or **Select back color...**.

<hr>

### Page buttons:

1. **Restore backup**:

   Use this button to restore the last saved backup for the overlay settings if you have created a backup previously.

2. **Create backup**:

   Use this button to created a backup of the last saved settings. If this button is pressed without saving any changes, it'll create a backup of the default settings provided with the script.

3. **Save settings**:

   Use this button to save the changes made on this page.
