# Epic Games

## How do I update the Legendary flatpak?

You need to click on install dependencies again in About>Dependencies




## Experiencing login issues? Here's what to do:

Occasionally, Legendary encounters problems logging in, especially with alternative login methods like Xbox. To resolve this, switch to desktop mode, open Steam in Big Picture mode, and attempt to log in. Once logged in, remember to switch back to game mode.




## When I try to login it says: *Unable to complete login* what do I do?
![epic login error](https://github.com/ebenbruyns/junkstore/assets/167272578/77a55ed1-456f-4186-b0e5-5fb4f6b40ede)

This is a Legendary issue that I have not been able to nail down yet, but here is a work around for the meantime.

Switch to desktop mode, open konsole and paste this command:

```bash
flatpak run com.github.derrod.legendary auth --disable-webview
```

It should open the web browser and you should be able to login. You will get a code that you will need to copy and paste back into konsole and push enter.



