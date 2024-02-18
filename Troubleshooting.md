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
