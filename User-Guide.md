## [SLCB] ShoutOutClip User's Guide

### Introduction:

Usually, we streamer would like to support each other. We know that we have various ways of doing so, but the most common of them is by making quick advertisements of another channel.

This advertisement can be done in various ways, but the most common way to do it, is by created a custom command on a chabot appliction to emit a chat message related to the channel we desire to advertise.

Also, Twitch has added recently a new chat command `/shoutout <channel>` which can also be used for this purpose.

Some users make even use of external applications which would require them to connect their Twitch accounts to external services and make use of overlays to display clips of the advertised channel, but most of the times those overlays lack the power of full customization or require some external knowledge in order to do so, manualy using styling code such as **CSS**, inseject directly inside the overlay added to their streaming software.

We also need to remember that most of the times, those advertisements are not "triggered" automatically, which would require that the streamer stop what they are doing to trigger that command, write/setup hard logic on their chatbot applications to do it or even depend on a **chanell moderator** to make this advertisement happen.

#### Motivation:

After dealing with all sort of problems (either not having a **channel moderator** available to make an advertisement or having to deal with some complex logic writing on my chatbot, or lacking the power of the customization to make the advertisements to fix my brand), I decided to come out with the first version of the ShoutOut script, which was working well for my purposes.

Other streamers saw the way this worked and per request of [Gwennsday](https://twitch.tv/gwennsday) I came with an upgraded version of the script I hade made previously for persinal use.

This script allows any user to make advertisemens whitout needing to stop what they are doing, automatically, with a fully customizable overlay which will be displayed alongside a chat message AND the `/shoutout` Twitch's command.

#### What the script WILL do:

- Allow you to save specific casters, setting them custom messages for each one of them (in case you desire to provide a custom message) on a database
- Shoutout those saved casters automatically based on the saved script settings defined on the **Dashboard**
- Allow you to specify a behavior for automatic advertisement in case your channel was being raided
- Allow to you also automatically save a raider to the script database, so that saved raider will also be automatically advertised next time they show up on your stream. The automatic advertise will be triggered based on the same script settings defined on the **Dashboard**
- Allow you to customize the overlay appearance based on how it was designed and the possible sections which can be customized
- Allow you to edit a saved caster to change their curtom message, Twitch's username, enable or disable their automatic shoutout, etc.
- Display basic information of the current played clip (if desired), with the clip title and the stream category name for when the clip was created

#### What the script WON'T do:

- Allow you to select which clip will be played during an advertisement (in case you desire to play any clips from the advertised user). The clip is seletect randomly from a list of the last created clips on the last year, thanks to a external API to create this list
- Allow you to prevent clips 'repetition'. Because those clips are collected via an external API and based on the last clips created on the last 365days, there is no way to control which clip will be used for the advertisement, meaning that sometimes, the same clip can be played
- Auto update the casters database in case of a saved user changes their user name on Twitch
- Allow to customize the default messages from the overlay

<hr>

### Features:

- Bot commands to manage script and database of advertised accounts
- Better user interface (GUI) made with Python Tkinter to allow easy configuration of the script

<hr>

### Documentation Sections Overview:

All those sections can be easly accessed on the navigation bar, at the right of this page.

1. [Script Commands details](./Script-Commands)

   This section provies details on how to import and use the commands from the script.

1. [Streamlabs Chatbot interface details](./Script-Interface)

   This section provides details about the basic user interface necessary on **Streamlabs Chatbot**

1. [Dashboard interface details](./Dashboard-Interface)

   This section provides details about the Dashboard created to manage the script

1. [Adding the overlay to OBS](./OBS-Settings)

   This section provides a step-by-step guide on how to setup the script overlay on OBS.

1. [Troubleshooting](./Troubleshooting)

   This section provides a few guides for helping you on making the most of the script.

<hr>

### Special thanks to:

- **Gwennsday** for requesting this improved version of my previous script, allowing me the pleasure of completing this challenge and making this script accessible to anyone who whould like to use it
