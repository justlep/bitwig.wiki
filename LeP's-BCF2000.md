[![][overviewImage]][overviewImage]

The script controls 8 channels at a time. Use the two **Channel Page** buttons to switch to the next/previous 8 channels.

The four encoder group buttons (upper right) determine what the two button rows left of them are controlling.

## Mode "SOLO/MUTE"
Upper buttons toggle the channel **SOLO**, lower buttons the channel **MUTE**.

In Bitwig's preferences dialog for the script, you can decide if SOLO is **exclusive** or not, i.e. soloing one channel will un-solo the others (default: non-exclusive).

## Mode "ARM/SELECT"
The upper buttons toggle the channel **ARMED**, the lower buttons select the active channel.

## Mode "VALUE TYPE" 

The upper buttons 1-6 determine what type of value is assigned to the encoders (red labels), the lower buttons do the same for the faders. Available value types are:
* **Volume** (per channel)
* **Pan** (per channel)
* **Send** (per channel)
* **Macros** (for the currently selected device)
* **Parameters** (for the currently selected device)
* **UserControls** (global)

**Buttons 7 and 8** you can switch to the previous/next value page


[Morpher Demo][morpherDemo]


[overviewImage]: https://raw.githubusercontent.com/justlep/bitwig/master/doc/Behringer%20BCF2000/img/LeP's-BCF-2000.png
[morpherDemo]: http://dl.justlep.net/morpher/