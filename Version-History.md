# Version 3.231 (October 7, 2026)

**Changes in application:**
* Added six formats to deck legality checks and reports: Oathbreaker, Historic, Alchemy, Explorer, Timeless and Historic Brawl.
* Added a health check when your collection opens, with an automatic backup and an offer to restore it if the collection file is damaged.
* Added Price, Price Low and Price High columns to the CSV collection export.
* Added set symbols for The Big Score Promos and MagicFest 2026.
* Added set symbols for Reality Fracture, Reality Fracture Commander, The Zeta Set, The Hobbit, The Hobbit Eternal, Marvel's Spider-Man Eternal and Foundations Commander, and for Secrets of Strixhaven and Marvel Super Heroes.
* Fixed the "Record index out of range" error that appeared once the card database grew past 116,000 cards.
* Rebuilt the deck statistics charts (colors, rarity, card types, mana curve, mana production and power analyzer) on a new charting engine.

**Changes in database:**
* Added Secrets of Strixhaven, Secrets of Strixhaven Commander, Secrets of Strixhaven Mystical Archive, Marvel Super Heroes and Marvel Super Heroes Commander (about 2,700 new cards).
* Added Reality Fracture, Reality Fracture Commander, The Zeta Set, The Hobbit, The Hobbit Eternal, Marvel's Spider-Man Eternal, Foundations Commander and Modern Horizons 2 Timeshifts (about 1,900 new cards).
* Added the release notes, cycles, similar cards and trivia for the new sets, and profile links for new and recent artists.
* Reality Fracture and The Hobbit are now legal in Standard, Pioneer and Modern, and the banned and restricted lists match the current official ones.
* Added the official banned and restricted lists for the six new formats, plus the sets legal in each.
* Fixed the Pauper banned list being ignored, so cards like Cranial Plating, Frantic Search and Grapeshot no longer show as Pauper legal.
* Fixed Art Series cards and tokens showing as legal in constructed formats, and about 1,580 Art Series cards with doubled names such as "Chillerpillar/Chillerpillar".
* Fixed Teenage Mutant Ninja Turtles Eternal and Avatar: The Last Airbender Eternal pointing at the wrong block or edition.
* Removed card notes, combos and cycle entries that pointed at cards no longer in the database.
* Fixed the color of Zur the Enchanter and the spelling of the "For Mirrodin!" mechanic.
* The card database now rejects broken links between sets and their blocks, borders and symbols.

**Fixed bugs:**
* Fixed the most common crash, an error when closing the app or reopening a deck, which caused about three quarters of reported crashes.
* Fixed two crashes during shutdown (the update check and the built-in browser window).
* Fixed a crash in the format filter when the card database was missing MTG Arena information.
* Fixed a startup crash when the collection file is locked by cloud sync, antivirus or backup software; a clear message is shown instead.
* Fixed "out of resources" crashes when scrolling large card grids.
* Fixed a crash and a memory leak when loading collections saved in the old XML format.
* Fixed a crash importing MTGO decks without layout information.
* Fixed a memory leak each time deck legality was checked.
* Fixed Apprentice deck import failing on very large card quantities.
* Fixed copying to the clipboard sometimes failing.
* Fixed mana cost and color detection for some unusual cards, such as colorless and devoid cards.
* Fixed over 200 smaller bugs found in a full code review, including leaks, import errors and problems with some regional settings.
* Made the in-app update check safer.
* Crash reports sent from MTG Studio 3 are no longer lost when the email copy cannot be sent.

For any previous changes check: [Previous Versions](https://github.com/gaddlord/mtg.studio/wiki/Previous-Versions)