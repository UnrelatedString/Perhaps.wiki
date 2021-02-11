None yet--create once I have a better idea of what deserves to be one byte versus two.

General aesthetic ideas... wouldn't be a bad idea to encode some properties of functions in their representation like Jelly's uppercase monads and lowercase dyads, and underdots for inverses (although that obviously won't enter into Perhaps... except where I deem it appropriate for an inverse to occupy its own codepoint, I suppose). All has to look good in DVSM

"Under" could be `⍢` as it is in APL, or it could be something more along the lines of `ṵ`, `≈`, `⩯`, `⊱`, `↴`... the tilde-based possibilities being on account of that I'll probably use `~` for inverses as I've grown accustomed to it. `ṵ` might be kind of mnemonic, but `≈` would probably look the nicest. 

Pre-minimized integer (by line?) could be `Δ` as sort of a reference to `≜` as well as the likely-somewhat-common use case as the difference between things.

Choose one non-Latin script to draw a lot of stuff from for typability on systems with a swap-keyboard shortcut? I almost want to go with Cyrillic, but compared with Greek there's a bit too much visual overlap--not that that wouldn't be an issue with Greek capitals, but hey, the more lowercase the prettier either way. Other options could 1. be too hard to keep straight for Latin alphabet users such as myself and 2. not look too nice in DVSM, although apparently it *mostly* covers Armenian and Georgian so I could consider having some fun with those

Should coincide with ASCII for printable characters plus linefeed--can't really think of a good use for tab, just use escapes or similar if a challenge needs it for something:

|  |\_0|\_1|\_2|\_3|\_4|\_5|\_6|\_7|\_8|\_9|\_A|\_B|\_C|\_D|\_E|\_F
:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
**0\_**|�|�|�|�|�|�|�|�|�|`\n`|�|�|�|�|�|�
**1\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**2\_**|` `|`!`|`"`|`#`|`$`|`%`|`&`|`'`|`(`|`)`|`*`|`+`|`,`|`-`|`.`|`/`
**3\_**|`0`|`1`|`2`|`3`|`4`|`5`|`6`|`7`|`8`|`9`|`:`|`;`|`<`|`=`|`>`|`?`
**4\_**|`@`|`A`|`B`|`C`|`D`|`E`|`F`|`G`|`H`|`I`|`J`|`K`|`L`|`M`|`N`|`O`
**5\_**|`P`|`Q`|`R`|`S`|`T`|`U`|`V`|`W`|`X`|`Y`|`Z`|`[`|`\`|`]`|`^`|`_`
**6\_**|<code>`</code>|`a`|`b`|`c`|`d`|`e`|`f`|`g`|`h`|`i`|`j`|`k`|`l`|`m`|`n`|`o`
**7\_**|`p`|`q`|`r`|`s`|`t`|`u`|`v`|`w`|`x`|`y`|`z`|`{`|`\|`|`}`|`~`|�
**8\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**9\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**A\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**B\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**C\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**D\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**E\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�
**F\_**|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�|