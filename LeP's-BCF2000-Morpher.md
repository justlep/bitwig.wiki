The Snapshot Morpher is a concept I'd love to see implemented as a Bitwig device someday. It's inspired by the [Sound Morph feature of Microtonic][microtonicMorphVidUrl] except for that you can morph not only between two but **8** snapshots, and not only for one device's parameters. 
The idea is following:

1. The upper encoders are controlling some value type, e.g. usercontrols. In Bitwig, you map those usercontrols to a couple of parameters of some Synth or FX. 
2. You like the sound and make a snapshot of the current status of all usercontrols. 
3. You twist the encoders (across all theirs pages) till the next nice sound, and you make a second snapshot  and so forth.  
4. Next, you choose one of the saved snapshots to become your **"reference"**. 
5. You use the faders to "mix" the values of the other snapshots into the reference snapshot. I.e., depending on the number of synth parameters you have mapped, you morph one sound into another, not by mixing their audio but by mixing their parameters. 

You can try a little [Morpher Demo here][morpherDemoUrl].

The Morpher of my script works for any value type that is currently selected for the encoders. 

## How to use Morpher with the BCF2000 Controller Script

[![][overviewImage]][overviewImage]

1. Use the **Morpher** button to enable the morpher. 
   The lower buttons now represent 8 slots for snapshots (buttons light red if they contain a snapshot).  
   The faders control how much of the respective snapshot is getting mixed into the selected reference.
2. You can save a snapshot by pressing **SHIFT + one of the lower buttons**.
3. Clicking one of the lower buttons (without SHIFT) sets that snapshot as the new reference (and loads its values into the encoders). The Fader of the reference snapshot will lift a little for better orientation while all other faders move fully down.
4. You can now use the faders to mix the other snapshots into the reference.
   A single fader all up meaning that snapshot will completely override the reference values (It gets clearer if you tried the [demo][morpherDemoUrl] before). However, you can mix as many snapshots as you like.

#### Remarks for the different value types on the encoders:
If the current value type for the encoders is...
* **Volume**, **Pan** or **Send**: only the 8 channels of the current channel page will be effected
  (in case of Send, **all** Sends (Send1-Send6) of each of the 8 channels is morphed)
* **Macro**: The 8 macros values of the currently selected device will be morphed. Morphable snapshots are saved and recalled per device, so switching devices while Morpher is possible, and 8 snapshot can be saved for any device type.
* **Parameter**: parameters of **all** pages of the currently selected device will be morphed simultaneously, i.e. the fixed pages **Common** + **Envelope** as well as the **user-defined** ones. Morphable snapshots are saved and recalled per device.
* **UserControl**: Morpher will morph all 48 UserControl values. That way, if you mapped 24 of them to one device and the other 24 to some other device, by moving the morph faders you will change **both** devices' sound simultaneously.

#### No persistence
* For each value type (Volumes, Pans, Sends, Macros, Params, UserControls), up to 8 snapshots can be defined. However, Morpher's snapshots exist **only for the current Bitwig session**. There is no way to save them for next day.


That's it. Hope you like it :)

[morpherDemoUrl]: http://dl.justlep.net/morpher/
[overviewImage]: https://raw.githubusercontent.com/justlep/bitwig/master/doc/Behringer%20BCF2000/img/LeP's-BCF-2000.png
[microtonicMorphVidUrl]: https://www.youtube.com/watch?v=dAg8lUXbls4&feature=youtu.be&t=364