# Current TODO List

### [DONE] Elimination of multi-threaded strategy.
I thought this was a good idea at first, and slowly came to realize this just is NOT how the game was designed to work.  The network communication was original architected to gate the rendering client-side--no need to change from that.

### Completion of template editing
Currently I have some rudimentary Web APIs that are provide controlled access to the item and character templates.  A React web application interacts with this Web API in order to provide editing capability, however, currently it is missing a LOT of functionality.  You can currently only edit a small subset of the information; and some updates (such as skill modifications) don't properly reset the characters experience when tested on the server.

### Graphical improvements
While the game displays as expected for the most part, there are still several quirks to iron out:
1. [DONE] The tile selection that indicates where your mouse is hovering is a dark color vs. a lighter one
2. [DONE] Shadows still aren't tuned quite right--they are currently too dark relative to where they should be
3. [DONE] Percent health indicator font is too small (the '%' symbol merges somewhat with the number)
4. [DONE] Interaction-highlights (holding shift used to cause usable items to become highlight-able) is not working at all at the moment
5. Some text positioning isn't quite right (HP/Mana/End display in the lower left for example)
6. Client should maintain aspect ratio--otherwise the graphics look quite wonky

### Code cleanup
A lot of the code is still a direct-port of the C code the original client ran on.  This is not necessarily a bad thing, however, the original code used a lot of tricks to either save space, or reduce CPU cycles--these practices are not needed anymore and can obfuscate the real meaning behind the code.  Variable names too are often misnamed, or have no discernible meaning to them at all.


