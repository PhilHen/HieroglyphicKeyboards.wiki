#Keyboard conventions
Signs encoding is similar to JSesh. Except for Egyptian hieroglyph Format Controls described below, the keystrokes listed inn this document operate on the character or characters (Latin or hieroglyphic) immediately preceding the cursor.
The examples below use the **Belgian AZERTY keyboard layout**. 

* `<v>` denotes the key labelled `v` on a Belgian AZERTY keyboard.
* `abc` denotes the literal text `abc`, typed normally.
* `+` denotes simultaneous key presses.
* `then` denotes successive key presses.
* Multiple key combinations in the same table cell are alternative syntaxes producing the same result.

>**Note:** Some shortcuts produce a sequence of two Unicode code points rather than a single character (for example, `/lfx` for a wider lost-sign area).  In such cases, two Backspace presses are required to delete the complete sequence.

# Gardiner signs

| Keyboard keys (Belgian AZERTY) | Result |
| --- | --- |
| A1 then \<SPACE\> | 𓀀 |
| \<ALTGR\> + \<SPACE\> | Convert the hieroglyph immediately preceding the cursor to its Gardiner code |
| \<ALTGR\> + \<)\> | Previous sign in Gardiner order (the preceding character must be a hieroglyph) |
| \<ALTGR\> + \<-\> | Next sign in Gardiner order (the preceding character must be a hieroglyph) |
| \<SHIFT\> + \<ALTGR\> + \<,\> | Previous Gardiner group (the preceding character must be a hieroglyph) |
| \<SHIFT\> + \<ALTGR\> + \<;\> | Next Gardiner group (the preceding character must be a hieroglyph) |
| \<ALTGR\> + \<=> | Rotate the preceding hieroglyph one step clockwise|

