## Manage Casters

This tab is used to **add**, **edit** or delete casters to the script database.

### Add new caster:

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

         - Bad example of message - missing space after {url}:

         ```
         Welcome {caster} which was playing {game} on {url}!
         ```

         - Good example of message - all required spaces are in place:

         ```
         My friend {caster} - (check their page on {url} ) - was last saw playing {game} on their channel!
         ```

3. **Save caster**:

   Use this to save the changes made above to the script database

4. **Discard Changes**:

   Use this to cancel the changes made above, by clearning all the fields before it's saved to the script database

<hr>

### Edit caster:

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
