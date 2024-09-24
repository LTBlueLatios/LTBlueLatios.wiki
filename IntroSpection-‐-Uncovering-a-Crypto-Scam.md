## Abstract

This document was curated by BlueLatios.

_This document is a [scam] investigation. The investigation was a solo iteration taken with immediate action._

### Contents

On 9/23/24 at around 10:30 AM (GMT+9), a massive spam on pastebin.com occurred detailing a "zero day bypass" which could earn you unlimited gift cards. Knowing that it was too good to be true, I decided to investigate this so called exploit.

Details of the so called "exploit" can be best explained by the original scammer's PDF document [Attachment 1].

If you have read over the document, or took a quick glance at least, you will realise that the exploit requires a userscript [Attachment 2], which in of itself is already a red flag. 

THe userscript itself is obfuscated, as always. However, formatting the userscript shows that strings aren't exactly obfuscated, which led to a discovery shown in [Attachment 3]. Through a process of Javascript deobfuscators (Informal Note: lol imagine not using JScrambler) and some recoding, I was able to extrapolate most of the logic into [Attachment 4]. 

The userscript targets a user through an XSS Self Attack, where the user willingly injects a malicious script. This userscript replaces the Bitcoin payment element with a custom one, where instead of the bitcoin being sent to the store it is sent to the scammer. Their wallet addresses can be found in the variable `bitcoinAddresses` in [Attachment 4].

### Closing Note

Don't trust what you see in the internet, always approach with skepticism.

### Attachments
[1] [G2A Method v111.pdf](https://github.com/user-attachments/files/17106798/G2A.Method.v111.pdf)
[2] [malicious_userscript.txt](https://github.com/user-attachments/files/17106808/o6fp69.txt)
[3] [malicious_obfuscated_code](https://github.com/user-attachments/assets/759df657-9d82-47a1-a386-bffba1734344)
[4] [Deobfuscated Results](https://github.com/user-attachments/files/17106876/deobfuscated_results.txt)
[5] [pastebin_spam_example](https://github.com/user-attachments/assets/b9d5a6b0-7e87-4453-b33b-876c1a89ceef)
[6] [so_called_status_page](https://github.com/user-attachments/assets/37395e1b-419e-4ebd-ac22-9b57746fa295)