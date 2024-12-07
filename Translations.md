## Want to translate?
To translate the hud, all you need to do is find the appropriate language file in [`..\budhud\resource`](https://github.com/rbjaxter/budhud/tree/master/resource) and then replace the English words on the right side of the file with the appropriate translation.

Alternatively, if you're familiar with Git, you can also fork the hud and then make a pull request containing your chat_ file changes.

Here are some important notes:
- In your word editor, make sure "Encoding" is set to UCS-2 LE BOM (Little Endian) (or UTF-16 if not available)
- When translating, do not change the `bh_` entries on the left side of the file
- Do not worry about any lines that have `//` before them (these are just comments for my reference)
- Follow the capitalization used where possible
- Be sure to keep the (&) values while translating. 
    - Any key following an `&` will be used as a "hotkey" that can be used to navigate the hud more quickly

Note: Any changes to a chat_ file require a game restart to take effect

## Languages
Here is a list of the languages available in budhud, showing those that have and have not been translated.
- [x] Brazilian (Brazilian Portuguese) - _Translated by powah_
- [ ] Bulgarian
- [ ] Czech
- [ ] Danish
- [ ] Dutch
- [x] English
- [x] Finnish - _Translated by [Eerorri](https://github.com/Eerorri)_
- [x] French - _Translated by ly_dee_
- [x] German - _Translated by donuttt_
- [ ] Greek
- [ ] Hungarian
- [x] Italian - _Translated by [Hypnotize](https://github.com/Hypnootize)_
- [x] Japanese - _Translated by [hibibibi](https://github.com/hibibibi22)_
- [ ] Korean
- [x] Norwegian - _Translated by [TheWisehobgoblin](https://github.com/thewisehobgoblin)_
- [x] Polish - _Translated by [Poruś (GitesHubisz)](https://github.com/GitesHubisz)_
- [ ] Portuguese
- [x] Romanian - _Translated by Dr4kecl_
- [x] Russian - _Translated by [CriticalFlaw](https://github.com/CriticalFlaw)_
- [x] Simplified Chinese - _Translated by [Hoto_Cocoa](https://github.com/HotoCocoaco)_
- [x] Spanish - _Translated by flower_
- [ ] Swedish
- [x] Traditional Chinese - _Translated by Ultra Violet Amethyst 紫微星宿, sneak spy_
- [ ] Thai
- [x] Turkish - _Translated by [BerkayUnlu](https://github.com/BerkayUnlu)_
- [x] Ukrainian - _Translated by [kadabusha](https://github.com/kadabusha)_

_If you translated a file and are not properly credited here or want your link changed/added, let me know!_

## In-game Chat Color Coding
The below information can be ignored, and is for Whisker's reference.
- `` = 0x01 (SOH) - Use normal color from this point forward
- `` = 0x02 (STX) - Use team color up to the end of the player name.  This only works at the start of the string, and precludes using the other control characters.
- `` = 0x03 (ETX) - Use team color from this point forward
- `` = 0x04 (EOT) - Use location color from this point forward
- `` = 0x05 (ENQ) - Use achievement color from this point forward
- `` = 0x07 (SOH) - Use HEX color code

### Multi-colored text (discovered by Nitreux)
- `` (BEL), `` (ETX), ``(SOH)

For example:
Use team colored text (ETX) for name, followed by the HEX of red, blue, and green
![image](https://github.com/user-attachments/assets/5fe67a32-19de-41f5-8f5f-d10a475dff93)
![image](https://github.com/user-attachments/assets/7ca0a2f1-44f4-4c9c-99f5-2c9d9a181f52)
