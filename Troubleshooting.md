# Epic Games

## How do I update the Legendary flatpak?
You need to click on install dependencies again in About>Dependencies
#
## Experiencing login issues? Here's what to do:
Occasionally, Legendary encounters problems logging in, especially with alternative login methods like Xbox. To resolve this, switch to desktop mode, open Steam in Big Picture mode, and attempt to log in. Once logged in, remember to switch back to game mode.
#
## When I try to login it says: *Unable to complete login* what do I do?
![epic login error](https://github.com/ebenbruyns/junkstore/assets/167272578/77a55ed1-456f-4186-b0e5-5fb4f6b40ede)

This is a Legendary issue that I have not been able to nail down yet, but here is a work around for the meantime.

Switch to desktop mode, open konsole and paste this command:

```bash
flatpak run com.github.derrod.legendary auth --disable-webview
```

It should open the web browser and you should be able to login. You will get a code that you will need to copy and paste back into konsole and push enter.
#
## My game works on *Heroic* or *Lutris* but not on Junk-Store. 
Games can be made to work on Junk-Store if they currently work in Heroic or Lutris. It is just a matter of finding the right tweaks to get them working. If a game you are wanting to play isn't working in Junk-Store try the latest version of ProtonGE. 

If that doesn't solve the issue, join the discord server and someone will help you there; just be patient as we are not always available.
#
## If you don't have ProtonGE and don't know how to install it:
We suggest you install the *Wine Cellar* from the decky store.
#
## Have you changed your password?
If you have changed your password you and are having issues, you will need to reboot your Steam Deck.
#
