### Disclaimer: I take **no** liability for the correctness of these instructions. It might be possible that you break things, so please make sure, everything is backed up correctly.
## Android
As of now (Android Q), changing a system font requires either root, a custom recovery or a device with support for custom fonts (like Samsung devices for example, although I'm not too sure about _emoji_ fonts).  
### ~~Magisk~~ ([deprecated, the mentioned alternative is also not available anymore](https://github.com/C1710/blobmoji/pull/25#issuecomment-747126534))
~~If you got a rooted device, the easiest method would be to use [Magisk](https://forum.xda-developers.com/apps/magisk/official-magisk-v7-universal-systemless-t3473445) by installing [this](https://github.com/Magisk-Modules-Repo/magisk-blobmoji).
The module is available in the Download section of the Magisk Manager.  
_Thanks to [`@Madis0`](https://github.com/Madis0) for this suggestion! 😄_  
_(Please note that this is some third party stuff. I don't have experiences with neither Magisk nor this module)_~~
### Manual
If you don't use Magisk (like myself) or if you only have a a Custom Recovery like TWRP which lets you alter files in the `/system` directories, you can exchange the font manually.
#### First of all: This is not a really safe method as many things can break. It might be possible that your device crashes if you try to look at an emoji before rebooting. Moving from outside the Android OS is preferred
0. Download [`NotoColorEmoji.ttf`](https://github.com/C1710/blobmoji/blob/master/fonts/NotoColorEmoji.ttf) somewhere on your device where you can access it later
1. Mount `/system` as read-write (aka make sure you can copy files to it)
2. Copy the font into the `/system/fonts` directory. But please be aware that this overwrites the orginal file
3. Reboot your device.
4. Be happy!
### EmojiCompat
This method is not system-wide and you can only use it if you are either the developer of an app or if you are able to modify the source code accordingly, but there's a [guide](https://github.com/C1710/blobmoji/wiki/EmojiCompat-support) on how to use this font in conjunction with the EmojiCompat library.
#### There's currently an [issue](https://github.com/C1710/blobmoji/issues/24) on certain devices. This is most possibly because of priority issues. A fix is planned.  
### Devices supporting rootless font changing
I don't own such a device. I recommend Googling your device's name and `change emoji font` or something like this 🤷‍♀️.
## Linux
1. [Download the font](https://github.com/C1710/blobmoji/raw/master/fonts/NotoColorEmoji.ttf) (Arch users: [noto-fonts-emoji-blob](https://aur.archlinux.org/packages/noto-fonts-emoji-blob))
2. [Follow a short installation guide](https://victor.kropp.name/blog/emoji-on-linux/).
3. Replace all the references of `Noto Color Emoji` by `Blobmoji`.
4. Restart any emoji-using apps and enjoy!
## Windows
I _plan_ to add support for Microsoft's [`CPAL/COLR`](https://docs.microsoft.com/en-us/typography/opentype/spec/cpal) format, but I couldn't get it to work yet (I'm planning to use [Mozilla's open-source project](https://github.com/mozilla/twemoji-colr) to build it).  
Windows 10 seems to support this type of color fonts too, but I did not manage to install it yet. 