In general, individual signs can be entered in either of the following ways:
- by typing their **Gardiner code** followed by `<SPACE>`; in some cases, pressing `<SPACE>` repeatedly cycles through available variants;
- by using the [phonetic shortcuts](https://htmlpreview.github.io/?https://github.com/PhilHen/HieroglyphicKeyboards/blob/main/Jsesh_phonetic_shortcuts.html), which are derived from JSesh phonetic shortcuts. Pressing `<SPACE>` cycles through the signs with the same phonetic representation.

Variants are generally designated using the `Gardiner + letter` notation, for example `O29a`.


  
# Brackets
| Keyboard keys (Belgian AZERTY) | Result |
| --- | --- |
| \<ALTGR\> + \<^\>|⸢ TOP LEFT HALF BRACKET|
| \<ALTGR\> + \<$\>|⸣ TOP RIGHT HALF BRACKET|
| \<ALTGR\> + \<,\>|⟨ MATHEMATICAL LEFT ANGLE BRACKET|
| \<ALTGR\> + \<;\>|⟩ MATHEMATICAL RIGHT ANGLE BRACKET|
| \<SHIFT\> + \<ALTGR\> + \<^\>|⟦ MATHEMATICAL LEFT WHITE SQUARE BRACKET|
| \<SHIFT\> + \<ALTGR\> + \<$\>|⟧ MATHEMATICAL RIGHT WHITE SQUARE BRACKET|

# Format controls
See https://unicode.org/charts/PDF/U13430.pdf 
| Keyboard keys (Belgian AZERTY) | Result |
| --- | --- |
| \<v\> then \<SPACE\><br/>/vj then \<SPACE\><br/>vj/ then \<SPACE\><br/> vj then \<SPACE\><br/>\<:\> then \<SPACE\>|vertical joiner (":" in JSesh, "subordination" in MdC)|
| \<c\> then \<SPACE\><br/>/hj then \<SPACE\><br/>hj/ then \<SPACE\><br/> hj then \<SPACE\><br/>\<*\> then \<SPACE\>|horizontal joiner ("*" in JSesh, "juxtaposition" in MdC)|
| ss then \<SPACE\><br/>/ss then \<SPACE\><br/>ss/ then \<SPACE\><br/>\<ALTGR\> + \<ç\>|begin segment (gives control over the sequence of application of format controls)|
| se then \<SPACE\><br/>/se then \<SPACE\><br/>se/ then \<SPACE\><br/>\<ALTGR\> + \<à\>|end segment (gives control over the sequence of application of format controls)|

The **start** and **end** positions are defined relative to the writing direction: for left-to-right writing, *start* means left and *end* means right.

Inserts can be done at 7 positions, as illustrated below. Note that it is preferred to use the mi/ syntax (with a forward slash at the end /), since other syntaxes may collide with phonetic sign abreviations (e.g. mi = 𓏇)

 <img src="https://raw.githubusercontent.com/PhilHen/HieroglyphicKeyboards/refs/heads/main/images/inserts.png"  />

| Keyboard keys (Belgian AZERTY) | Result |
| --- | --- |
| ts then \<SPACE\><br/>/ts then \<SPACE\><br/>ts/ then \<SPACE\>|insert the sign that follows at the top start (i.e. top left if writing left-to-right) of the sign that precedes the cursor|
| /ti then \<SPACE\><br/>ti/ then \<SPACE\>|insert the sign that follows at the top of the sign that precedes the cursor|
| te then \<SPACE\><br/>/te then \<SPACE\><br/>te/ then \<SPACE\>|insert the sign that follows at the top end (i.e. top right if writing left-to-right) of the sign that precedes the cursor|
| /mi then \<SPACE\><br/>mi/ then \<SPACE\>|insert the sign that follows at the middle of the sign that precedes the cursor|
| /bs then \<SPACE\><br/>bs/ then \<SPACE\>|insert the sign that follows at the bottom start (i.e. bottom left if writing left-to-right) of the sign that precedes the cursor|
| /bi then \<SPACE\><br/>bi/ then \<SPACE\>|insert the sign that follows at the bottom of the sign that precedes the cursor|
| be then \<SPACE\><br/>/be then \<SPACE\><br/>be/ then \<SPACE\>|insert the sign that follows at the bottom end (i.e. bottom right if writing left-to-right) of the sign that precedes the cursor|
| om then \<SPACE\><br/>/om then \<SPACE\><br/>om/ then \<SPACE\>|overlay (stack) the sign that follows over the sign that precedes the cursor|

# Blank, lost and damaged signs

## Blanks
| Keyboard keys (Belgian AZERTY) | Result |
| --- | --- |
| _ then \<SPACE\><br/>bf then \<SPACE\><br/>/bf then \<SPACE\><br/>bf/ then \<SPACE\>|Blank Full size|
| bq then \<SPACE\><br/>/bq then \<SPACE\><br/>bq/ then \<SPACE\><br/>/bh then \<SPACE\><br/>bh/ then \<SPACE\>|Blank Quarter size = Blank Half size|


## Lost signs

| Keyboard keys (Belgian AZERTY) | Result |
| --- | --- |
| l then \<SPACE\><br/>lf then \<SPACE\>|Lost sign Full size|
| lfx then \<SPACE\><br/>/lfx then \<SPACE\><br/>lfx/ then \<SPACE\>|Lost sign Full size - wider (use for multiple signs in lacuna to avoid gaps between shaded areas)|
| lq then \<SPACE\><br/>/lq then \<SPACE\><br/>lq/ then \<SPACE\><br/>lh then \<SPACE\><br/>/lh then \<SPACE\><br/>lh/ then \<SPACE\>|Lost (shaded) area - Quarter/Half size|
| lqx then \<SPACE\><br/>/lqx then \<SPACE\><br/>lqx/ then \<SPACE\><br/>lhx then \<SPACE\><br/>/lhx then \<SPACE\><br/>lhx/ then \<SPACE\>|Lost (shaded) area - Quarter/Half size (should be wider but does not seem to work that way) |
| lt then \<SPACE\><br/>/lt then \<SPACE\><br/>lt/ then \<SPACE\>|Lost (shaded) area - Tall|
| ltx then \<SPACE\><br/>/ltx then \<SPACE\><br/>ltx/ then \<SPACE\>|Lost (shaded) area - Tall - wider (use for multiple signs in lacune to avoid gaps between shaded areas)|
| lw then \<SPACE\><br/>/lw then \<SPACE\><br/>lw/ then \<SPACE\>|Lost (shaded) area - short and Wide|
| lwx then \<SPACE\><br/>/lwx then \<SPACE\><br/>lwx/ then \<SPACE\>|Lost (shaded) area - short and Wide (should be wider but does not seem to work that way)|


## Damaged signs
Signs are shaded quarter by quarter. Quarters are numbered 1 to 4 (see image below)

 <img src="https://raw.githubusercontent.com/PhilHen/HieroglyphicKeyboards/refs/heads/main/images/4quadrants.png"  />

In order to shade quarters 1, 2 and 4 of sign A1, you can type
 * either A1 \<SPACE\> /124 \<SPACE\>
 * or A1 \<SPACE\> /1 \<SPACE\> /2 \<SPACE\> /4 \<SPACE\> (or any other sequence).

Please note shading applies to quarters of the sign that precedes the cursor, not the whole quadrat.

# Cartouches, serekhs, <i>ḥw.t</i> enclosures

## Cartouches
| Keyboard keys (Belgian AZERTY) | Result | Unicode |
| --- | --- | --- |
| cb then \<SPACE\><br/>/cb then \<SPACE\><br/>cb/ then \<SPACE\>|Cartouche Beginning (no knot) - cartouche is continued over the next signs| U+13379 U+1343C |
| cbx then \<SPACE\><br/>/cbx then \<SPACE\><br/>cbx/ then \<SPACE\>|Cartouche Beginning (no knot) - cartouche is NOT continued over the next signs| U+13379 |
| ce then \<SPACE\><br/>/ce then \<SPACE\><br/>ce/ then \<SPACE\>|Cartouche End (knotted) - with extension code (???)| U+1343D U+1337A |
| cex then \<SPACE\><br/>/cex then \<SPACE\><br/>cex/ then \<SPACE\>|Cartouche End (knotted) - without extension code (???)| U+1337A |
| crb then \<SPACE\><br/>/crb then \<SPACE\><br/>crb/ then \<SPACE\>|Cartouche Beginning (knotted) - cartouche is continued over the next signs| U+1342F U+1343C |
| crbx then \<SPACE\><br/>/crbx then \<SPACE\><br/>crbx/ then \<SPACE\>|Cartouche Beginning (knotted) - cartouche is NOT continued over the next signs| U+1342F |
| cre then \<SPACE\><br/>/cre then \<SPACE\><br/>cre/ then \<SPACE\>|Cartouche End (no knot) - with extension code (???)| U+1343D U+1337B |
| crex then \<SPACE\><br/>/crex then \<SPACE\><br/>crex/ then \<SPACE\>|Cartouche End (no knot) - without extension code (???)| U+1337B |
| cfb then \<SPACE\><br/>/cfb then \<SPACE\><br/>cfb/ then \<SPACE\>|Cartouche Beginning (walled=crenelated - no knot) - cartouche is continued over the next signs| U+13286 U+1343E |
| cfbx then \<SPACE\><br/>/cfbx then \<SPACE\><br/>cfbx/ then \<SPACE\>|Cartouche Beginning (walled=crenelated - no knot) - cartouche is NOT continued over the next signs| U+13286 |
| cfe then \<SPACE\><br/>/cfe then \<SPACE\><br/>cfe/ then \<SPACE\>|Cartouche End (walled=crenelated - no knot) - with extension code (???)| U+1343F U+13287 |
| cfex then \<SPACE\><br/>/cfex then \<SPACE\><br/>cfex/ then \<SPACE\>|Cartouche End (walled=crenelated - no knot) - without extension code (???)|  U+13287 |

## Serekhs, <i>ḥw.t</i> enclosure
| Keyboard keys (Belgian AZERTY) | Result | Unicode |
| --- | --- | --- |
| hwtb \<SPACE\><br/>/hwtb \<SPACE\><br/>hwtb/ \<SPACE\>|𓉘𓐼 HWT enclosure Beginning (enclosure is continued over the next signs)|U+13258 U+1343C |
| hwtbb \<SPACE\><br/>/hwtbb \<SPACE\><br/>hwtbb/ \<SPACE\>|𓉙𓐼 HWT Bottom (low) enclosure Beginning (enclosure is continued over the next signs)|U+13259 U+1343C |
| hwttb \<SPACE\><br/>/hwttb \<SPACE\><br/>hwttb/ \<SPACE\>|𓉚𓐼 HWT Top (high) enclosure Beginning (enclosure is continued over the next signs)| U+1325A U+1343C |
| hwtbe \<SPACE\><br/>/hwtbe \<SPACE\><br/>hwtbe/ \<SPACE\>|HWT Bottom (low) enclosure End|U+1343D U+1325C |
| hwtte \<SPACE\><br/>/hwtte \<SPACE\><br/>hwtte/ \<SPACE\>|HWT Top (high) enclosure End|U+1343D U+1325B |
| hwte \<SPACE\><br/>/hwte \<SPACE\><br/>hwte/ \<SPACE\>|HWT enclosure End|U+1343D U+1325D |
| hwtfb \<SPACE\><br/>/hwtfb \<SPACE\><br/>hwtfb/ \<SPACE\>|𓊈𓐾 HWT walled (crenelated) enclosure Beginning (enclosure is continued over the next signs)|U+13288 U+1343E |
| hwtfe \<SPACE\><br/>/hwtfe \<SPACE\><br/>hwtfe/ \<SPACE\>|HWT walled (crenelated) enclosure End|U+1343F U+13289 |



## Enclosure extension codes
| Keyboard keys (Belgian AZERTY) | Result | Unicode |
| --- | --- | --- |
| esb then \<SPACE\>|Enclosure (Simple) Begin (not needed for simple cartouches - use cb/ or cbx/)| U+1343C |
| ese then \<SPACE\>|Enclosure (Simple) End (not needed for simple cartouches - use ce/ or cex/)| U+1343D |
| ewb then \<SPACE\>|Enclosure (Walled = crenelated) Begin (not needed for simple walled cartouches - use cfb/ or cfbx/)| U+1343E |
| ewe then \<SPACE\>|Enclosure (Walled = crenelated) End (not needed for simple walled cartouches - use cfe/ or cfex/)| U+1343F |

# Rotations and mirroring

| Keyboard keys (Belgian AZERTY) | Result |
| --- | --- |
| 𓀀 then \<ALTGR\> + \<=>|Rotation (one step clockwise)|
| 𓀀 then \<ALTGR\> + \<=> then \<ALTGR\> + \<=>|Rotation (two steps clockwise)|
| ...|...|
| 𓀀 then /45 then \<SPACE\>|45° clockwise rotation|
| 𓀀 then /90 then \<SPACE\>|90° clockwise rotation|
| 𓀀 then /135 then \<SPACE\>|135° clockwise rotation|
| 𓀀 then /180 then \<SPACE\>|180° clockwise rotation|
| 𓀀 then /225 then \<SPACE\>|225° clockwise rotation|
| 𓀀 then /270 then \<SPACE\>|270° clockwise rotation|
| 𓀀 then /315 then \<SPACE\>|315° clockwise rotation|
| 𓀀 then /m<br/>𓀀 then m/|Mirror sign that precedes the cursor|

Rotations are achieved
* either with the key combination \<ALTGR\> + \<=>   (press repeatedly to increase rotation clockwise)
* or by appending /45, /90, /135, /180, /225, /270 or /315 then \<SPACE\> to a hieroglyphic sign

Mirroring is achieved by appending /m (or m/) then \<SPACE\> to a hieroglyphic sign.

These codes will only have an effect if the corresponding variant is defined in the unicode hieroglyphic set. Only A1 accepts all possible rotations and symmetries.

# Transliteration
| Keyboard keys (Belgian AZERTY) | Result | 
| --- | --- | 
| \<ALTGR\>+\<a\>|ꜣ Alef (lower-case) |
| \<SHIFT\>+\<ALTGR\>+\<a\>|Ꜣ Alef (upper-case) |
| \<ALTGR\>+\<i\>|ꞽ Yod (lower-case) |
| \<SHIFT\>+\<ALTGR\>+\<i\>|Ꞽ Yod (upper-case) |
| \<ALTGR\>+\<ù\>|ꜥ Ayin(lower-case) |
| \<SHIFT\>+\<ALTGR\>+\<ù\>|Ꜥ Ayin(upper-case) |
| \<ALTGR\>+\<h\>|ḥ (h dot lower-case)|
| \<SHIFT\>+\<ALTGR\>+\<h\>|Ḥ (h dot upper-case) |
| \<ALTGR\>+\<h\> then \<ALTGR\>+\<h\> |ḫ (h round lower-case - keep altgr pressed and hit h twice)|
| \<SHIFT\>+\<ALTGR\>+\<h\> then \<SHIFT\>+\<ALTGR\>+\<h\>|Ḫ (h round upper-case - keep altgr and shift pressed and hit h twice) |
| \<ALTGR\>+\<h\> then \<ALTGR\>+\<h\> then \<ALTGR\>+\<h\> |ẖ (h bar lower-case - keep altgr pressed and hit h thrice)|
| \<SHIFT\>+\<ALTGR\>+\<h\> then \<SHIFT\>+\<ALTGR\>+\<h\> then \<SHIFT\>+\<ALTGR\>+\<h\>|H̱ (h round upper-case - keep altgr and shift pressed and hit h thrice) |
| \<ALTGR\>+\<s\>|š (lower-case)|
| \<SHIFT\>+\<ALTGR\>+\<s\>|Š (upper-case) |
| \<ALTGR\>+\<t\>|ḏ (d bar lower-case)|
| \<SHIFT\>+\<ALTGR\>+\<t\>|Ḏ (d bar upper-case) |
| \<ALTGR\>+\<d\>|ṯ (t bar lower-case)|
| \<SHIFT\>+\<ALTGR\>+\<d\>|Ṯ (t bar upper-case) |
