# Version 3.224 (under development)

**Changes in application:**
* Added support for Arena deck format. [Issue 588](https://github.com/gaddlord/mtg.studio/issues/588) [Issue 810](https://github.com/gaddlord/mtg.studio/issues/810)
* Collector No column is now sorted by the X (as number part of "prefix X/Y suffix". For example we take 12 for the "U 012/350 Story Spotlight". [Issue 529](https://github.com/gaddlord/mtg.studio/issues/529)
* Reduced application size with 1 MB due to removal of some unsed code PNG resources replaced with SVG expansion symbols.
* Removed display of preview of a deck in the File | Open.
* Selecting a deck in File | Open now is super fast (since we do not display a preview).
* Removed Anti-boss Icon feature from Tools | Options | Interface.
* Added Help | Discord Channel menu to havigate to the support channel.
* The Event and Timestamp columns in Messages dialog do not auto-resize when the Messages dialog is resized.
* Removed useless Total CMC and Avg CMC from edition details displayed in Filter dialog.
* Added "Add Foil to Collection" to the popup menu in Card Pool and Deck.
* Reimplemented the machine fingerprint generation to not use WMI and only native API and registry for speed and reliability.
* Removed Donate page from the wiki and web site interface.
* Added Cards | Export | CSV with ability to export the collection to CSV with MTG Studio, Scryfall, TCG Player and MTG Online 3/Arena identifiers.
* Added ability to set a shortcut for Cards | Export | PDF and Cards | Export | CSV.
* Removed Export toolbar. Use Cards | Export menu instead.

**Changes in database:**
* Switched to using the official abbreviations in line with the Scryfall ones. [Issue 14](https://github.com/gaddlord/mtg.studio/issues/14)
* Fixed card names for EOE [Galaxy Foil Borderless Stellar Sights] previously listed as [Flaxy...].
* Added 1171 The List cards.

**Fixed bugs:**
* Fixed a small bug of Tools | Options | Collection's Condition layout.
* Fixed a bug where some of the Edition descriptions not having proper line ending.

For any previous changes check: [Previous Versions](https://github.com/gaddlord/mtg.studio/wiki/Previous-Versions)