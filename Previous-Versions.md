# Version 3.179 (March 27, 2023)

**Changes in database:**
* This release fas a bug that reverts the content of the card pool to version 3.177. Do not use it. Install 3.178 or 3.180 instead. 

# Version 3.178 (February 17, 2023)

**Changes in database:**
* Added Phyrexia: All Will Be One and Phyrexia: All Will Be One Commander set cards, tokens and promos.
* Added the never published Unglued 2 set cards.
* Added 30th Anniversary Play promo cards.
* Added Dominaria Remastered tokens.
* Added Dominaria Remastered card cycles.

# Version 3.177 (January 19, 2023)

**Changes in application:**
* File | Update Prices is automatically called during File | Import | Prices process.
* Removed support for Magic Traders prices since they were not up to date.
* In compliance with GDPR directives MTG Studio will stop reporting computer name, user name and registered OS owner in its crash dumps.

**Changes in database:**
* Added Dominaria Remastered set cards.
* Added 41 Jumpstart 2022 Front cards.
* Added Prototype and Space Sculptor keyword abilities.
* Added comments to mechanics that are deprecated.
* Added keyword actions Counter, Play, Planeswalk, Set in Motion.
* Added ability words: Crash Land, Pack tactics, and Parade!.
* Added acorn ability words: Best in show, Gear up, Gotcha!.

**Fixed bugs:**
* Fixed [#475](../issues/475) - error shown when File | Update prices is selected before importing prices from File | Import | Prices first.
* Removed some duplicate keyword abilities

# Version 3.176 (December 29, 2022)

**Changes in application:**
* Refactored File | Import | TCG Prices and File | Update Prices to now take a few seconds (used to be hours before).

# Version 3.175 (December 28, 2022)

**Changes in database:**
* Add Jumpstart 2022 set cards and front cards.

# Version 3.174 (December 23, 2022)

**Changes in database:**
* Added Game Night: Free-for-All set cards and tokens.

**Fixed bugs:**
* Fixed correctly assigning MTGA and Duels as Print Type in Cards | Batch Update menu.

# Version 3.173 (December 6, 2022)

**Changes in database:**
* Added The Brothers' War set cards and tokens.
* Added The Brothers' War Commander set cards and tokens.
* Added The Brothers' War Retro Artifacts set cards.
* Added Transformers set cards and tokens.
* Removed card Blaze [PT SC] (Card ID: 15191) and Blaze [PT SC Foil] (Card ID: 15192). Use Blaze [PT SC] (1) and Blaze [PT SC] (2) instead.
* Added missing COK Spirit token.

# Version 3.172 (November 2, 2022)

**Changes in database:**
* Added 30th Anniversary Edition tokens.
* Added Historic Anthology 6 set cards.
* Added Unfinity Sticker Sheets cards.
* Added Store Championships 2022 set cards.
* Added Regional Championship Qualifiers 2022 and 2023 cards.
* Added Magic Online Promos 2003-2022 cards.

# Version 3.171 (October 11, 2022)

**Changes in database:**
* Added 30th Anniversary Edition set cards.

# Version 3.170 (October 10, 2022)

**Changes in database:**
* Added Dominaria United Commander set cards and tokens.
* Added Dominaria United tokens.

# Version 3.169 (October 9, 2022)

**Changes in database:**

* Added Unfinity set cards and tokens.

# Version 3.168 (October 2, 2022)

**Changes in database:**

* Added Warhammer 40,000 set cards and tokens.
* Added support for 20 Forge editions.

# Version 3.167 (September 14, 2022)

**Changes in database:**
* Added Dominaria Unites set cards.
* Added Battle for Baldur's Gate Art Series cards.
* Added more Love Your LGS 2022 cards.
* Added Streets of New Capenna Southeast Asia tokens.
* Added Dismember (in Phyrexian) to Wizards Play Network 2022 promos.
* Removed orphan card Wolf [FNM] (Card ID: 29761).
* Removed "Tokens" set since all cards have been moved under its corresponding sets.
* Added the rest of Judge Gift Cards 2022 promos.

# Version 3.166 (August 9, 2022)

**Changes in card database:**
* Added Double Masters 2022 tokens, Borderless Planeswalkers, Alternate Art Borderless cards, Etched Foil-Only cards, Textured Foil cards and Promos.
* Added Alchemy Horizons: Baldur's Gate set cards.
* Added [10 missing lands](https://github.com/gaddlord/mtg.studio/issues/389) from Modern Horizons 2. Added 2 Alchemy cards.
* Added 2 Love Your LGS 2021 cards and the Love Your LGS 2022 card.
* Added Treasure Chest set cards.
* Added Legendary Cube Prize Pack set cards.

# Version 3.165 (July 24, 2022)

**Fixed bugs:**
* Fixed [Excel export, file extension misspelled](https://github.com/gaddlord/mtg.studio/issues/381)
* Fixed [Swamp [Jumpstart Lands] (1) and (5) are the same](https://github.com/gaddlord/mtg.studio/issues/382)
* Fixed [Missing SLD cards](https://github.com/gaddlord/mtg.studio/issues/384)
* Fixed [SLD Jumpstart Lands Collector No is invalid](https://github.com/gaddlord/mtg.studio/issues/385)

# Version 3.164 (July 23, 2022)
**Changes in card database:**
* Added Double Masters 2022 set cards.
* Added Commander Legends: Battle for Baldur's Gate tokens.
* Added Streets of New Capenna tokens.

# Version 3.163 (June 23, 2022)
**Changes in card database:**
* Added Commander Legends: Battle for Baldur's Gate set cards.

# Version 3.162 (May 31, 2022)

**Changes in application:**
* Migrated all UserVoice feature suggestions to https://github.com/gaddlord/mtg.studio/issues
* Migrated all MediaWiki pages to GitHub at https://github.com/gaddlord/mtg.studio/wiki
* Removed support for Cards | Export | Export to Excel (97-2003). This is legacy format and we recommend you use "Export to Excel (2007 and above)" instead.
* Switched Card Art Viewer export to Excel to be in the XSLX format.
* Added ability to filter by "Added" column in Advanced Filter.

**Changes in card database:**
* Added Streets of New Capenna Commander set cards, tokens and promos.
* Added Unstable set description.
* Fixed the Arabian Nights creatures to have the original type line with 'Summon X' prefix.

**Fixed Bugs:**
* Fixed error in Cards | Export | Export to Excel 2007+.

# Version 3.161 (April 18, 2022)

**Changes in card database:**
* Added Streets of New Capenna cards:
    * Alternate Art Borderless Cards
    * Borderless Planeswalkers
    * Boxtoppers
    * Buy a Box
    * Etched Foil Cards
    * Extended Art
    * Gilded Foil Cards
    * Showcase Cards
    * Promos
    * Tokens

# Version 3.160 (April 15, 2022)

**Changes in application:**
* Removed support for importing Magic Suitcase inventory since the software is long time abandoned.
* Removed support for importing Magic Workstation inventory since the software is long time abandoned.
* Removed support for loading, editing and saving Magic Suitcase decks since the software is long time abandoned.
* Removed support for loading, editing and saving Forge decks since it is not commonly used.
* Removed support for loading, editing and saving Magic Interactive Encyclopedia and MTG Play decks since the software is long time abandoned.
* Removed support for loading, editing and saving Online Play Table decks since the software is long time abandoned.
* Removed support for loading, editing and saving Shandalar and Mana Link decks since the software is long time abandoned.
* Removed support for loading, editing and saving Mana Deck decks since the software is long time abandoned.
* Help | Version History now points to GitHub instead of forum.

**Changes in card database:**
* Added Wizards Play Network Promos 2022.
* Added Judge Gift Reward cards available so far for 2022.
* Completed the Judge Gift Rewards 2021 set.
* Added 2 missing Zendikar Rising Commander versioned cards.
* Added 12 cards to Secret Lair: Ultimate Edition set.
* Added Throne of Eldraine promos.
* Added Theros Beyond Death promos.
* Added Ikoria: Lair of Behemoths promos.
* Added Core Set 2021 promos.
* Added 2 Antiquities card variations.
* Added 3 The Dark card variations.
* Added 1 Fourth Edition card variation.
* Added 1 Mirage card variation.
* Added 1 Jumpstart promo.
* Completed Jumpstart Front Cards set.
* Added Magic 2015 Prerelease Wolf Token.
* Added 5 Guildgate Ravnica Allegiance reprints.
* Added recent Happy Holidays cards, 1 token and 2 variations.
* Uploaded high quality Magic 2015 card art.
* Removed duplicated Hero's Path card from Face the Hydra set:
    * 15933 - The Protector
    * 15934 - The Philosopher
    * 15935 - The Avenger
    * 15936 - The Warrior
    * 15937 - The Hunter
    * 16252 - The Harvester
    * 16253 - The Slayer
    * 15938 - The General
    * 15939 - The Savant
    * 15940 - The Tyrant
    * 15941 - The Warmonger
    * 15942 - The Provider
    * 15943 - The Explorer
    * 15944 - The Vanquisher
    * 15945 - Spear of the General
    * 15947 - Lash of the Tyrant
    * 15946 - Cloak of the Philosopher
    * 15948 - Axe of the Warmonger
    * 15949 - Bow of the Hunter
    * 16254 - The Destined
    * 16255 - The Champion
* Added missing Amonkhet\Swamp (1).full.jpg card art
* Added Borderless, Extended Art, Promos and Showcase Throne of Eldraine cards.
* Added Borderless, Buy a Box, Extended Art, Godzilla Series Monsters, Showcase and Variation cards in Ikoria: Lair of Behemoths.
* Uploaded better Ikoria Lair of Behemoths card art.
* Added Theros: Beyond Death Borderless, Showcase, Extended Art and Promo Pack cards.
* Added all Secret Lair Drop cards and updated their card art to better quality.
* Added all Secret Lair Drop cards:
    * Allied - Dan Frazier Allied Signets
    * April Fools - April Fools
    * Arcane - Secret Lair X Arcane
    * Bartel - Special Guest: Jen Bartel
    * Baxa - Artist Series: Thomas M. Baxa
    * Black Magic - Black is Magic
    * Blueprint - Blueprint Cards
    * Brutal - Brutal Basic Lands
    * Chaturvedi - Artist Series: Sidharth Chaturvedi
    * Culture Shocks - Culture Shocks
    * D&D - Saturday Morning D&D
    * Dog - Every Dog Has Its Day
    * Dracula - Welcome to Castle Dracula
    * Dreams - Bitterblossom Dreams
    * Enemy - Dan Frazier Enemy Signets
    * Explosion - Explosion Sounds
    * Extra Life 2020 - Extra Life 2020
    * Extra Life 2021 - Extra Life 2021
    * Faerie - Faerie, Faerie, Faerie Rad
    * Far Out - Far Out, Man
    * Fblthp - Fblthp: Totally Lost
    * Floating - Pictures of the Floating World
    * Gathering - Happy Little Gathering
    * Godzilla Lands - The Godzilla Lands
    * Guys - Just Some Normal Guys
    * Heads-Tails - Heads I Win, Tails You Lose
    * Heart of Steal - Can You Feel with a Heart of Steel
    * Ink - Kamigawa Ink
    * Jukes - Special Guest: Matt Jukes
    * Jumpstart Lands - Foil Jumpstart Lands
    * Kaldheim - Showcase: Kaldheim
    * Kaleidoscope - Kaleidoscope Killers
    * Kitties - OMG Kitties!
    * LI'L Walkers - LI'L Walkers
    * Left - Finally! Left-Handed Magic Cards
    * MSCHF - Secret Lair X MSCHF
    * Manga - Kamigawa Manga
    * Math - Math is for Blockers
    * McKinnon - Artist Series: Seb McKinnon
    * Menagerie - Monstrous Menagerie
    * Midnight - Showcase: Midnight Hunt
    * Mirrodinsanity - Mirrodinsanity
    * Monster Anatomy - Monster Anatomy 101
    * Monster Movie - Monster Moovie Marathon
    * Mother's Day - Mother's Day
    * Mountain, Go - Mountain, Go
    * Neon Dynasty - Showcase: Neon Dynasty
    * New Capenna - Showcase: Streets of New Capenna
    * Ornithology - Ornithological Studies
    * Other - Other Cards
    * Party - Party Hard, Shred Harder
    * Petitioners - Persistent Petitioners
    * Pixel - Pixelnowlands.jpg
    * Poole - Artist Series: Mark Poole
    * Praetors - Phyrexian Praetors
    * Promo - Secret Lair Drop Promos
    * Psychedelic - Psychedelic Show
    * Purrfection - Purrfection
    * RIP - Restless in Peace
    * Read - Read the Fine Print
    * Reader - Voracious Reader
    * Reynolds - Artist Series: Wayne Reynolds
    * Rocks - A Box of Rocks
    * Shades - Shades not Included
    * Shizuki - Introducing: Kaito Shizuki
    * Slime - Prime Slime
    * Squirrels - Hope you Like Squirrels
    * Stained Glass - Stained Glass Planeswalkers
    * Staples - Special Guest: Fiona Staples
    * Stargazing - Theros Stargazing Volume I-V
    * Stranger Things - Stranger Things
    * Street Fighter - Street Fighter
    * Strixheaven - Showcase: Strixheaven
    * Tattoo - Full Sleeves: The Tattoo Pack
    * Teferi - Teferi's Time Trouble
    * Thalia - Thalia: Beyond the Helvault
    * The Path - The Path Not Traveled
    * Thrilling Tales - Thrilling Tales of the Undead
    * Token - Secret Lair Drop Tokens
    * Universes - Universes Within
    * Valentine's Day - Valentine's Day
    * Villeneuve - Artist Series: Magali Villeneuve
    * Visions - Seeing Visions
    * Voss - Artist Series: Johannes Voss
    * Walking Dead - The Walking Dead
    * Woman's Day - International Woman's Day
    * Wonderland - Eldraine Wonderland
    * Yargle Day - Happy Yargle Day!
    * Year of the Rat - Year of the Rat
    * Yoko Shimizu - Special Guest: Yoko Shimizu
    * Zendikar Revisited - Showcase: Zendikar Revisited
    * Zodiac - Zodiac Lands

**Changes in installation:**
* Removed Forge and Online Play Table sample decks from installation.

**Fixed bugs:**
* MTG Online III *.dek files now open correctly.

# Version 3.159 - (March 5, 2022)
**Changes in card database:**
* Added Zendikar Rising promos.
* Added Kamigawa: Neon Dynasty set cards.
* Added Kamigawa: Neon Dynasty Commander set cards.

# Version 3.158 - (January 5, 2022)
**Changes in card database:**
* Added Innistrad: Crimson Vow promos.
* Added Strixhaven: School of Mages promos.

# Version 3.157 - (January 4, 2022)
**Changes in card database:**
* Updated Comprehensive rules to their latest version.
* Added Aether Revolt Inventions cards to Kaladesh Inventions set.
* Added Oath of the Gatewatch Expeditions to Zendikar Expeditions set.
* Added Innistrad: Crimson Vow Commander tokens.
* Added Innistrad: Crimson Vow Commander Display Commanders.
* Added Innistrad: Midnight Hunt Commander Display Commanders.
* Added Forgotten Realms Commander Display Commanders.
* Added Adventures in the Forgotten Realms Minigames.
* Added Arena New Player Experience (Unhinged, Guay, EURO, APAC), Arena New Player Experience Extra cards.

# Version 3.156 - (January 2, 2022)
**Changes in card database:**
* Added Innistrad: Double Feature set cards.
* Added Alchemy: Innistrad set cards.
* Added Commander Collection: Black set cards.
* Added Commander Collection: Green set cards.
* Added cards from Heroes of the Realm 2020 set.
* Added 5 cards to Wizards Play Network 2021 set.

# Version 3.155 - (November 21, 2021)
**Changes in card database:**
* Added cards from Innistrad: Crimson Vow set.
* Added Innistrad: Crimson Vow tokens.
* Added Innistrad: Crimson Vow Commander set cards.
* Added Innistrad: Midnight Hunt tokens.
* Added Jumpstart: Historic Horizons set cards.

# Version 3.154 - (September 23, 2021)
** Changes in card database:**
* Added Love Your LGS 2021 retro frame promos and Japan exclusive riceball promos.
* Added Innistrad: Midnight Hunt Planeswalker stamped promos and Date-stamped promos.

# Version 3.153 - (September 21, 2021)
**Changes in card database:**
* Added Innistrad: Midnight Hunt and Innistrad: Midnight Hunt Commander set cards.

# Version 3.152 - (September 15, 2021)
**Changes in card database:**
* Added support for Forgotten Realms Commander set cards.

# Version 3.151 - (Aug 22, 2021)
**Changes in application:**
* Replaced the memory manager to avoid some access violations raised by ScaleMM.

**Changes in card database:**
* Added Adventures in the Forgotten Realms set cards, promos, tokens and Art Series.
* Added Lunar New Year promo cards from 2018, 2021.
* Added URL/Convention Promos 2009 promos.
* Added Legacy Championship promos.
* Added World Magic Cup Qualifiers promos.
* Updated Gateway and Wizards Play Network sets will all card printed till now.
* Removed 29237 Tember City [Gateway 2012] duplicate of 61699 Tember City [Promo Plane]
* Removed 23580 Horizon Boughs duplicate of 61697 Horizon Boughs [Promo Plane]
* Removed 23581 Mirrored Depths duplicate of 61698 Mirrored Depths [Promo Plane]
* Removed 21778 Angel [Extended] (1) token which is not an original card.
* Removed 21779 Angel [Extended] (2) token which is not an original card.
* Removed 21780 Assembly-Worker [Extended] token which is not an original card.
* Removed 21781 Beast [Extended] (1) token which is not an original card.
* Removed 21782 Beast [Extended] (2) token which is not an original card.
* Removed 21784 Camarid [Extended] token which is not an original card.
* Removed 21785 Dragon [Extended] token which is not an original card.
* Removed 21786 Elemental [Extended] token which is not an original card.
* Removed 21787 Elephant [Extended] token which is not an original card.
* Removed 21788 Goblin [Extended] token which is not an original card.
* Removed 21789 Insect [Extended] token which is not an original card.
* Removed 21790 Kaldra [Extended] token which is not an original card.
* Removed 21791 Saproling [Extended] token which is not an original card.
* Removed 21792 Snake [Extended] token which is not an original card.
* Removed 21793 Soldier [Extended] token which is not an original card.
* Removed 21794 Thrull [Extended] token which is not an original card.
* Removed 21795 Urami [Extended] token which is not an original card.
* Removed 21796 Voja [Extended] token which is not an original card.
* Removed 21797 Zombie [Extended] token which is not an original card.

# Version 3.150 - (July 18, 2021)
**Changes in card database:**
* Added Duels of the Planeswalkers promo cards from 2009, 2010, 2012, 2013, 2014, 2015.
* Added IDW Comics promos from 2012, 2013, 2014.

# Version 3.149 - (July 13, 2021)
**Changes in card database:**
* Added MagiFest cards from 2019, 2020.

# Version 3.148 - (July 9, 2021)
**Changes in card database:**
* Added Commander 2021 Display Commanders cards.
* Added Heroes of the Realm (HTR) cards from 2016, 2017, 2018, and 2019.

# Version 3.147 - (July 5, 2021)
**Changes in card database:**
* Added Kaldheim Art Series cards.

# Version 3.146 - (June 28, 2021)
**Changes in card database:**
* Added Tarkir Dragonfury promos from Dragons of Tarkir set.
* Added Ponies: The Galloping set cards.
* Added M20 Promo Packs stamped cards.

# Version 3.145 - (June 26, 2021)
**Changes in card database:**
* Added Modern Horizons 2 set cards, tokens, Timeshifts, Art Series.
* Added Historic Anthology 5 set cards.

# Version 3.144 - (May 22, 2021)
**Changes in card database:**
* Added Commander 2021 tokens.

# Version 3.143 - (May 19, 2021)
**Changes in card database:**
* Added Commander 2021 set cards.

# Version 3.142 - (May 13, 2021)
**Changes in card database:**
* Added Strixhaven Mystical Archive set cards.

# Version 3.141 - (May 10, 2021)
**Changes in card database:**
* Added 3'000 new definitions of strictly better cards, color shifted and functional reprints.

# Version 3.140 - (April 26, 2921)
**Changes in card database:**
* Added cards from Strixhaven: School of Mages set.

# Version 3.139 - (April 20, 2021)
**Changes in card database:**
* Added from sets World Championship Decks 1997, 1998, 1999, 2000, 2001, 2002, 2003, 2004 sets.
* Removed card with ID: 51275 Sarkhan, the Dragonspeaker Emblem [Token] being duplicate.
* Removed card with ID: 51276 Sorin, Solemn Visitor Emblem [Token] being duplicate.

# Version 3.138 - (April 2, 2021)
**Changes in card database:**
* Added San Diego Comin-Con cards 2013-2019.

**Fixed bugs:**
* Added missing League Tokens expansion symbol.

# Version 3.137 - (April 1, 2021)
**Changes in card database:**
* Added League tokens from 2012-1017.

# Version 3.136 - (March 31, 2021)
**Changes in card database:**
* Added all cards from Magic Premier Shop 2005-2011.

# Version 3.135 - (March 30, 2021)
**Fixed bugs:**
* Fixed rendering the mana cost of Expansion/Explosion.
* Added some more expansion symbols for old exotic sets.

# Version 3.134 - (March 29, 2021)
**Changes in card database:**
* Added missing cards from Judge Gift sets from 1998 - 2021.

# Version 3.133 - (March 26, 2021)
**Changes in card database:**
* Removed card 34542 Bird from Invasion set being duplicate.
* Added all Magic Player Rewards cards.

# Version 3.132 - (March 23, 2021)
**Changes in database:**
* FNM cards moved to a separate Friday Night Magic set.
* Added missing FNM 2017/2018 cards.
* Removed FNM card Artisan of Kozilek [2011 Foil] with ID: 29233 being duplicate.
* Removed FNM card Jace's Ingenuity [2012 Foil] with ID: 29779 being duplicate.

# Version 3.131 - (March 21, 2021)
**Changes in card database:**
* Added Time Spiral Remastered set cards, promos and tokens.
* Removed duplicate cards:
Bird (674) - Khans of Tarkir Duplicate Token
Spirit (7415) - Khans of Tarkir Duplicate Token
Warrior (1) (8787) - Khans of Tarkir Duplicate Token
Warrior (2) (8787) - Khans of Tarkir Duplicate Token
Vampire (10990) - Khans of Tarkir Duplicate Token
Zombie (9146) - Khans of Tarkir Duplicate Token
Goblin (3115) - Khans of Tarkir Duplicate Token
Bear (616) - Khans of Tarkir Duplicate Token
Angel [SC] (809) - removed MPR 2004 Token

# Version 3.130 - (March 8, 2021)
**Changes in card database:**
* Added Historic Anthology 4 set cards.
* Added Zendikar Rising Minigames cards.
* Added Zendikar Rising Substitution cards.
* Added Zendikar Rising Art Series cards.

# Version 3.129 - (March 8, 2021)
**Changes in card database:**
* Added Core Set 2020 Promo cards.

# Version 3.128 - (March 7, 2021)
**Changes in card database:**
* Added Battle for Zendikar Standard Series, Ixalan Standard Showdown, Core Set 2019 Standard Showdown cards.
* Added Commander 2011 Launch Party cards.
* Added Archenemy Promotional Schemas.
* Added Planechase Promotional Planes.
* Added Planechase Anthology Planes.
* Added Ixalan Treasure Chest cards.
* Added Modern Horizons Art Series cards.

# Version 3.127 - (March 6, 2021)
**Changes in card database:**
* Added Theros, Born of the Gods, Journey into Nix Hero's Path cards.

# Version 3.126 - (March 6, 2021)
**Changes in card database:**
* Added Magic Origins, Fate Reforged, Magic 2015 Clash Pack cards.
* Added Ravnica Allegiance, Guilds of Ravnica Weekend cards.
* Added Coldsnap Theme Decks cards.

# Version 3.125 - (March 5, 2021)
**Changes in card database:**
* Added Zendikar Rising Commander tokens.
* Added Commander 2019, Commander 2018, Commander 2017, Commander 2016, Commander 2015, Commander 2014, Commander 2013, Commander's Arsenal, Commander 2011 oversized cards.

# Version 3.124 (March 4, 2021)
**Changes in card database:**
* Added Rinascimento set cards.

# Version 3.123 (March 3, 2021)
**Changes in card database:**
* Added Foreign Black Border set cards.

# Version 3.122 (March 1, 2021)
**Changes in card database:**
* Added Kaldheim commander set cards and tokens.

# Version 3.121 (February 25, 2021)
**Changes in card database:**
* Added Kaldheim set cards, promos and tokens.
* Added Ravnica Allegiance promos.
* Added War of the Spark promos.
* Updated Comprehensive Rules.

# Version 3.120 (February 9, 2021)
**Changes in card database:**
* Added 5 Commander 2020 oversized cards, 1 token and 2 punchcards.
* Added missing promos from
- Torment
- Worldwake
- Rise of Eldrazi
- Scars of Mirrodin
- Mirrodin Besieged
- New Phyrexia
- Innistrad
- Dark Ascension
- Avacyn Restored
- Magic 2013
- Return to Ravnica
- Gatecrash
- Dragon's Maze
- Magic 2014
- Theros
- Born of the Gods
- Journey into Nyx
- Conspiracy
- Magic 2015
- Unstable
- Modern Horizons
- Battlebond
- Khans of Tarkir
- Fate Reforged
- Dragons of Tarkir
- Magic Origins
- Battle for Zendikar
- Oath of the Gatewatch
- Shadows over Innistrad
- Hour of Devastation
- Eldritch Moon
- Kaladesh
- Aether Revolt
- Amonkhet
- Ixalan
- Rivals of Ixalan
- Dominaria
- Core Set 2019
- Guilds of Ravnica

**Fixed bugs:**
Low, Market and High Prices are taken from TCG Player instead of using "smart average" which skews the prices granted there is autographed card.

# Version 3.119 (December 28. 2020)
**Fixed bugs:**
* Fixed TCG Player batch price import raising error 'Cannot download file.'

# Version 3.118 (December 27, 2020)
**Changes in card database:**
* Added cards from Pro Tour Collector Set.

# Version 3.117 (December 26, 2020)
**Changes in card database:**
* Added cards from Hachette UK (PHUK) set.

# Version 3.116 (December 26, 2020)
**Changes in the card database:**
* Added cards from Arena Beginner Set.
* Added cards from Rivals Quick Start set.

**Fixed Bugs:**
* Fixed eBay card price lookup urls.

# Version 3.115 (December 22, 2020)
**Fixed bugs:**
* Fixed "Resource ED_THB not found" error while filtering for editions in Filter dialog.

# Version 3.114 (December 16, 2020)
**Changes in the application:**
* Updated TCG Player batch prices import algo.

**Changes in the card database:**
* Added Kaladesh Remastered set cards.
* Added Amonkhet Remastered set cards.
* Added Zendikar Rising Commander set cards.
* Added Commander Legends Commander Decks, Borderless Planeswalkers, Etched Foil Cards, Extended Art, Buy a Box, Promos, Token cards.

**Fixed bugs:**
* Choices for Options | Prices are not preserved.

# Version 3.113 (November 17, 2020)
**Changes in the card database:**
* Added Commander Legends set cards.
* Added information about about more than 1000 card cycles (both mana and rarity cycles). The information is visible in Rules panel.
* More than 100'000 tags assigned to cards to ornament them with abilities, keywords, mechanics, characteristics and terms.
* Added support for visualize the Lore Pair cards.

# Version 3.112 (September 28, 2020)
**Changes in the card database:**
* Added The List set cards.
* Added Zendikar Rising Commander set cards.
* Added Zendikar Rising Expeditions set cards.
* Added Signature Spellbook: Chandra set cards.
* Added Secret Lair: Ultimate Edition set cards.
* Added Commander 2020 FAQ card notes.
* Added FAQ Notes for over 3000 cards.

# Version 3.111 (August 1, 2020)
**Changes in the card database:**
* Added Salvat 2011 set cards.

# Version 3.110 (July 27, 2020)
**Changes in the card database:**
* Completed Signature Spellbook: Chandra set cards.
* Update Double Masters with more spoiler cards.
* Added Core Set 2021 Tokens.
* Added Love Your Local Game Store promos.
* Added Salvat 2005 set cards.

# Version 3.109 (July 22, 2020)
**Changes in the card database:**
* Added Jumpstart set cards and Front Cards and Arena Exclusive cards.

# Version 3.108 (July 20, 2020)
**Changes in the card database:**
* Added Core Set 2021 set cards.
* Added Double Masters set cards.
* Added Magic Online Theme Deck set cards.
* Added Secret Lair Ultimate Edition cards and tokens.
* Updated Comprehensive Rules.
* Updated to latest Oracle card rules.
* Updated to latest Banned & Restricted rules.

# Version 3.107 (June 7, 2020)
**Changes in the card database:**
* Added Magic Online Theme Deck cards and tokens.

# Version 3.106 (May 31, 2020)
**Changes in the card database:**
* Added Secret Lair Drop set cards and tokens.

# Version 3.105 (May 19, 2020)
**Changes in the card database:**
* Added Historic Anthology 1 set cards.
* Added Historic Anthology 2 set cards.
* Added Historic Anthology 3 set cards.
* Added Signature Spellbook: Chandra spoiler cards.
* Added all 1694 Mystery Booster non playtest cards.

# Version 3.104 (May 6, 2020)
**Changes in the card database:**
* Added Defeat a God and Battle the Horde challenger deck set cards.
* Added Battlebond tokens.
* Added Explorers of Ixalan token.
* Added missing Brisela, Voice of Nightmares to From the Vault: Transform set.

# Version 3.103 (April 25, 2020)
**Changes in the card database:**
* Added Commander 2015 tokens.
* Added Battle for Zendikar tokens.
* Added Magic Origins tokens.
* Added Modern Masters 2015 Edition tokens.
* Added Dragons of Tarkir tokens.
* Added Fate Reforged tokens.
* Added Java VS Chandra token.
* Added Elves VS Goblins tokens.
* Added Garruk VS Liliana tokens.
* Added Divine VS Demonic tokens.
* Added Commander 2014 tokens.
* Added Khans of Tarkir tokens.
* Added Magic 2015 tokens.

# Version 3.102 (April 20, 2020)
**Changes in the card database:**
* Added Ikoria: Lair of Behemoths tokens.
* Added Commander 2017 tokens.
* Added Hour of Devastation tokens.
* Added Archenemy: Nicol Bolas Tokens tokens.
* Added Commander Anthology tokens.
* Added Amonkhet tokens.
* Added Mind VS Might tokens.
* Added Modern Masters 2017 Edition tokens.
* Added Aether Revolt tokens.
* Added Planechase Anthology tokens.
* Added Commander 2016 tokens.
* Added Kaladesh tokens.
* Added Conspiracy: Take the Crown tokens.
* Added Eldritch Moon tokens.
* Added Eternal Masters tokens.
* Added Shadows over Innistrad tokens.

# Version 3.101 (April 19, 2020)
**Changes in the application:**
* Added support for additional formats:
- Commander 1v1
- Pioneer
- Freeform
- Frontier
- Old School 94
- Old School 95
- Old School 96
- Premodern
* Formats Vanguard Extended, Vanguard Classic replaced Vanguard Modern, Vanguard Legacy, Vanguard Vintage.

# Version 3.100 (April 17, 2020)
**Changes in the card database:**
* Added Ikoria: Lair of Behemoths set cards.

# Version 3.99 (April 14, 2020)
**Changes in the card database:**
* Added Commander 2020 set cards.
* Added all Card of the Day card notes.
* Added new lexicon definitions for cards.
* Spell checked all card names, rules and flavor texts.
* Added tokens from the following sets:
- Commander 2020
- Guilds of Ravnica
- Guilds of Ravnica Guild Kits
- Ultimate Masters
- Commander Anthology Volume II
- Core Set 2019
- Ravnica Allegiance
- Ravnica Allegiance Guild Kits
- War of the Spark
- Guilds of Ravnica Mythic Edition
- Ravnica Allegiance Mythic Edition
- War of the Spark Mythic Edition
- Commander 2018
- Dominaria
- Masters 25
- Rivals of Ixalan
- Unstable
- Iconic Masters
- Merfolks VS Goblins
- Ixalan

# Version 3.98 (March 11, 2020)

**Changes in the application:**
* The Missing Set Cards report is now sorted by collector number (instead of card name).

**Changes in the card database:**
* Added Unsanctioned set cards.
* Updated embedded comprehensive rules.
* Added latest Forge, Wagic set cards.

# Version 3.97 (January 21, 2020)

**Changes in the card database:**
* Added Theros: Beyond Death set cards.

# Version 3.96 (January 18, 2020)

**Changes in the application:**
* Added support for importing Deckbox.org inventories.

**Changes in the card database:**
* Time Spiral Timeshifted cards isolated in a separate set of theirs.

# Version 3.95 (December 28, 2019)

**Changes in the card database:**
* Added Ultimate Masters: Box Toppers set cards.

**Version 3.94 (December 27, 2019)**

**Changes in the application:**
* Added artist notes displayable in rules pane.

**Changes in the card database:**
* Added Mystery Booster Playtest Cards set cards.

# Version 3.93 (December 25, 2019)

****Changes in the card database:****
* Added Gift Pack 2017 set cards.
* Added Gift Pack 2018 set cards.
* Added Ravnica Allegiance Guild Kits set cards.


# Version 3.92 (December 23, 2019)

****Changes in the application:****
* Added MTGO, MTGA, Duels as new Print Type options when classifying cards in your collection.

****Changes in the card database:****
* Added Game Night 2019 set cards.
* Added Ravnica Allegiance Mythic Edition set cards.
* Added Wars of the Spark Mythic Edition set cards.
* Updated mythic editions with high-quality card art.
* Added information about the planes of the cards in an edition. https://github.com/gaddlord/mtg.studio/discussions/310

# Version 3.91 (November 19, 2019)

**Changes in the card database:****
* Added better quality card art for Conspiracy: Take the Crown, Core Set 2019, Throne of Eldraine.
* Updates for the lately banned cards.

****Fixed bugs:****
* Fixed application halting when finishing importing mtgstudio.collection

# Version 3.90 (November 17, 2019)

**Changes in the application:**
* Added Excel-alike Conditional Formatting of cards in card pool, deck and collection.
* Added Export to PDF of the card pool, decks, and collection.

**Changes in the card database**:
* Added support for looking up card prices for more some more sets (like Colletor's Edition).
* Updated Comprehensive Rules to the latest from October 8, 2019.

**Fixed bugs:**
* Fixed access violation error when filtering by Blocks
* Fixed M20 cards to show WAR card art.

# Version 3.89 (October 14, 2019)

**Changes in the card database:**
* Added Throne of Eldraine set cards.

# Version 3.88 (August 19, 2019)

**Changes in the card database:**
* Added Signature Spellbook: Gideon set cards.

# Version 3.87 (July 21, 2019)
**Changes in the card database:**
**Changes in the card database:**

* Added Modern Horizons set cards.

# Version 3.86 (July 15, 2019)

**Changes in the card database:**
* Added Core Set 2020 set cards.

# Version 3.84 (May, 3 2019)

**Changes in the card database:**
* Added War of the Spark set cards.

# Version 3.83 (February 27, 2019)

**Fixed bugs:**
* Fixed Add to Collection feature when in Deck from Collection mode.
* Reduced memory footprint.

# Version 3.82 (February 18, 2019)

**Changes in the application:**
* Added Deck Combos report showing which combos you have in the deck and which ones you might have if you add an extra card of the same deck color.

**Fixed bugs:**
* Fixed Import Prices feature.
* Removed memory leaks.

# Version 3.81 (January 29, 2019)

**Changes in the card database:**
* Added support for Guilds of Ravnica Guild Kits set cards.

# Version 3.80 (January 22, 2019)

**Changes in the card database:**
* Added support for Commander Anthology Volume II set cards.

# Version 3.79 (January 21, 2019)

**Changes in the card database:**
* Added support for Ravnica Allegiance set cards.

# Version 3.78 (January 19, 2019)

**Changes in the card database:**
* Added support for Game Night set cards

# Version 3.77 (January 14, 2019)

**Changes in the card database:**
* Added support for Ultimate Masters set cards.

# Version 3.76 (October 28, 2018)

**Changes in the application:**
* Added support for Quick Prices (Low, Medium, High and Average Foil player prices) from TCG Player.

# Version 3.75 (October 23, 2018)

**Changes in the card database:**
* Added support for Mirrodin Pure VS New Phyrexia set cards.

#Version 3.74 (October 20, 2018)

**Changes in the card database:**
* Added support for Global Series: Jiang Yanggu and Mu Yanling set cards.

# Version 3.73 (October 16, 2018)

**Changes in the card database:**
* Added support for Guilds of Ravnica Mythic Edition set cards.

# Version 3.72 (October, 15 2018)

**Changes in the card database:**
* Added support for Commander 2018 set cards.

**Fixed bugs:**
* Fixed some card rules were not displayed correctly in case they have tap symbol in mechanics.

# Version 3.71 (October 12, 2018)

**Changes in the application:**
* Removed ABU Games batch prices since they are not supported any more by the card store.
* Added support for Brawl format in Deck Legality and sowing it in rules panel.

**Changes in the card database:**
* Added support for Guilds of Ravnica set cards.

**Fixed bugs:**
* Fixed to display all similar cards rather than just one.

# Changes in the application:
* Removed ABU Games batch prices since they are not supported any more by the card store.
* Added support for Brawl format in Deck Legality and sowing it in rules panel.

Changes in the card database:
* Added support for Guilds of Ravnica set cards.

**Fixed bugs:**
* Fixed to display all similar cards rather than just one.

**Changes in the card database:**
* Added support for Core Set 2019 set cards.

# Version 3.69 (June 18, 2018)

**Changes in the card database:**
* Added support for Signature Spellbook: Jace set cards.

# Version 3.68 (June 4, 2018)

**Changes in the application:**
* Added Mana Production to Statistics.
* Added Power Analyzer to Statistics.

**Changes in the card database:**
* Added support for Battlebond set cards.
* Added support for Elves VS Inventors set cards.
* Added support for Explorers of Ixalan set cards.

# Version 3.67 (May 15, 2018)

**Changes in the application:**
* Added faster memory allocation manager.

**Fixed bugs:**
* Fixed issue with reported missing license.key file in case the collection is upgraded from 32 to version 366.
* Fixed issue in visualizing tooltips for some mechanics in the rules panel.

# Version 3.66 (May 12, 2018)

**Changes in the application:**
* Added Price Low and Price High columns to the collection with Buyers and Sellers prices.

**Changes in the card database:**
* Added support for Dominaria set cards.

**Fixed bugs:**
* Fixed TCG Player batch import prices.

# Version 3.65 (March 14, 2018)

**Changes in the application:**
* New Card Quantities report added to track excessive quantities of cards regardless in which edition they were reprinted.

**Changes in the card database:**
* Added support for Masters 25 set cards.
* Added support for Amonkhet Invocations set cards.
* Added support for Iconic Masters cards in MTG Online.

**Fixed bugs:**
* Fixed TCG Player prices update was not importing prices.
* Fixed Update prices to put a proper price even if the remote inventory has 0 quantity.

# Version 3.64 (March 6, 2018)

**Changes in the application:**
* Sorting cards by Color will follow the W, U, B, R, G, M, C, L order instead of alphabetical one.

**Changes in the card database:**
* Added support for Iconic Masters set cards.

**Fixed bugs:**
* Removed unnecessary Rowen from Fallen Empires.

# Version 3.63 (February 18, 2018)

**Changes in the card database:**
* Added support for Archenemy: Nicol Bolas set cards.
* Removed Magic Gear "set".
* Removed Packs & Boxes "set".

# Version 3.62 (February 15, 2018)

**Changes in the card database:**
* Added support for Merfolk VS Goblins set cards.

# Version 3.61 (February 13, 2018)

**Changes in the card database:**
* Added support for Commander 2017 set cards.

# Version 3.60 (February 9, 2018)

**Changes in the application:**
* Enhanced Starting Hand tool with support for Mulligan, Draw, Draw All, Ante Cards, Moving cards between zones and choosing starting hand size and number of shuffles.
* Support for multiple new filter operators was added to both Filter Row and Advanced Filter.
* Support for tokenized editing of AND, OR and NOT filter fields.
* Added rules tooltips showing description of new 300 keyword actions, keyword abilities, and ability words.
* Added "Manual Download" option for the auto updater to download and install newer version of MTG Studio manually.

**Changes in the card database:**
* Added support for Commander Anthology set cards.

**Fixed bugs:**
* Fixed the batch import of TCG Player prices.
* Fixed access violation error when typing in the filter bar of the card pool.
* Implemented sorting of collector numbers which include letters (e.g. 126a/290) to be sorted properly.
* Fixed bug in calculating Trimmed Mean when the deck does not contain cards.

# Version 3.59 (January 10, 2018)

**Changes in the card database:**
* Added support for Rivals of Ixalan set cards.


# Version 3.58 (January 1, 2018)

**Changes in the card database:**
* Added support for Welcome Deck 2017 set cards.

# Version 3.57 (December 31, 2017)

**Changes in the card database:**
* Added support for Unstable set cards.

# Version 3.56 (December 16, 2017)

**Changes in the card database:**
* Added support for From the Vault: Transform set cards.

# Version 3.55 (December, 5 2017)
**Changed in the interface:**
* Added support for https://en.wikipedia.org/wiki/Truncated_mean (aka Truncated) mean in Advanced Statistics of decks.

**Changes in the card database:**
* Added support for Ixalan set cards.

# Version 3.54 (July 17, 2017)

**Changes in the card database:**
* Added support for Hour of Devastation set cards.

# Version 3.53 (May 22, 2017)

**Changes in the card database:**
* Added support for Amonkhet set cards.

# Version 3.52 (April 23, 2017)

**Changes in the card database**:
* Added support for Mind VS Might set cards.

**Changes in the card database:**
* Planned adding support for Mind VS Might set cards.

**Fixed bugs:**
* Fixed the corruption in the 3.51 installer.

# Version 3.51 (April 18, 2017)

**Changes in the card database:**
* Added support for Modern Masters 2017 Edition set cards.

**Fixed bugs:**
* Fixed error in calculating descriptive statistics on a deck with only 1 card without power/toughness. "Access violation at address 0152ED3D in module 'mtgstudio.exe'. Read of address 00000000."
* Fixed "Resource ED_KLD_C not found."
* Fixed attempt to save a new deck in Desktop folder resulted in saving the deck in My Documents. Now it should be in Desktop folder.
* Fixed loading of the card art. Previously not working due to Dropbox not supporting public folders any more.
* Default alignment for Edition Name column in Decks grid to be left. Default size also changed to 100 pixels.
* Added leading zeros to collection numbers of the latest editions which have it (e.g. 1/67 is now 001/067 for Elspeth VS Kiora set)
* Fixed alternative edition abbreviations to contain all values known to be used by various software.

# Version 3.50 (February 15, 2017)

**Changes in the application:**
* Added descriptive statistics to deck cards.

**Changes in card database:**
* Added support for Aether Revolt set cards.
* Added better card art images for Kaladesh, Eldritch Moon, and Eternal Masters set cards.

**Fixed bugs:**
* Fixed "Resource ED_MS2 not found." error.

# Version 3.49 (December 5, 2016)

**Changes in the interface:**
* Added Cards | Copy | Copy Card Name command which adds the first selected card card name in the clipboard.
* Added Online | Google Images menu allowing you to search for the card art of the selected card in Google Images.

**Changes in card database:**
* Added support for Planechase Anthology, Commander 2016 set cards.
* Updated Banned & Legality rules.
* Added ability to build decks with Kaladesh, Kaladesh Inventions cards in MTG Online 3 deck format.

# Version 3.48 (November 18, 2016)


* Removed support for the .tinydeck deck format since it has not been used by any user the last 18 months
* Card art is now streamed through mtgstudio.com in order to bypass corporate firewalls disallowing dropbox usage.

**Changes in the interface:**
* Added Options | Internet Authentication screen allowing to provide basic authentication Internet credentials and pass through corporate web gateways such as McAfee Web Gateway.
* Added ability to sort the editions by release date in the Filter dialog by adding the expansion symbol column.
* Added support for Special rarity cards filtering (such as Kaladesh Invitations).

**Changes in the card database:**
* Added Kaladesh Inventions set cards.
* Added ability to build decks with From the Vault: Lore cards in MTG Online 3 deck format.
* Updated legality to reflect the Kaladesh roll-in and Magic Origins roll-out in Standard.
* Add cards with color L (Land), A (Artifact) and C (Character) would be listed as N (Colorless).
* Added better card art images for Ugin's Fate set cards.

**Fixed bugs:**
* Fixed "Access violation at address XXXXXX in module 'mtgstudio.exe'. Read of address 00000000. at TXMLDocument.SetPrologValue"

# Version 3.47 (October 3, 2016)

**Changes in the application:**
* Added "TCG Player Aggregated" price provider which returns Low, Average, High, Foil Average card prices from TCG Player.

**Changes in the interface:**
* Improved Shadows over Innistrad, Oath of Gatewatch, Zendikar Expeditions, Battle for Zendikar, Modern Masters 2015 Edition, From the Vault: Angels, From the Vault: Twenty card art quality.

**Changes in the card database:**
* Added Kaladesh set cards.
* Added Nissa VS Ob Nixilis set cards.
* Added Conspiracy: Take the Crown set cards.
* Added From the Vault: Lore set cards.
* Added ability to build decks with Welcome Deck 2016, Eternal Masters cards in MTG Online 3 deck format.
* Updated the Oracle rules.
* Added draft notes for additional 2250 cards.
* Added support for 23 additional Wagic the Homebrew set cards.

**Fixed bugs:**
* Fixed "Access violation at address XXXXXX in module 'mtgstudio.exe'. Read of address 00000000. at TdmDecker.UpdatePrices$3$ActRec.$2$Body$8$ActRec.$2$0$"
* Fixed cards having an ability to be color coded based on card color or rarity.
* Fixed Statistics | Rarity tab was giving an error.
* Fixed the set breakdowns by color and rarity to be accurate.
* Fixed the Buy button for TCG Player cards to redirect correctly.

# Version 3.46 (July 20, 2016)

**Changes in the card database:**
* Added support for cards from Eldritch Moon set.

# Version 3.45 (June 20, 2016)

**Changes in the interface:**
* Added integrated Comprehensive rules available as tooltips in Rules panel.
* Help | Game Rules will display the Magic comprehensive rules in a printable form and would not require Internet in order to work.

**Changes in the card database:**
* Added support for Eternal Masters set cards.
* Added latest Happy Holidays, Grand Prix, Resale, Judge Gift promotional cards.

# Version 3.44 (April 25, 2016)

**Changes in the card database:**
* Added support for Welcome Deck 2016 cards.

#Version 3.43 (April 20, 2016)

**Changes in the card database:**
* Added support for Shadows over Innistrad cards.

# Version 3.42 (February 29, 2016)

**Changes in the interface:**
* Improved Register window.
* Added new screen for switching on/off price providers from Tools | Options | General | Prices.
* Added refresh button in bottom corner of Prices panel.
* Startup screen how can be dragged around the screen.

**Changes in the card database:**
* Added cards from Blessed VS Cursed set.
* Added Magic 2011, Commander 2013, Khans of Tarkir, Magic 2015 card release notes.

# Version 3.41 (February 10, 2016)

**Changes in the interface:**
* Added Colorless mana to Manalyzer, Mana Breakdown, and Mana Slots in deck statistics.
* Added Colorless mana to File|Open deck preview.

**Changes in the card database:**
* Added support for Commander 2015 set cards.
* Added missing Magic Origins cards with collector number between 273-288.
* Magic 2015 is not legal in Standard any more. Update legality.
* Added ability to build decks with Oath of Gatewatch cards in MTG Online 3 deck format.
* Updated hundreds of Oracle&trade; rules due to switch from generic to colorless mana.
* Added draft card notes for 2500+ cards.

**Fixed bugs:**
* Fixed "No such table CollectionCards." error.
* Fixed "Resource XXX not found." errors.

# Version 3.40 (January 18, 2016)


Changes in the application:
* Added support for colorless mana.

Changes in the card database:
* Added cards from Oath of Gatewatch set.
* Added cards from Deck Duels: Anthology set. 


# Version 3.39 (Janurary 1, 2016)
Postby gaddlord » 20 Dec 2020, 22:21

Changes in the card database:
* Added cards from Zendikar VS Eldrazi set.

# Version 3.38 (October 22, 2015)

Changes in the card database:
* Added cards from Ugin's Fate set.

# Version 3.37 (October 20, 2015)

Changes in the card database:
* Added cards from Zendikar Expedition set.

# Version 3.36 (October 18, 2015)

Changes in the interface:
* Added Expansion Symbols column to Card Pool, Decks, and Collection.

Changes in the card database:
* Added support for Battle for Zendikar set cards.
* Added support for From the Vault: Angels set cards.
* Added card specific FAQ for Fate Reforged and Dragons of Tarkir set cards.
* Added support for building decks with the latest Forge supported sets.

Fixed bugs:
* Fixed issue generating $C000005 error.


# Version 3.35 (August 14, 2015)


Changes in the application:
* Added support for building MTG Online 3 decks with Modern Masters 2015, Tempest Remastered, Dragons of Tarkir set cards.
* Added prevention of running MTG Studio twice.
* MTG Studio passed Windows 10 compatibility test

Changes in the interface:
* Sorting is now case insensitive.
* Made the Shift+Del key combination in Preview delete physically from disk instead of sending to Recycle Bin.

Changes in the card database:
* Added cards from Magic Origins set.
* Added cards from Modern Masters (2015) set.
* Added support for building MTG Online 3 decks with Modern Masters 2015, Tempest Remastered, Dragons of Tarkir set cards.
* Updated the latest Oracle rules.

Fixed bugs:
* Fixed search in the card grids to be `infix` (contains) instead of `prefix` (start with).
* Fixed Card Pool Filter abilities were not removed.
* Fixed more than 80 memory leaks.

#  Version 3.34 (May 4, 2015)

****Changes in the card database:****
* Added cards from Tempest Remastered set.

#  Version 3.33 (April 9, 2015)

**Fixed bugs:**
* Fixed adding cards to deck or collection raises assertion error.

#  Version 3.32 (April 8, 2015)

**Changes in interface:**
* Added status bar and Windows taskbar progress indicator for lengthy operations.

**Fixed bugs:**
* Fixed search box causing MTG Studio to halt.

#  Version 3.31 (April 6, 2015)

**Changes in interface:**
* Made the status bar with the card counts more descriptive.

**Fixed bugs:**
* Fixed access violation errors while loading card art and prices.
* Fixed 16 memory leaks.
* Fixed Tools | Gatherer links to be working with the latest Gatherer website.
* Fixed saving the Decks selected editions in filter dialog.
* Fixed a bug when holding down button the application to freeze.

#  Version 3.30 (March 29, 2015)

**Changes in the card database:**
* Added cards from Dragons of Tarkir set.
* Updated all Oracle card rules.
* Updated all edition release dates, design team, development team and added pre-release dates and art directors.
* Added support for building Wagic the Homebrew decks with the latest sets.
* Added support for building Forge decks with the latest sets.

**Changes in installation:**
* Added Commander 2014 decks in MTG Online.txt file format.
* Decreased installer size by 3.8 MB by removing third party libraries.

**Fixed bugs:**
* Fixed more than 100 memory leaks.

#  Version 3.29 (March 1, 2015)

**Changes in the card database:**
* Added Elspeth VS Kiora set cards.
* Added Fate Reforged tokens.
* Improved Speed VS Cunning card art.
* Added ability to build Magic Workstation decks with Fate Reforged and Face the Hydra cards.

**Changes in the interface:**
* Added support for Similar Cards in rules panel.
* Added Tools | Backup Collection feature.
* Finalized the ability to change Font Size.

**Changes in installation:**
* Added 130 pre-constructed and Word Championship decks in .mwDeck Magic Workstation format.

**Fixed bugs:**
* Fixed JPEG#53 error when dragging Fate Reforged cards into deck or collection

#  Version 3.28 (January 16, 2015)

**Changes in the card database:**
* Added cards from Fate Reforged set.
* Added latest FNM cards.
* Fixed some Oracle™ rules

**Fixed bugs:**
* Added missing application icon.
* Fixed - RTR listed as Standard.
* Fixed missing application icon.

#  Version 3.27 (January 8, 2015)

**Fixed bugs:**
* Fixed critical "Access violation,program terminated. LastCP is 'RF'" problem on start.
* Fixed critical "This application will terminate. Error: $0000H7" which shows after 5-10 minutes of use.
* Fixed critical "Cannot enable jump list feature on the current OS" on start.

#  Version 3.26 (January 7, 2015)

**Changes in the application:**
* New online activation and registration methods. Now the application will activate its trial online and would require active Internet connection.
* MTG Studio can now run from non-Administrator Windows account.

**Changes in the card database:**
* Added some Face the Hydra cards.

**Changes in the interface:**
* Made consistent use of the Tahoma font in all MTG Studio windows.

**Changes in installation:**
* Decreased the executable size by 3 MB.

**Fixed bugs:**
* Fixed missing card prices.
* Fixed missing card prices in Buy At and Sell At screens.
* Disabled File|Minimize and File|Minimize to Tray menus when running on Wine or PlayOnMac under Mac OSX.
* Fixed - in some particular cases the card images were not loaded due to error 12057.
* Fixed - be able to use non-latin special characters registration names.

[Previous Version 2003-2014](Previous-Version-2003-to-2014).