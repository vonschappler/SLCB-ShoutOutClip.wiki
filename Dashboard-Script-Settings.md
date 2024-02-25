## Script Settings in details:

### General Settings:

![Script settings](./images/script-general.png)

1. **Auto shoutout saved casters?**:

   Use this option to set the script behavior for automatically advertise casters/channels added to your casters database (if checked) or not (if unchecked).

2. **Auto shoutout casters when they join the channel?**:

   Use this option to set the shoutout behavior The default behavior (unchecked) will automatically shout the saved casters as soon as they they send a message on your chat if the option above is enabled.

   Otherwise, if this option is checked the automatic shoutout will be triggered when **Streamlabs Chatbot** detects their presence on your channel.

   > **NOTE**:
   >
   > It's not advised to enable this option in two cases:
   >
   > 1. If you dont like to call out **lurkers**, because the shoutout will be **ALWAYS** triggered if automatic shoutouts are enabled; or
   > 2. If you want **instantly** advertisements to be triggered, because there is no way to defined how long it'll take for **Streamlabs Chatbot** will take to detect someone's presence and trigger the adverisement - from various tests, this can take up to 5 minutes.

3. **Message to be sent by default on shoutout**:

   Use this to enter a custom message you wish to be sent on automatic shoutouts in case no custom message is set up on [Manage Casters](./Dashboard-Manage-Casters).

   The message follows the listed defaults:

   1. **{caster}** MUST be included on the message - this will be replaced on the message sent on chat by the caster shouted
   1. **{game}** MUST be included on the message - this will be replaced on the message sent on chat by the last game played by the caster shouted
   1. **{url}** MUST be included on the message - this will be replaced on the message sent on chat by the caster's Twitch profile url.
   1. Always add spaces **BEFORE** and **AFTER** each of those parameters for safety, preventing any possible misleading information.

      - Bad example of message - missing space after {url}:

      ```
       Welcome {caster} which was playing {game} on {url}!
      ```

      - Good example of message - all required spaces are in place:

      ```
       My friend {caster} was playing the awesome {game} ! Why not show some love and give them a follow so we can join the fun on {url} as weel!
      ```

4. **Shoutout message method**:

   Use this option to set the chat behavior of the advertisement:

   1. **Announcement (/announce)** will send the message as an annoucement to your chat.
   1. **Action (/me)** will send the message as an action to your chat.
   1. **Chat** will send the message as a normal chat message.

> **NOTE**:
>
> For more information about how **/announce** and **/me** works on Twitch, check [this page](https://help.twitch.tv/s/article/chat-commands).

<hr>

### Raider Settings:

![Raider Settings](./images/script-raider.png)

1. **Send shoutout on chat when raided?**:

   Use this option to select of the script will advertise the last person to raid your channel.

2. **Minimum viewer to trigger shoutout on raids**:

   Use this option to set the minimum amount of viewers which need to raid your channel with the person - This parameter should NEVER be set to 0.

3. **Message to be sent on raider shoutouts:**:

   Use this to enter a custom message you wish to be sent on chat when raided.

   The message follows the listed defaults:

   1. **{caster}** MUST be included on the message - this will be replaced on the message sent on chat by the caster shouted
   1. **{game}** MUST be included on the message - this will be replaced on the message sent on chat by the last game played by the caster shouted
   1. **{url}** MUST be included on the message - this will be replaced on the message sent on chat by the caster's Twitch profile url.
   1. Always add spaces **BEFORE** and **AFTER** each of those parameters for safety, preventing any possible misleading information.

      - Bad example of message - missing space after {url}:

      ```
      Welcome {caster} which was playing {game} on {url}!
      ```

      - Good example of message - all required spaces are in place:

      ```
      My friend {caster} just raided us! Time to show some love to them on {url} where they can see playing {game} !
      ```


4. **Save raider to the casters database if not already saved?**:

   Use this option if you want to add the raider to your casters database using the custom message defined on "**Message to be sent by default on shoutout:**" option and enable custom shoutouts to be triggered next time they show up on your streams (whitout raiding).

<hr>

### Logs Controller:

![Logs controller](./images/script-logs.png)

1. **Open dashboard logs folder**:

   Use this option to open the folder with all **DASHBOARD** logs - this is used for checking the saved logs and for support purpose, when a log is requested.

2. **Delete dashboard logs**:

   Use this option to clear the **DASHBOARD** logs folder by deleting all saved logs. Depending on how frequenly you open your dashboard, it's advised to click this button at least once in a month.

3. **Open script logs folder**:

   Use this option to open the folder with all **SCRIPT** logs - this is used for checking the saved logs and for support purpose, when a log is requested.

4. **Delete script logs**:

   Use this option to clear the **SCRIPT** logs folder by deleting all saved logs from this folder. Depending on how frequenly you stream using **Streamlabs Chatbot** as your bot application, it's advised to click this button at least once in a month.

5. **Delete all logs files**:

   Use this option to clear the **ALL** logs folder by deleting all saved logs from both dashboard and script folders at once.

> **NOTE**:
>
> DO NOT DELETE ANY LOGS IN CASE YOU FIND ANY BUGS ON THE SCRIPT WHILE USING IT. THOSE LOGS WILL HELP THE DEVELOPER IN CHECKING FOR ANY ISSUES MAKING EASY TO REPRODUCE AND FIX THEM.

<hr>

### Page buttons:

1. **Restore backup**:

   Use this button to restore the last saved backup for the overlay settings if you have created a backup previously.

2. **Create backup**:

   Use this button to created a backup of the last saved settings. If this button is pressed without saving any changes, it'll create a backup of the default settings provided with the script.

3. **Save settings**:

   Use this button to save the changes made on this page.
