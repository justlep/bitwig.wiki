The snapshot Morpher is a concept I'd love to see implemented as a Bitwig device someday. The idea is following:

1. The upper encoders are controlling whatever values, e.g. the script's usercontrols. You assign those usercontrols to some synthesizer's parameters. 
2. You like the sound and make a snapshot of the current status of all usercontrols. 
3. You twist the encoders (in all theirs pages) till the next nice sound, and you make a second snapshot of that and so forth.  
4. Next, you define one of the saved snapshots to become your **"reference"**. 
5. You use the faders to "mix" the values of the other snapshots into the reference snapshot. I.e., depending on the number of synth parameters you have mapped, you morph one sound into another, not by mixing their audio but by mixing their parameters. 

You can try a little [Morpher Demo here][morpherDemoUrl].

The Morpher of my script works for any value type that is currently selected for the encoders. 

[![][overviewImage]][overviewImage]

1. Use the **Morpher** button to enable the morpher. 
   The lower buttons now represent 8 slots for snapshots (buttons light red if they contain a snapshot).  
   The faders control how much of the respective snapshot is getting mixed into the selected reference.
2. You can save a snapshot by pressing **SHIFT + one of the lower buttons**.
3. Clicking one of the lower buttons sets that snapshot as the new reference (and loads its values)
4. You can now use the faders to mix the other snapshots into the reference.
   Fader all up meaning that snapshot will completely override the reference values. (try the demo if this is not clear)

If the current value type for the encoders is **Volume**, **Pan** or **Send**, only the values of the currently controlled 8 channels will be morphed.

If the current value type for the encoders is **Parameter**, only three parameter pages will be morphed: **Common**, **Envelope** and the **currently selected user-defined** page. (Implementation of parameter pages is very sub-optimal in Bitwig's Controller API :(. As of Bitwig 1.3 it doesn't work reliably for VST devices also).

That's it. Give it a try :)

[morpherDemoUrl]: http://dl.justlep.net/morpher/
[overviewImage]: https://raw.githubusercontent.com/justlep/bitwig/master/doc/Behringer%20BCF2000/img/LeP's-BCF-2000.png