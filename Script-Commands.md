## Script Commands details

This script was written with a set of commands that allow easy control of some features of it. The commands are inside the script folder in the file `ShoutOutClip_Commands.abcomg`, which is the file that needs to be imported to the Commands tab inside Streamlabs Chabot.

### Importing the commands:

The commands can be easily imported using the import function in the tabs command. You can either follow the Streamlabs Chabot documentation to learn how to import commands or you can following the steps below.

1. Open the Streamlabs Chatbot Commands tab

![Commands tab](./images/commands-tab.png)

2. Click on the button `Import` ('door' icon)

![Commands import](./images/commands-import.png)

3. Search for the file `ShoutOutClip_Commands.abcomg` inside the script folder, selecting it then clicking on the button `Open`

![Command file selected](./images/commands-file.png)

4. If a pop-up window similar to the one below is shown up, just click on `Yes`

![Command import confirmation](./images/import-confirm.png)

5. Test the commands and script by typing `!shoutdb` on the bot chat console. IF everything is working as intended, the script dashboard will open.

<hr>

### Commands details:

The commands are listed in alphabetic order:

1. **!shout**

   <details>

   **Syntax**: `!shout <channel>`

   **Function**: Triggers manually a shoutout if desired to a specific channel specified by `<channel>`

   **Usage**: Moderator and above

   **Cooldown**: None

   **User cooldown**: None

   **Example of usage**: `!shout von_schappler`

   </details>

2. **!shout_wc**

   <details>

   **Syntax**: `!shout_wc <channel>`

   **Function**: Triggers manually a shoutout if desired to a specific channel specified by `<channel>`, while not displaying a clip of the advertised channel

   **Usage**: Moderator and above

   **Cooldown**: None

   **User cooldown**: None

   **Example of usage**: `!shout_wc von_schappler`

   </details>

3. !shoutdb

   <details>

   **Syntax**: `!shoutdb`

   **Function**: Opens the script dashboard within Streamlabs Chatbot.

   **Usage**: Caster

   **Cooldown**: None

   **User cooldown**: None

   **Example of usage**: `!shoutdb`

   </details>

4. !shoutrst

    <details>

   **Syntax**: `!shoutrst`

   **Function**: Reloads the script and refresh the database with the last saved information on it

   **Usage**: Caster

   **Cooldown**: None

   **User cooldown**: None

   **Example of usage**: `!shoutrst`

    </details>

5. !shouttest

   <details>

   **Syntax**: `!shouttest`

   **Function**: Allows a quick test of the settings defined on the Dashboard, while displaying the overlay if it's properly set up on OBS.

   **Usage**: Caster

   **Cooldown**: None

   **User cooldown**: None

   **Example of usage**: `!shouttest`

   </details>
