Here is an overview of the functions. Labels like **[BUTTON]** mean **SHIFT + BUTTON**.

[![][overviewImage]][overviewImage]

The script controls 8 channels at a time. The two **Channel Page** buttons switch to the next/previous channel page. **Shift+ChannelPage** switches to the next/previous device.

The four **encoder group buttons** (upper right) determine the mode of the two button rows left of them.  
(!) You can **hold** those buttons, so they will **switch back automatically** to the previously selected mode after release, e.g. if you just want to quickly unmute a channel. If you hit them shortly, the mode remains selected.

## Mode "SOLO/MUTE"
Upper buttons toggle the channel **SOLO**, lower buttons the channel **MUTE**.

You can configure whether SOLO is **exclusive** or not, i.e. soloing one channel will un-solo all others (default: non-exclusive). You can change the setting in Bitwig's preference dialog for the controller script.

## Mode "ARM/SELECT"
The upper buttons toggle the channel **ARMED**, the lower buttons set the channel active.

## Mode "VALUE TYPE" 

The **upper buttons 1-6** determine what type of value (red labels) is assigned to the encoders, the **lower buttons** do the same for the **faders**, so you can have any kind of value either on the encoders or on the faders anytime.  
[![][mainButtonsImage]][mainButtonsImage]
Available value types are:
* **Volume** (per channel)
* **Pan** (per channel)
* **Send** (per channel)
* **Macros** (for the currently selected device)
* **Parameters** (for the currently selected device)
* **UserControls** (global)

**Buttons 7 and 8** switch to the previous/next value page. They remain dark if there is no such page. 
What's controlled in the value page depends on the value type:
* **Send**: pages 1 to 6 mean SEND1 to SEND6 of the respective channel
* **Parameters**: parameter pages **Common**, **Envelope** and any **user-defined** ones for the selected device via rightclick->**Edit Panel Mappings** on a device (When enabled, popup notifications will keep you informed about the currently selected parameter page name)
* **UserControls** 6 pages of freely-assignable user controls (8 per page, 48 altogether)

## Mode "VALUE PAGE" 
**Buttons 1-6** allow directly choosing the value page while **Button 7+8** work just like in VALUE TYPE mode.

## Mute noisy faders
You can "mute" the faders temporarily by pressing **SHIFT+STOP**, so they won't follow value changes in Bitwig anymore but still send MIDI data when YOU move them. When you re-enable them, they will be positioned correctly again.

## Push+twist encoders for higher precision
Holding an encoder pushed while twisting it allows for 4 times finer value adjustments. I liked that idea in Bitwig's own BCF script by Volker Schumacher.

## Auto-reset PunchIn/PunchOut when Playback stops
By pressing the Shift+PunchOut button, you can toggle that both PunchIn and PunchOut will get turned off automatically whenever transport stops. This feature is enabled by default.

## Mode "Morpher"
My favourite feature is [explained here][morpherPageUrl].

[morpherPageUrl]: https://github.com/justlep/bitwig/wiki/LeP's-BCF2000-Morpher
[overviewImage]: https://raw.githubusercontent.com/justlep/bitwig/master/doc/Behringer%20BCF2000/img/LeP's-BCF-2000.png
[mainButtonsImage]: https://raw.githubusercontent.com/justlep/bitwig/master/doc/Behringer%20BCF2000/img/wikiOnly/main-buttons.png