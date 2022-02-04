I wanted to write a quick blurb about what to expect should you clone the repository at attempt to run the new client.  I will do my best to keep this up to date as development continues, so that you are never surprised as to what you are seeing.

The new client target is just called MenAmongGods, upon starting it you should see:
1. A blank screen until ALL of the graphics are loaded from the .zip file (you should see console output when this is completed).
2. Once the graphics assets are loaded, you will be greeted with a horrendous UI for selecting your character details.
> Note: Don't use your real password in the password box for now--I've made no attempts to obfuscate or otherwise encrypt it.

> The radio buttons can ALL be selected--so click carefully; the code will just select the first one it comes across that you have selected.
3. Once you hit "SUBMIT", the game screen will immediately display while the network communication details happen in the background.  **Currently, no network communication will occur (I am currently working on this part)**.

If you happen to look at the code, be gentle, I am still in the early phases of ripping things apart.  The original application was single-threaded, and just about every piece of data was global--it will take a while to break things out.