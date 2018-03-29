As of now, [EmojiCompat](https://developer.android.com/guide/topics/ui/look-and-feel/emoji-compat.html) is supported up to [Emoji 5.0](https://emojipedia.org/emoji-5.0/).  
You can find the font at https://github.com/C1710/blobmoji/blob/master/emojicompat/NotoColorEmojiCompat.ttf

### What is EmojiCompat and how do I use it in my Android app?
[_EmojiCompat_](https://developer.android.com/guide/topics/ui/look-and-feel/emoji-compat.html) is an Android API enabling developers to include the latest emoji in their apps without having to update the whole system. It requires a modified version of the font which is very easy to generate in this case as this is just a fork of the original Noto-Emoji font which is usually used in EmojiCompat.  
Anyhow it might be a bit tricky to use a font which is not provided by the Android Support Library.  
Therefore I'm going to add a partly modified version of [`BundledEmojiCompatConfig`](https://developer.android.com/reference/android/support/text/emoji/bundled/BundledEmojiCompatConfig.html) which allows to simply specify the relative path of an emoji font asset to be included. **I am not sure if this is the best solution - I'm actually pretty sure it isn't, but at least it (kinda) works.**

### Why are not all emojis included?
You might have noticed that I started adding the first Emojis of [Emoji 11.0](https://emojipedia.org/emoji-11.0/) which has been released in early 2018. Unfortunately I haven't implemented __all__ of them which means I have to modify the Unicode files containing a list of all supported emojis which is a bit complicated.  
To avoid a full mess, I decided to move this to the [`emojicompat11`](https://github.com/C1710/blobmoji/tree/emojicompat11) branch. There you can find a slightly updated version of this file.
### How do you build the font?
That was a question I had to ask on [StackOverflow](https://stackoverflow.com/questions/46493174/custom-font-for-emojicompat) first.  
So there is a script in the Android sources which is able to create this EmojiCompat-compatible font.  
As I'm not very familiar with Git, I haven't added this as a Git-submodule yet but it should be doable.  
As for now I recommend pulling https://android.googlesource.com/platform/external/noto-fonts/ and https://android.googlesource.com/platform/external/unicode/.  
Using this is relatively simple – just replace `noto-fonts/emoji/NotoColorEmoji.ttf` with the [`NotoColorEmoji.ttf`](https://github.com/C1710/blobmoji/blob/master/fonts/NotoColorEmoji.ttf)-file provided here.  
Then you might add some entries to the files in `unicode/additions` to add some custom/new emojis (as the cat skintones for example).  
You can build it by simply running the `createfonts.py`-script. If you get any difficulties with `flatbuffers`, you might need to install this first – on Fedora you have to run `sudo dnf install flatbuffers`.