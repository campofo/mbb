# AI use statement

I used an AI assistant (Claude, made by Anthropic) for this assignment.

## What the AI assistant did

- It read my sample (asg5_szde33rw.malz) statically outside Binary Ninja, using a disassembler, without running it. It identified the five functions, the string decoder ((byte - 0x03) XOR 0x58), the sandbox timing check, the patch location at 0x401224, the reply marker, the reply XOR key and the two commands.
- It decoded the ten encoded strings and the captured server reply (WAIT 300).
- It drafted config.json, decoding.csv, iocs.csv, attack_mapping.csv and report.pdf.
- It found and checked the ATT&CK technique pages and the public sources cited in the report.

## What I did myself

- [Confirm or edit: I opened the sample in Binary Ninja Free and checked each address, value and decoded string against what Binary Ninja shows.]
- [Confirm or edit: I decoded at least [number] strings by hand using the formula to check the AI's results.]
- [Confirm or edit: I renamed the functions, applied and saved the patch in analysis.bndb, and took all the screenshots in evidence/ myself.]
- [Confirm or edit: I reviewed and edited the report and the CSV files, and I can explain every finding.]

## Changes from the AI drafts

[List anything you corrected or rewrote, or write "None".]
