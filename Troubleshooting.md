**How do I update the Legendary flatpak?**

You need to click on install dependencies again in About>Dependencies



**__Experiencing login issues? Here's what to do:__**

Occasionally, Legendary encounters problems logging in, especially with alternative login methods like Xbox. To resolve this, switch to desktop mode, open Steam in Big Picture mode, and attempt to log in. Once logged in, remember to switch back to game mode.



**__When I try to login it says: *Unable to complete login* wha to I do?__**

This is a Legendary issue that I have not been able to nail down yet, but here is a work around for the meantime.

Switch to desktop mode, open konsole and paste this command:

```bash
flatpak run com.github.derrod.legendary auth --disable-webview
```

It should open the web browser and you should be able to login. You will get a code that you will need to copy and paste back into konsole and push enter.