# Epic Games

## How do I update the Legendary flatpak?
<details>
<summary>You need to click on install dependencies again in About>Dependencies</summary>
</details>

## Experiencing login issues? Here's what to do:
<details>
<summary>Occasionally, Legendary encounters problems logging in, especially with alternative login methods like Xbox. To resolve this, switch to desktop mode, open Steam in Big Picture mode, and attempt to log in. Once logged in, remember to switch back to game mode.</summary>
</details>

## When I try to login it says: *Unable to complete login* what do I do?
<details>
<summary>?

![Epic error ](https://github.com/ebenbruyns/junkstore/assets/167272578/95cace47-9182-456e-a682-45465440184a)

This is a Legendary issue that I have not been able to nail down yet, but here is a work around for the meantime.

Switch to desktop mode, open konsole and paste this command:

```bash
flatpak run com.github.derrod.legendary auth --disable-webview
```

It should open the web browser and you should be able to login. You will get a code that you will need to copy and paste back into konsole and push enter.</summary>
</details>
<details>
<summary>My game works on *Heroic* or *Lutris* but not on Junk-Store.</summary>
Games can be made to work on Junk-Store if they currently work in Heroic or Lutris. It is just a matter of finding the right tweaks to get them working. If a game you are wanting to play isn't working in Junk-Store try the latest version of ProtonGE. 

If that doesn't solve the issue, join the discord server and someone will help you there; just be patient as we are not always available.
</details>
<details>
<summary>If you don't have ProtonGE and don't know how to install it:</summary>
We suggest you install the *Wine Cellar* from the decky store.
</details>
<details>
<summary>Have you changed your password?</summary>
If you have changed your password you and are having issues, you will need to reboot your Steam Deck.
</details>
<details>
<summary>Games in Epic won't download?</summary>
If you are getting this error:

**[cli] CRITICAL: installation cannot proceed, exiting.**

Then it means you are out of disk space. This error message will be updated soon to reflect what the actual problem is; it was discovered after the code freeze for v1.0 roll-out.
</details>
<details>
<summary>Do I have to keep Junk-Store open while downloading games from Epic?</summary>
Yes, you need to keep it open as there is no download queue built in. if you go out it, it will behave unexpectedly.
</details>
<details>
<summary>I am able to launch games from Epic, but the controllers don't work.</summary>
If you are having this issue try these things as one of them will hopefully be the fix you were needing:
* try restarting the deck and see if that works as this is an odd issue and shouldn't be affecting controller support settings.
* another thing to check is Steam Input as maybe some settings are messing with things.
* try after you've done the above is to open the quick access menu and close it. because the controls don't always seem to be activated properly. and for some reason this seems to jog it.
* try changing the Proton version; ProtonGE is always a good option

If these don't fix the issue jump in the #🎮│epic-support channel in the discord server to troubleshoot further.
</details>
<details>
<summary>I can't install to my SD card, what do I do?</summary>
If you installed Junk-Store from the testing store originally, you will need to install the dependencies from the 'About Menu' in Junk-Store again. There was a permissions issue in the Legendary flatpak.
</details>
<details>
<summary>I can't move my mouse down to verify captcha on Epic Login, what can I do?</summary>
You can try the following to get past this step:
* If you have a keyboard attached to your Deck you can use the tab key to get to the Verify button as well
* While in game mode you can edit the resolution to allow your curser to move farther down while logging in.

  * Epic Games Login
  * Properties
  * Shortcut
  * Game Resolution: 3840x2160

* You can also try this - paste this command in konsole:

```bash
flatpak run com.github.derrod.legendary auth --disable-webview
```
</details>
<details>
<summary>Why does nothing seem to be happening when I try to install dependencies?</summary>
Firstly, please be patient! Other users who have reported the same issue have come back to say it works after taking a break and trying again later. 
This is not a plugin issue, it's something beyond our control. We are speculating that it could be an automatic ddos protection measure that's kicking in because of sudden surge in traffic - or people repeatedly retrying too quickly.
</details>
<details>
<summary>How can I change the langauge for games to something other than English?</summary>
At the moment there is no built in support for languages in Junk Store, however, Legendary does support this on the cli. If you comfortable on the cli you should be able to do this.
</details>
<details>
<summary>Shortcuts aren't appearing?</summary>
Firstly, try rebooting as this may solve the issue. If not post in the 'plugin-support' forum in discord.
</details>
<details>
<summary>The controller doesn't work for my game?</summary>
Firstly, if you haven't already download ProtonGE and try that.
If that doesn't solve it then you will have to do some research to see if others have found a solution. Unfortunately, if we don't have a game in our library we cannot test to work out tweaks. We don't have the resources nor finances to purchase and test all games for you.
</details>
<details>
<summary>There is a mismatch in my game library between Junk Store and EGS.</summary>
You could try and run this in the konsole:
``` bash
flatpak run com.github.derrod.legendary list --force-refresh
```
If this doesn't list the games then it the missing games require a third party, which means they are not supported in Junk Store yet.
</details>
<details>
<summary>My game wont' download, I'm getting a CRITICAL error...</summary>
If you are getting this error: 
***CRITICAL: installation cannot proceed, exiting***
Then you are out of disk space and need to clear some up, or save it to a different location.
</details>
<details>
<summary>When I launch a game I get sent to a steam page it starts trying to download something, it never gets passed 0%. Any ideas?</summary>
This is a confirmed as a Steam problem, maybe related to the new Proton 9 runtime.  Go to the properties for that game and change to any other Proton version and it should work.
</details>
<details>
<summary>When I launch a game I get sent to a steam page it starts trying to download something, it never gets passed 0%. Any ideas?</summary>
This is a confirmed as a Steam problem, maybe related to the new Proton 9 runtime.  Go to the properties for that game and change to any other Proton version and it should work.
</details>
<details>
<summary>Can't find games in non-Steam tab.</summary>
Check your settings and make sure the game short-cut is not hidden. After doing this you may need to reboot for it to take effect.
</details>
<details>
<summary>Is there a way I can change the fps?</summary>
Try this:
 * Go to Junk Store via decky plugin, then go to your game of choice. 
 * Click the gear button and select Proton config. 
 * Go right to bottom and try changing the frame rate there.
</details>
