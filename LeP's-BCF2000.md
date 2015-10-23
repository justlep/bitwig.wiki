Here is an overview of the script. Labels like **[BUTTON]** mean **SHIFT + BUTTON**.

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

The upper **buttons 1-6** determine what type of value is assigned to the encoders (red labels), the lower buttons do the same for the faders, so you can have any kind of value either on the encoders or on the faders anytime.  
Available value types are:
* **Volume** (per channel)
* **Pan** (per channel)
* **Send** (per channel)
* **Macros** (for the currently selected device)
* **Parameters** (for the currently selected device)
* **UserControls** (global)

**Buttons 7 and 8** switch to the prev/next value page. These buttons remain dark if there is no such page.  
What is being switched depends on the value type:
* **Send**: page buttons switch SEND1 ... SEND6
* **Parameters**: page buttons switch between the paramter pages **Common**, **Envelope** and any **user-created** ones. 
* **UserControls** page buttons switch between 6 pages of freely-assignable user controls (8 per page).

[Morpher Demo][morpherDemo]


[overviewImage]: https://raw.githubusercontent.com/justlep/bitwig/master/doc/Behringer%20BCF2000/img/LeP's-BCF-2000.png
[morpherDemo]: http://dl.justlep.net/morpher/