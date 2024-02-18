## About the dashboard:

### Opening the dashboard:

### Dashboard details:

Whenever the **dashboard** is opened, no matter the way you chose to do so, a black window with some log actions will be displayed on screen. By any means close that window or the **dasbhboard** will be closed with it.

When you open the dashboard for the first time, some default/basic settings are created for use with the script.

The dashboard is formed by sections, as described below:

#### Script Settings:

#### Overlay Settings:

This tab is used to provide a full customization of the overlay. There it's possible to manage the look and feel of the overlay displayed when a shout out is given to a channel/username.

##### Overlay Playground:

![Overlay playground](./images/overlay-playground.png)

Clicking this button will open the Overlay playground used to customize the general appearance of the ShoutOut overlay. There you can change all the features for the presentation of the overlay before start applying them to the rest of the GUI.

> **NOTE**:
> It's highly advisible that before playing with the overlay settings in this section that you take some time to use and understand the playground, so it will make it easy to understand what each option changes on its appearance.

##### General Settings:

![Overlay general settings](./images/overlay-general.png)

1. **Overlay font**:

   Use this to select the text styling for the overlay. Note that due to the way python and javascript detects fonts on your computer, some of the fonts you find on the playground **MAY NOT BE DISPLAYED HERE**.

   In that case, select the closest font to your style and make the adjustments suggested [here](./Troubleshooting.md#the-selected-font-is-not-displayed-correctly-on-my-overlay) to make the final result look exactaly the same as from what was previewed on the **Overlay playground**.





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

      ```python
      # Bad example of message - missing space after {url}:
      Welcome {caster} which was playing {game} on {url}!

      # Good example of message - all required spaces are in place:
      My friend {caster} - (check their page on {url} ) - was last saw playing {game} on their channel!
      ```

3. **Save caster**:

   Use this to save the changes made above to the script database

4. **Discard Changes**:

   Use this to cancel the changes made above, by clearning all the fields before it's saved to the script database

##### Edit caster:

![Edit caster section](./images/edit-caster.png)

1. **Select a caster to edit**:

   Use this option to select a saved streamer to edit its saved options on the database.

2. **Caster's Twitch username**:

   Use this option to set the new Twitch streamer handler (aka Twitch's username) on case a saved streamer has changed it's username on the platform.

3. **Caster's custom message**:

   Use this option to set a new caster message, if desired, based on the template displayed on **[Add new caster](#add-new-caster)** section.

4. **Automatic shoutout caster?**:

   Use this option to enable or disable the behavior of sensing automatic shoutout to the current caster based on the script settings (shout on join or shout on first chat message)

5. **Save changes**:

   Use this to save the changes made above to the script database

6. **Discard Changes**:

   Use this to cancel the changes made above, by clearning all the fields before it's saved to the script database

7. **Delete caster**:

   Use this to remove permanently the selected caster from the script database

#### About:

This tab is used to display some basic and aditional information about the script.