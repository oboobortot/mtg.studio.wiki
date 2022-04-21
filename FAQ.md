##### Table of Contents  
[Why can't I add spoilers or single cards myself?](#q1)

[What to do when I get "JPEG error #53" error?](#q3)

[Why my deck quantities are not synched with my collection?](#q4)

[How to use MTG Studio as portable application?](#q5)

[Will MTG Studio have a multiplayer?](#q6)

[Why some cards have missing Prices?](#q7)

[How to enable Anti-Aliasing (edge smoothing) of fonts?](#q8)

[How safe is MTG Studio?](#q9)

[How to report a MTG Studio crash?](#q10)

[How to fix a broken collection?](#q11)

[Can you build a MTG Online/Arena bot for me?](#q12)

[I would like to help MTG Studio. Can I help?](#q13)

[How to Import Collection from one version to another?](#q14)

[How to disable the annoying *ding* sound navigating cards](#q15)

[MTG Studio is minimized in the tray bar, asks for password?](#q16)

[Duplicate cards - Abbey Matron (1) and Abbey Matron (2)](#q17)

[What is the background of the project?](#q18)

[I want to have the database of MTG Studio. Can I use it?](#q19)

[Why my Firewall says that MTG Studio is trying to send data?](#q20)

[Why B.F.N. from Unglued edition has mana cost of "BBBBBx3"?](#q21)

[Will there be a Linux, MacOS, iOS, Android version?](#q22)

[Will MTG Studio support any other Trading Card Game?](#q23)

[How I can quickly search for cards?](#q24)

[If I buy MTG Studio, is this a one-time purchase, or will I](#q25)

[Where my collection file is stored?](#q26)

[MTG Studio fails to start. What should I do?](#q27)

[I have lost my registration key. Now what?](#q28)

[How prices work in MTG Studio?](#q29)

<a name="q1"/>
# Why can't I add spoilers or single cards myself?
I am making the new set addition as automated as possible but yet it is not a process which can be easily outsourced/cloudsourced since there are a lot of manual and automated processed apart from the basic card details such as

* We manually update the Banned and Restricted rules. We also keep information if the card is Legal or has a Legal reprint
* We manually add new game formats
* The process for automated updating legality cache takes 20 hours - since we have 52 000+ cards defined in 60+ formats which is approximately 3.1+ million cached values.
* We add manually Card of the Day details
* We add manually Release Notes for cards
* We add manually Lexicon for cards
* We add manually Functional Reprints, Mana Cost Reprints, Mirrored Pairs, Cycle cards
* We have automated procedures for adding latest Oracle rules
* We spell check every single card rules and flavor text
* We have semi automated procedures for adding the latest MTG Online, TCG Player, Multiverse and Wagic card identifiers
* We have semi automated procedures for "linking" our cards to external card stores for fetching prices
* We have lots of automated data quality checks which run for more than 10 minutes
* We manually add artist contact details
* We manually add the set expansion symbols
* We manually add more than 50 attributes for new editions such as border color, product type, copyright message, card breakdows, popular third party Magic software set abbreviations, set description, recommended market price, design team, development team, codename, expansion symbol description, plane
* We manually add new mechanics, and keyword abilities and Magic terms and link them to cards. This 350+ abilities linked to 52 000+ cards. Which is 18.2+ million cached values.
* We manually add strictly better, strictly worst, functional reprints, and color shifted cards, cycle cards.
* We manually assign the watermark for each card
* We semi-manually mark mana producing cards
* We manually add theme decks and sample decks in various deck file formats
* We perform spell checking against a very custom own developed Magic dictionary
* We mostly manually added 50 000+ combos
* If user interface is built for all those tasks the final distribution would be 100 instead of 30 MB

...and it is not only about data. Whenever a new set comes along Wizards constantly introduce new stuff such as: Guild Mana, Hybrid Mana, 1/2 Power, toughness, new special symbols such as Chaos or Untap. They are really inventive and come with lots of custom stuff which needs to be coded in various areas of thee application.

* Last but not least - the most valuable asset of MTG Studio is its rich content and we are not willing to open source or sell our proprietary database.

We value quality over quantity and we tend to believe MTG Studio is one of the "purest" MTG database in the world.


<a name="q3"/>
# What to do when I get "JPEG error #53" error?
This problem occurs when there is a broken downloaded image. For example in your case it should be the Abyssal Prosecutor one.

Please open your Card Art\Wotc folder and delete the jpg files within. (details on where this folder is on your Windows can be read at [Directory-Structure])

1. Open MTG Studio
2. Choose from the main menu Tools|Open Configuration Folder
3. It will open Windows Explorer. Within the opened folder where should be a subfolder Card Art
4. Within the Card Art folder there should be a WotC folder
5. Open it and delete all *.jpg files within. 6. Restart MTG Studio

Why this happens? - because your network connectivity sometimes goes down and partially downloaded Jpeg file gets stored on your disk.

<a name="q4"/>
# Why my deck quantities are not synched with my collection?

<a name="q5"/>
# How to use MTG Studio as portable application?

<a name="q6"/>
# Will MTG Studio have a multiplayer?

<a name="q7"/>
# Why some cards have missing Prices?

<a name="q8"/>
# How to enable Anti-Aliasing (edge smoothing) of fonts?

<a name="q9"/>
# How safe is MTG Studio?

<a name="q10"/>
# How to report a MTG Studio crash?

<a name="q11"/>
# How to fix a broken collection?

<a name="q12"/>
# Can you build a MTG Online/Arena bot for me?

<a name="q13"/>
# I would like to help MTG Studio. Can I help?

<a name="q14"/>
# How to Import Collection from one version to another?

<a name="q15"/>
# How to disable the annoying *ding* sound navigating cards

<a name="q16"/>
# MTG Studio is minimized in the tray bar, asks for password?

<a name="q17"/>
# Duplicate cards - Abbey Matron (1) and Abbey Matron (2)

<a name="q18"/>
# What is the background of the project?

<a name="q19"/>
# I want to have the database of MTG Studio. Can I use it?

<a name="q20"/>
# Why my Firewall says that MTG Studio is trying to send data?

<a name="q21"/>
# Why B.F.N. from Unglued edition has mana cost of "BBBBBx3"?

<a name="q22"/>
# Will there be a Linux, MacOS, iOS, Android version?

<a name="q23"/>
# Will MTG Studio support any other Trading Card Game?

<a name="q24"/>
# How I can quickly search for cards?

<a name="q25"/>
# If I buy MTG Studio, is this a one-time purchase, or will I

<a name="q26"/>
# Where my collection file is stored?

<a name="q27"/>
# MTG Studio fails to start. What should I do?

<a name="q28"/>
# I have lost my registration key. Now what?

<a name="q29"/>
# How prices work in MTG Studio?