One problem the original Noto Emoji set had was that there were certain emojis that differed largely in terms of style and interpretation from other platforms. That's not an issue exclusive to Noto Emoji as you can see [here](https://blog.emojipedia.org/2018-the-year-of-emoji-convergence/) but it still remains an issue which prevents developers (take [Telegram](https://github.com/DrKLO/Telegram) as an example. Instead of using the system's default emoji font, the default app embeds another emoji font to ensure cross platform interpretability).  
Because of this fact, the emojis modified from the original ones are mostly made to ensure that they csrry the same _expressions_ as the emojis of other vendors do.  
Sadly that's not always easy as there are many different emoji vendors which makes it difficult to find a good consensus - take the [(water-)pistol emoji](https://emojipedia.org/pistol/) ([🔫](https://github.com/C1710/blobmoji/blob/master/svg/emoji_u1f52b.svg)) as an example.  
While the official specification states that it should look like a regular pistol, some major vendors decided to exchange it for toy pistols (I actually like it as it promotes non-violence and is more kids-friendly).
Therefore I decided to introduce a custom compatibility layer to address the fact that some emojis differ greatly between different platforms and vendors.
(There's an article [on Emojipedia](https://blog.emojipedia.org/apple-and-the-gun-emoji/) about the pistol emoji)  
![water pistol](https://github.com/C1710/blobmoji/blob/master/svg/emoji_u1f52b_200d_2063.svg) ![regular pistol](https://github.com/C1710/blobmoji/blob/master/svg/emoji_u1f52b.svg)
### How it works
With the introduction of ZWJ sequences, there are literally infinite options for custom emojis.  
Based on this all compatibility styled emojis (e.g. the [water gun emoji](https://github.com/C1710/blobmoji/blob/master/svg/emoji_u1f52b_200d_2063.svg)) are made out of a simple ZWJ-sequence:  
 > `<Emoji Codepoint> + U+200D + U+2063 + U+FE0F`.

The first character is the regular emoji - 🔫 for example.  
The second character is the Zero Width Joiner used to compose custom emojis.  
The third one is the "Invisible Comma" - a character used to structure formulars (or so) without actually _showing_ the comma (as far as I understand). I decided to use this character because it won't be visible when this emoji font is not present.  
The fourth and last character is just there to indicate that the ZWJ-sequence in front of it is supposed to be displayed as an emoji.

### What if I use another emoji font? Will there be white boxes?
There will be probably _no_ white boxes as all three characters after the emoji itself are invisible characters and should be "displayed" when there is not a single character representing them.  
However I cannot guarantee that there won't be issues.

### Possible use cases
The use case I designed this for was an SMS messaging app where you're supposed to be able to choose whether you want to use the regular 1 character emojis or whether you want to add this extra information on how it is supposed to be styled like (if possible).  
Other use cases are basically every app/system/whatever where automatic and live text replacement is possible to provide a default style for emojis shown inside this app/system/whatever.