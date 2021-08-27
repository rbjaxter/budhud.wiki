## Want to translate?
To translate the hud, all one needs to do is find the appropriate language file in [`..\budhud\resource`](https://github.com/rbjaxter/budhud/tree/master/resource) and then replace the English words on the right side of the file with the appropriate translation. The only thing to make note of when translating is to match capitalization when possible.
- In your Notepad, "Encoding" must be UCS-2 LE BOM (Little Endian) or UTF-16
- When translating, do not change the `bh_` entries on the left (you also do not need to worry about any lines that have `//` before them)
- Follow the capitalization used where possible
- Be sure to keep the (&) values while translating. 
    - Any key following an `&` will be used as a "quick key" that can be used to navigate the hud easier

Note: Any changes to a chat_ file require a game restart to take effect

## Languages
Here is a list of the languages available in budhud, showing those that have and have not been translated.
- [ ] Arabic
- [ ] Brazilian (Brazilian Portuguese)
- [ ] Bulgarian
- [ ] Czech
- [ ] Danish
- [ ] Dutch
- [x] English
- [ ] Finnish
- [x] French - _Translated by ly_dee_
- [x] German - _Translated by donuttt_
- [ ] Greek
- [ ] Hebrew
- [ ] Hungarian
- [x] Italian - _Translated by Hypnotize_
- [ ] Japanese
- [ ] Korean
- [ ] Koreana
- [ ] Latvian
- [ ] Lithuanian
- [ ] Norwegian
- [ ] Pirate
- [ ] Polish
- [x] Portuguese - _Translated by powah_
- [ ] Romanian
- [x] Russian - _Translated by CriticalFlaw_
- [ ] Schinese
- [ ] Slovak
- [x] Spanish - _Translated by LJoacks_
- [ ] Swedish
- [ ] Tchinese (Traditional Chinese)
- [ ] Thai
- [ ] Turkish
- [ ] Ukrainian

## In-game Chat Color Coding
This can be ignored, and is for Whisker's reference.
- `` = 0x01 (SOH) - Use normal color from this point forward
- `` = 0x02 (STX) - Use team color up to the end of the player name.  This only works at the start of the string, and precludes using the other control characters.
- `` = 0x03 (ETX) - Use team color from this point forward
- `` = 0x04 (EOT) - Use location color from this point forward
- `` = 0x05 (ENQ) - Use achievement color from this point forward