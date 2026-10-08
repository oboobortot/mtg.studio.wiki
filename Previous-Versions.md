# Version 3.231 (October 7, 2026)

**Changes in application:**
* Added six formats to deck legality checks and reports: Oathbreaker, Historic, Alchemy, Explorer, Timeless and Historic Brawl.
* Added a health check when your collection opens, with an automatic backup and an offer to restore it if the collection file is damaged.
* Added Price, Price Low and Price High columns to the CSV collection export.
* Added set symbols for The Big Score Promos and MagicFest 2026.
* Rebuilt the deck statistics charts (colors, rarity, card types, mana curve, mana production and power analyzer) on a new charting engine.

**Changes in database:**
* Added Secrets of Strixhaven, Secrets of Strixhaven Commander, Secrets of Strixhaven Mystical Archive, Marvel Super Heroes and Marvel Super Heroes Commander (about 2,700 new cards).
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

# Version 4.0 - MTG Studio for the web (September 14, 2026)

MTG Studio now runs in your browser at [mtg.studio](https://mtg.studio): build decks, manage collections and follow card prices from any computer, tablet or phone, with nothing to install. Your decks and collections live in your account and can be installed as an app that also works offline. This entry covers the development from June to October 6, 2026, including the updates released after the launch.

**Launch:**
* The new MTG Studio web app went live at mtg.studio on September 14, 2026, replacing the previous web site.
* Visitors who still had the old site cached are moved to the new app automatically, without clearing the browser cache.
* Rewrote the Home, Download and Screenshots pages around the web app ("Get started free", "Try the demo") and replaced the old screenshots with current ones. MTG Studio 3 remains available as the free Windows app.

**Changes in application - cards and search:**
* Added power search: type queries by color, type, mana value, rarity, power and toughness, with OR and "-" to exclude (for example `t:dragon c:r r:mythic`).
* Added color, rarity, card type and mana value filters on search results, with a Clear filters button.
* Added Advanced Search with a "legal in format" filter for more than 20 formats and a multi-select Set filter with set symbols, newest set first.
* Added sorting of results by name, mana value, price, set or rarity, with extra "then sort by" levels that are remembered.
* Added a table view for search results with a column chooser, saved column layouts, a page total, copying of the visible columns and your own color-coding rules for rows.
* Added a "unique printings" switch that shows each card once, and an "Owned only" switch that limits results to cards in your collections.
* Added Browse to explore the whole card pool, a Random card button, recent-search suggestions and the "/" key to jump to the search box.
* Added saved filter profiles and card bookmarks.
* Added export of search results to CSV, printable HTML, text, XML, Excel and PDF.
* Added a card detail window (from search, decks and collections) with rules text, abilities, combos, similar cards, reprint notes, cycles, other printings, format legality badges and the decks that use the card.
* Added curated card notes in the card detail, grouped by source (Card of the Day, reviews, rulings, trivia), each section collapsible.
* Added previous/next and arrow-key navigation, Copy card name, Flip for double-faced cards, Save image, and quantity, foil and signed choices when adding a card from the card detail.
* Added "Find on" links to Gatherer, Scryfall, TCGplayer, eBay and Google.
* Added colored mana symbols and ability icons across the app, and a floating full-card preview when hovering cards (with a size setting).
* Added an Abilities browser that lists every ability as a tree and finds the cards that have it.
* Added a Comprehensive Rules browser you can search by rule number or text.
* Added Sets, Set and Card pages: every set (sortable, with sub-sets, release dates, Standard, Pioneer and Modern filters and each set's most valuable card), each set's cards, and a page for every printing. They can be browsed without signing in.
* Card pages use the printed collector number in their address (for example "#1") and show the card's rules text; older links keep working.
* Card images now come from MTG Studio's own art library, and about 30,000 low-resolution card images were replaced with high-resolution scans.

**Changes in application - decks:**
* Added creating, renaming, duplicating, deleting, filtering and sorting decks, with color identity and card art on each deck tile, and a bar of recently opened decks.
* Added card search inside the deck, with +/-, playset, remove and move-between-boards controls, an "Owned only" mode for building from your collection and a filter for the cards in the open deck.
* Added drag and drop (also on touch screens) between mainboard, sideboard and search results; dragging near the top or bottom edge scrolls the page.
* Added deck cards grouped by type with card art, per-card prices and mainboard and sideboard values.
* Added deck import from plain text, Arena, MTGO (text, .dec and .dek), Magic Workstation and MTG Studio .deck files, and pasting a decklist into an open deck. Card names the database does not recognize are listed in a warning.
* Added deck export as plain text, Arena, MTGO, CSV, HTML and XML, plus a Share button.
* Added Deck Properties with format, author, version, comments and computed details such as archetype and legal formats, and a default-format setting.
* Added deck statistics: mana curve, colors, types, editions and rarity, a Mana Analyzer, a Power/Toughness Analyzer, mana sources compared with the colored mana needed, a per-turn mana curve and a deck strategy reading. Unrecognized cards are left out and counted.
* Added a draw probability calculator with a turn-by-turn table, and a sample hand draw.
* Added Deck Legality against more than 20 formats using the official banned and restricted lists, plus Mana Sources, Strategy and Advisor tools.
* Added Deck Availability (needed versus owned), Deck Combos and Set Availability (printings and the cheapest version of each card) reports.
* Added printable tournament registration sheets (modern, DCI 1999 and DCI 2021 layouts) and printable proxy sheets, with options to skip basic lands or the sideboard.
* Added locking a whole deck or single cards against accidental edits, and a Swap action that replaces a card while keeping its quantity and board.
* Added an "In collection" switch that marks a deck as physically built, so its cards count as in use in your collections.
* Added public deck pages: switch on "Public deck page" in Deck Properties to get a shareable read-only link showing the deck by type, with mana costs, colors, author, description and notes. Published decks show a "Public" badge.
* The "max copies of a card in a deck" setting applies everywhere you change quantities, with basic lands exempt.
* Added a "Saving... / Saved" indicator, and reloading a deck page reopens the deck you had open.

**Changes in application - collections:**
* Added collections with card count and value on each, filtering and sorting, a portfolio summary and a statistics panel.
* Added filtering, sorting and grouping of a collection's cards by color, rarity, type or edition, with card art thumbnails.
* Added foil, signed and the full set of condition grades from MTG Studio 3, plus a card edit window for location, notes, needed, excess and target quantities, buy and sell prices, group and print type.
* Added batch updates of selected cards, moving cards to another collection and adding cards to a deck from a collection.
* Added pasting a card list (adds the newest printing of each card) and importing CSV (including Deckbox, MTGO and Essential Magic), Magic Assistant XML and MTG Studio files.
* Added CSV export and a one-click backup of all collections to a file.
* Added Card Quantities, Missing Set Cards (with percent complete), Completion (every edition at a glance), Combos from Collection and Browse Sets reports.
* Added a collection health check that finds problem rows and can purge obsolete or zero-quantity entries.
* Added an "In decks" badge showing how many copies your built decks use, with a warning when you own fewer.
* Added a setting for the default condition and foil of newly added cards.
* Added card scanning: point your camera at a card or drop in a photo to identify it and add it to a collection. Recognition was rebuilt from the refreshed card images in September and now picks the right card first noticeably more often.

**Changes in application - prices:**
* Added TCGplayer prices, refreshed nightly, on every card, deck and collection; bogus "high" prices from fake listings are filtered out.
* Added a collection Value report with total value, value by rarity, top cards and a condition-adjusted total, plus price-trend arrows and price-band coloring on collection rows.
* Added a Prices dialog that sets buy or sell prices for selected cards to a fixed amount, a percentage of market price or market price.
* Added a price history chart in the card detail.
* Added a price Watchlist with trend arrows and per-card alert thresholds, and "Watch price" in the card detail.

**Changes in application - playtest:**
* Added a playtest table for solo goldfishing or local hot-seat play with 1 to 4 seats: drag and drop, all game zones, tokens, counters, combat with common keywords, dice and coins, undo/redo, and saving to resume later.
* Added Commander, Two-Headed Giant and Free-for-all, Planechase, Archenemy and Vanguard, ante and range of influence.
* Added London and Paris mulligans and pre-game setup for sideboards, companions and cards that begin in play.
* Added double-faced and split cards, Level up, aura target checks and legend and world rule reminders.

**Changes in application - account, sync and offline:**
* Added MTG Studio accounts: sign in with your username or email, with "Forgot your password?" (a code sent by email) and clear password rules on sign-up.
* Added a guest demo with the full card database, sets, prices, the feedback board and a sample 60-card burn deck, no account needed.
* Added use of the installed app offline: your last saved decks and collections stay readable, and changes made offline are kept on your device and sync when you reconnect.
* Changes made on another device show up when you return to the tab, and every few minutes while it is open.
* Added "Sign out everywhere else" (Settings, Your data and privacy) to end your sessions on all other devices.
* Added cloud backups of your collections.
* Added "Download my data" and "Delete my account" with a 30-day grace period to change your mind.
* Added a notifications center for announcements, which you can archive.
* Added Settings for font size, maximum copies per card, default deck format, card art, preview size, collection defaults and clearing cached data.
* Added an optional, opt-in choice for privacy-friendly usage statistics, explained on the Legal page.
* When a new version is released, the app updates itself right away unless you are typing, have a dialog open or have unsynced offline edits.
* Server error messages include a short reference code you can quote when reporting a problem.

**Changes in application - sharing, feedback and support:**
* Added a public Feedback board to report bugs and suggest features, with voting, comments, shareable links and search.
* Added a Support page with the free-forever promise, supporter tiers, credits and pre-registration for owners of older MTG Studio licenses, and supporter badges on the Feedback board.
* Added better link previews when MTG Studio pages are shared on social media and in chat apps.
* Unknown addresses show a "Page not found" page with links back home and to the sets.

**Changes in application - interface, languages and accessibility:**
* Added a navigation bar that is always visible: a floating bar on desktop and bottom tabs on phones, with phone-friendly windows that slide up from the bottom.
* Added keyboard shortcuts you can change in Settings: Esc closes windows, ? lists shortcuts, "g" then a letter moves between views and F1 opens Help.
* Added a Help Center with how-to topics for every part of the app, including a full search syntax reference, and info icons on each card, report and deck tool.
* The whole app and the Help Center are translated into 36 languages, including right-to-left languages, with correct singular and plural forms; prices, numbers and dates follow the language you choose.
* You can drop a deck or collection file anywhere in the app to import it, and a file opened while signed out opens as soon as you sign in.
* Improved accessibility: screen-reader friendly windows and labels, keyboard focus handling, a skip link, bigger touch targets, higher contrast, high-contrast (forced colors) mode and respect for reduced-motion settings.
* Added Terms of Use, an Accessibility statement, the service providers we use, a Trademarks and Fan Content notice and an Open source and attributions page to the Legal page.

**Fixed bugs (after the launch):**
* Fixed pages briefly showing the sign-in form on first load, which could look like being signed out.
* Fixed dragging a card from the deck to the search results on touch screens moving it within the deck instead of removing it, and touch drops under the bottom bar being ignored.
* Fixed the header running off the screen at medium window widths, the deck toolbar's last button going off-screen on smaller laptops and messages covering the bottom navigation.
* Fixed the header and section headers showing in the wrong order in Arabic.
* Fixed about a third of the Italian interface showing in Arabic, stray wrong-alphabet characters in other languages, and some text still in English in every language.
* Fixed the "r:mythic" search returning no results.
* Fixed importing old MTG Studio 1.x collection files skipping some cards.
* Fixed card images on set pages showing outside their tiles or not loading.
* Fixed basic lands added by name being priced as an expensive special printing, which inflated deck values.
* Fixed card details showing no cycles and listing every similar card as a reprint.
* Fixed buttons in the dark theme being hard to read, and the collection row delete button and paste dialog Add button being cut off.
* Fixed the demo staying active after signing out, demo search ignoring what you typed and demo statistics treating every card as colorless.
* Fixed the MTG Studio logo and header icons: the logo returns to the home page, and icons sit centered in their buttons.
* Fixed Marvel Universe showing the Spider-Man set symbol.

**Behind the scenes:**
* Faster first load: Playtest and the camera scanner load only when opened, the page draws before the full stylesheet arrives, sets and banned lists are cached on your device, and compression roughly halves load times on slow connections. The home page scores 98 to 100 for mobile performance.
* The mtg.studio security certificate now renews automatically.
* Strengthened security: a strict content security policy, limits on repeated sign-in and password reset attempts, safer handling of search and import input, and no internal details in error messages.
* Saving a deck or collection again after a dropped connection no longer creates a duplicate, and you stay signed in when the server restarts for updates.
* MTG Studio uses its own private crash reporting instead of a third-party service, and reports from automated browsers and crawlers are ignored.
* Every change is checked automatically for accessibility (WCAG AA), complete translations in all 36 languages and correct behavior in Chrome, Firefox and Safari.

**Other:**
* Added an MTG Studio server for AI assistants (MCP) that can search cards and read and manage your decks, collections and feedback, with an optional read-only mode.
* Retired the previous Flutter-based web app.

# Version 3.230 (April 19, 2026)

**Changes in application:**
* Fixed version numbers

**Changes in database:**
* Added a few thousand Pojo.com card notes.

# Version 3.229 (March 22, 2026)

**Changes in application:**
* Added File | Print Proxies feature allowing printing proxies of the cards.

**Changes in database:**
* Added Teenage Mutant Ninja Turtles Eternal Front cards.
* Added Teenage Mutant Ninja Turtles Eternal tokens.
* Added Teenage Mutant Ninja Turtles Eternal cards.
* Added Teenage Mutant Ninja Turtles Source Material cards.
* Added Teenage Mutant Ninja Turtles tokens.
* Added Teenage Mutant Ninja Turtles cards.
* Added Lorwyn Eclipsed Commander tokens.
* Added Lorwyn Eclipsed Commander cards.
* Added Lorwyn Eclipsed promos.
* Added Alchemy: Lorwyn Eclipsed cards.
* Added Lorwyn Eclipsed tokens.
* Added Lorwyn Eclipsed cards.
* Added Avatar: The Last Airbender promos.
* Added Avatar: the Last Airbender Eternal Art Series cards.
* Added Avatar: the Last Airbender Art Series cards.
* Added Year of the Horse 2026 cards.
* Added Wizards Play Network 2026 cards.
* Added Marvel's Spider-Man Art Series cards.
* Added Final Fantasy Scene Box cards.
* Added Unknown Event cards.
* Added Duels of the Planeswalkers 2015 promos.
* Added Duels of the Planeswalkers 2014 promos.
* Added Duels of the Planeswalkers 2013 promos.
* Added Duels of the Planeswalkers 2010 promos.
* Added Black Lotus Unknown Planechase cards.
* Added Battle for Baldur's Gate Oversized cards.
* Added Forgotten Realms Oversized cards.
* Added Challenger Decks 2022 cards.
* Added Modern Horizons 2 Timeshifts cards.
* Added Cowboy Bebop cards.
* Added Japan Standard Cup cards.
* Added Spotlight Series cards.
* Added FIN Asia WPN Promo tokens.
* Added FIN Standard Showdown cards.
* Added Year of the Snake 2025 cards.
* Added Year of the Dragon 2024 cards.
* Added The Big Score promos.
* Added Through the Omenpaths cards.
* Added MagicFest 2026 cards.
* Added Avatar: The Last Airbender Beginner Box Front cards.
* Added Avatar: The Last Airbender Eternal tokens.
* Added Avatar: The Last Airbender Eternal cards.
* Added Avatar: The Last Airbender Jumpstart Front cards.
* Added Avatar: The Last Airbender tokens.
* Added Avatar: The Last Airbender cards.

# Version 3.228 (December 3, 2025)

**Changes in application:**
* Added File | Print Proxies feature allowing printing proxies of the cards.

# Version 3.227 (November 25, 2025)

**Changes in application:**
* Added new template for Deck Registration Sheet. [Issue 342](https://github.com/gaddlord/mtg.studio/issues/342)
* Cards in the Deck Registration Sheets are shown without variation suffix. [Issue 342](https://github.com/gaddlord/mtg.studio/issues/342)
* Cards in the Deck Registration Sheet are sorted non-lands in alphabetical order and then lands. [Issue 342](https://github.com/gaddlord/mtg.studio/issues/342)
* Added: Pressing Esc closes the Options form.
* Added feature in Tools | Options | Grid to select the behavior of the Enter button in decks and collection grids whether it should go to the next column or next row.
* Added Proof card condition to cards in collection.
* The abilities tab on the left is hidden from the UI.
* Added ability to switch tooltips on/off from Tools | Options | Interface dialog. [Issue 229](https://github.com/gaddlord/mtg.studio/issues/299)
* Reduced executable size by 100KB by using Randy Gallegos's authorized artwork in the About dialog.
* The splash screen image has changed.
* Reports | Deck Registration Sheet report now shows "Mountain" instead of "Mountain (2) [Showcase JP Foil]" since this is the right way to report a deck. [Issue 342](https://github.com/gaddlord/mtg.studio/issues/342)
* Reports | Missing Set Cards sorts the cards by card name now instead of collector number.
* Deck Registration settings are saved now in mtgstudio.conf file instead of separate DeckRegistrationSheet.desk file.

**Changes in database:**
* Added Mountain Mage links to the Artist profiles
* Added 6000+ artist details such as emails, addresses, social media links.

**Fixed bugs:**
* Fixed searching for non-existing sets in the Edition filter row of the card pool to raise an error. [Issue 885](https://github.com/gaddlord/mtg.studio/issues/815)
* When Cards | Lock Collection is used, the grid should not be editable with the mouse clicks over Qty spin edits.
* Resolved an access violation error when quickly increasing quantities in collection and switching rows.
* Fixed expanding of combos in rules.
* Fixed the selected card in the card pool to always show as bold in the list of combo cards.
* Fixed About dialog's details to show the correct version instead of "version.dll". Now it shows 3.226.
* Fixed a small rare bug when the Country is not selected in Reports | Deck Registration Sheet.
* Fixed some settings not being saved during restarts.
* Fixed country flags to be displayed in the Deck Registration Sheet.

# Version 3.226 (November 11, 2025)

**Changes in application:**
* MTG Studio takes into account now if Light or Dark theme has been set for the operating system and draws its dialog borders with the corresponding light or dark color.
* MTG Studio will not be UPX compressed any more which would lead smaller memory footprint, slightly faster load time, bigger executable file on disk, less often being reported false positively by malware and anti-virus scanners. [Details](https://github.com/gaddlord/mtg.studio/wiki/Database-Performance).
* Update.exe will download the new installation of a new version in App Data\MTG Studio folder instead of Windows Temp folder since Malware and Anti-virus software report it false positively.
* Added Cards | Lock Collection menu which allows to put your collection in read-only mode to prevent accidental changes.
* Added back "Last Card Id" property to the crash reports for easier troubleshooting.
* Selecting View | Show Columns shows the list of columns (not bands) by default to avoid extra click.
* Added Tools | Options | Grids | Incremental Search setting to control if the incremental search in the grids should be performed with "Starts with" or "Contains within" mode.

**Fixed bugs:**
* Fixed displaying cards with power or toughness in the form of X/Y.

# Version 3.225 (November 9, 2025)

**Changes in application:**
* Reduced executable size by 200 KB by not linking unused database drivers.

**Changes in database:**
* Added 68 The List cards.

**Fixed bugs:**
* Fixed error in repainting when Filter Row option is enabled.
* Fixed Desktop.ini to be created in the correct folder.
* Fixed Cards | Set as Compaion visibility was not evaluated in some cases.

# Version 3.224 (November 8, 2025)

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

# Version 3.223 (October, 28 2025)

**Changes in application:**
* If Dark mode is selected in Windows settings, MTG Studio will display balck title bar and borders.
* Implemented double buffered rendering of forms.
* View | Legend redirects to wiki help page instead of a dialog being displayed.

**Changes in database:**
* Added The List\Everyone's Invited cards.
* Added The List\Tarkir: Draonstorm cards.
* Added The List\2024 Welcome Decks cards.
* Added The List\20 Ways to Win cards.
* Updated card legality to latest B&R rules.

**Fixed bugs:**
* Fixed error "Invalid argument to date encode." when selecting FIN cards from card pool.

# Version 3.222 (October 26, 2025)

**Changes in database:**
* Added Marvel's Spider-Man cards and tokens.
* Added Edge of Eternities cards and tokens.
* Added Edge of Eternities Commander cards and tokens.
* Added Final Fantasy cards and tokens.
* Added Final Fantasy Commander cards and tokens.
* Added Marvel Universe cards.
* Added Through the Omenpaths Bonus Sheet cards.
* Added Through the Omenpaths Bonus Sheet cards.
* Added Tarkir: Dragonstorm planeswalker and datestamped promos.
* Added 2023 Heroes of the Realm card.
* Added Pioneer Anthology 1, Arena Anthology 2, Arena Anthology 3 cards.
* Added Pioneer Anthology cards.
* Added Tarkir: Dragonstorm Commander cards and tokens.
* Added Tarkir: Dragonstorm cards and tokens.
* Added Alchemy: Tarkir cards.
* Added 2 missing Love Your LGS 2024 cartds.
* Added Punchcard from Duskmourn: House of Horror.
* Added 7 Wizards Play Network 2025 cards.
* Added 11 MagicFest 2025 cards.
* Added Secret Lair Showcase Planes.
* Updated Comprehensive Rules to latest from 2025-09-19.

**Fixed Bugs:**
* Fixed  no such column: Formats.MtgArena in TMtgStudioDatabase.GetFormatFilterDetails bug.

# Version 3.221 (April 27, 2025)

**Changes in application:**
* Fixed a few hundred small typos in error messages and UI.

**Changes in database:**
* Added Aetherdrift cards and tokens.
* Added Aetherdrift Commander cards and tokens.
* Added Innistrad Remastered cards.
* Added Innistrad Remastered Borderless, Remastered Showcase, Classic Frames, Movie Poster, Serialized Headliner cards.
* Added Innistrad Remastered tokens.
* Added Innistrad Remastered Art Series cards.
* Added Love Your LGS 2025 cards.
* Added Love Your LGS 2024 cards.
* Added MKM Japanese Promo tokens.
* Added MagicFest 2025 (PF25) cards.
* Added Wizards Play Network 2025 (PW25) cards.
* Database size is reduced by 30 MB by dropping some unused indexes.
* Recent TCG Player prices for 84'423 cards.

# Version 3.220 (December 30, 2024)

**Breaking changes:**
* Elspeth VS Kiora's abbreviation is changed from EVK to DDO. Update your *.deck files if needed.
* Ajani VS Nicol Bolas abbreviation is changed from AVN to DDH. Update your *.deck files if needed.
* Phyrexia VS The Coalition abbreviation is changed from PVC to DDE. Update your *.deck files if needed.
* Elves VS Goblin abbreviation is changed from EVG to DD1. Update your *.deck files if needed.
* Jace VS Chandra abbreviation is changed from JVC to DD2. Update your *.deck files if needed.

**Changes in database:**
* Added Duel Decks Anthology: Elves VS Goblins set cards and tokens.
* Added Duel Decks Anthology: Jace VS Chandra set cards and token.
* Added Duel Decks Anthology: Divine VS Demonic set cards and tokens.
* Added Duel Decks Anthology: Garruk VS Liliana set cards and tokens.
* Recent TCG Player prices for 84'423 cards.

**Fixed bugs:**
* Fixed Total Cards, New Cards, and Reprinted Cards counts for all editions.
* Update the DC and FL pseudo sets release dates to match the first foreign language card printed and the release of MTG Online.
* Fixed a couple of typos in error messages and UI.

# Version 3.219 (December 28, 2024)

**Changes in database:**
* Added Pioneer Masters set cards.
* Recent TCG Player prices for 84'413 cards.

# Version 3.218 (December 27, 2024)

**Changes in database:**
* Added Foundations Jumpstart cards.
* Added Foundations Jumpstart Front cards.
* Small fixes of card art, collector number and rarity. [Read more](https://github.com/gaddlord/mtg.studio/issues/777)
* Recent TCG Player prices for 84'412 cards.

# Version 3.217 (December 24, 2024)

**Changes in application:**
* Added machine fingerprint to the crash reports. [Read more](https://github.com/gaddlord/mtg.studio/issues/787)

**Changes in database:**
* Added Foundations cards, promos, and tokens.
* Added SLD 20 Ways to Win and The Fairest Drop of All cards.
* Aded Favored Hoplite in Explorer Anthology 1.
* Added 5 missing cards from Histroic Anthology 2.
* Added 25 Historic Anthology 3 missing cards.
* Updated legality.
* Recent TCG Player prices for 84'406 cards.

# Version 3.216 (December 22, 2024)

**Changes in database:**
* Added Assassin's Creed set cards, tokens, and promos.
* Recent TCG Player prices for 84'406 cards.

**Fixed Bugs:**
* Fixed "no such column: sCardId." when opening Price dialog. [Read more](https://github.com/gaddlord/mtg.studio/issues/786)
* Fixed Turn Over button not to be shown.

# Version 3.215 (December 19, 2024)

**Changes in application:**
* Improved error handling when importing prices and there is no Internet connection.

**Changes in database:**
* Added Outlaws of Thunder Junction Planeswalker stamped and Datestamped promo cards.
* Added Modern Horizons 3 Datestamped promo cards.
* Added Murders at Karlov Manor Datestamped and Planeswalker Stamped promo cards.
* Added Murders at Karlov Manor Art Series cards.
* Added Murders at Karlov Manor Standard Showdown promo cards.
* Fixed the spelling of hundred+ collector numbers.
* Fixed Throne of Eldraine, Magic Origins, Commander Anthology Volume II, Commander 2018, Rivals of Ixalan, Core Set 2019, Ravnica Allegiance cards' collector numbers to exactly match the physical cards.
* We are now spell checking the Collector No column before every release in automation.
* Recent TCG Player prices for 84'391 cards.

**Fixed bugs:**
* Fixed the File | Import | Card Prices to show the actual number of card prices downloaded.
* Fixed View | Conditional Formatting now shows the rules window.
* Fixed behaviour. If the app was closed on a wider screen but opened on a smaller one it will reduce the main window size to the current window width/height and position it at (0,0) coordinates. Before the main form was possible to be shown outside of the smaller screen visible area.
* Fixed when there is no Internet connection to not show the update.exe UI. Only the error is shown now.
* Fixed a small leak in the extremely rare occasions when Clipboard cannot be allocated.

# Version 3.214 (December 14, 2024)

**Changes in application:**
* Update the look and feel of the Tools | Options navigation bar. See [Issue 782](https://github.com/gaddlord/mtg.studio/issues/782) for details.
* Added shortkeys (F2..F12) and tooltips for the categories of the Tools | Options.
* Merged the General and Card Art category items of the Tools | Options screen.
* Added `/log` optional command line parameter to display logs. Read more at [🤖 Command Line Usage](Command-Line-Usage)
* Changed the command line parameter `exception` to `/exception` for consitentcy with the other command line parameters.
* Changed About box logo with a new AI generted image of a 6-fingers hand (each finger is a color, Colorless is now the sixth color).
* Slightly impproved sorting by Power and Toughness order of non-numeric values.
* Improved performance of sorting Power and Toughness (from O(n) time complexity to O(1)).

**Changes in database:**
* Added support for Nemesis set cards' prices.
* Added support for Alliances set cards' prices.
* Recent TCG Player prices for 84'391 cards.

**Fixed bugs:**
* Splash screen is showing the correct application version.
* Splash screen is showing correctly its white border.
* Fixed an error when using Reports | Deck Registration Sheet.
* Fixed regression from previous version when using File | Imprort | Card Prices raising an error.
* Fixed 7 small memory leak in extremely rare cases when the program fails to start correctly.
* Fixed a small memory leak of custom drag and drop cursors when closing the program.

# Version 3.213 (December 4, 2024)

**Changes in application:**
* Rebuilt the application with another version on the compiler since 3.212 was emitting AV warnings (Avira for update.exe).

**Fixed bugs:**
* Made the Flip button visible only when the card can be flipped.
* Made the Turn Over button invisible since we do not support this feature fully.

# Version 3.212 (December 1, 2024)

**Changes in application:**
* Added Card Art | Download All Art menu.
* Added Help | Report Missing card menu.
* Added Turn Over button to card art to display dual face cards and cards with Transform ability.
* Added Flip and Turn Over menus to Card Art menu.
* Added Flip and Turn Over to the popup of the Card Art menu.
* MTG Studio now downloads the card art of dual face cards and cards with Transform ability.
* Uploaded the card art for all dual face cards and cards with Transform ability.
* Added "Show Turn Over" setting to Tools | Options | Morph.
* The text which shows the progress of loading the application on the splash screen is now moved to the bottom of the window.
* Reduced the cache size for tcgplayer.prices file with 500KB.
* Application installation reduced with 28.2 MB (~50%)
* "MTG Studio on the Web.url" and "MTG Studio Forum.url" are removed from installation since those are accesible from the Help menu.

**Changes in database:**
* Added the "Split Card" ability to 123 cards.
* Added the "Multisplit Card" ability to 1 card.
* Fixed call cards with "Flip Card" ability to have their card name in the form of X/Y (instead of only X).
* Added the "Dual Face Card" ability to 88 cards.
* Added the "Transform Card" ability to 346 cards.
* Added 30 FDN, DSK, BLB Special Guests cards.
* Added 30 Murders at Karlov Manov Alchemy cards.
* Added 1 DSK alchemy card.
* Added 1 BLB alchemy card.
* Added Modern Horizons 3 substitute card.
* Added 13 Wizards Play Network 2024 cards.
* Added 13 Secret Lair Showdown cards.
* Added 4 Tales of Middle-earth Deluxe Commander Kit cards.
* Added 6 Commander Legends Planeswalker Stamped Promo cards.
* Added 12 Store Championships 2024 cards.
* Added 1 Multiverse Legends alchemy card.
* Added 506 Secret Lair Drop cards.

**Fixed bugs:**
* Clicking Online Wiki in About window to open the wiki link.
* Fixed some cards' abilities so they are visible in search.
* Sorting cards with toughness 4/5, 4/6, ..4/9 is now fixed.
* Fixed 3'000+ cards which were missing card prices.
* Fixed Market Price to be updated when selecting File | Update Prices.
* Fixed Market Price to use the Foil Mid price when the card in collection is marked as Foil.
* Uninstaller removes now the tcgplayer.prices cache file.

# Version 3.211 (November 16, 2024)

**Fixed bugs:**
* Fixed Drag and Drop from Card Pool to Collection to not raise an error.

# Version 3.210 (November 15, 2024)

**Fixed bugs:**
* Fixed restoring the app when File | Minimize and Lock is used.
* Fixed link Version History in the update.exe to point to this wiki page.
* Fixed the hit for the Version History link in update.exe to have the correct content.
* Fixed update.exe to be shown only once in the Windows Taskbar (instead of twice).

**Changes in Installation:**
* Reduced the size of the update.exe with 400+ KB.

# Version 3.209 (November 15, 2024)

**Fixed bugs:**
* Fixed issue on start showing error "3-DES is not implemented."
* Fixed About box whowing version 0.0.0.
* Fixed a small memory lead and an error of application exit.
* Fixed an error when the application is closing but there are still running processes to download card prices from Internet.
* Updated the SSL certificate of the web site.

# Version 3.208 (November 13, 2024)

**Changes in database:**
* Added Duskmourn: House of Horror cards and tokens.
* Added Duskmourn: House of Horror Commander cards and tokens.

# Version 3.207 (October 24, 2024)

**Changes in application:**
* Updated the Transformers expansion symbol to the correct transformers head.
* Correctly render the mana cost for phyrexian colorless mana.
* Updated about box with the up to date support email address.
* Search | General Filter for Shandalar, Magic Interactive Encyclopedia, Magic Workstation and Shandalar are not visible in the Serarch menu by default any more (just in in Toolbars | Customization). In order this change to be in effect one must delete the mtgstudio.menus file from the Configuration folder.
* File | Mode | Collection from Card Pool is now the default mode in MTG Studio after a fresh install.
* Card Art is fetched from the GitHub repo https://github.com/gaddlord/mtg.studio.art
* Added 'Name as Printed' to Rules ([Issue 763](https://github.com/gaddlord/mtg.studio/issues/763))
* Added 'Collector No' to Rules ([Issue 751](https://github.com/gaddlord/mtg.studio/issues/751))
* Artist's name in original language is displayed after the artist name in English ([Issue 749](https://github.com/gaddlord/mtg.studio/issues/749))
* Add † symbol to Artists which passed away ([Issue 767](https://github.com/gaddlord/mtg.studio/issues/767))
* Validate Card Art is removed from the Tools menu but still available in Toolbars | Customize.
* Removed Gatherer card art since they do not have most of the cards.

**Changes in database:**
* Added Bloomburrow set cards and tokens.
* Added Bloomburrow Commander set cards and tokens.
* Fixed 1500+ card notes to have proper new lines.
* Added all alternative names of artists which have non-English characters in their original name.
* Updated the cards with lexicon words notes.

**Changes in installation:**
* Removed the License Agreement page since we already do so upon MTG Studio start.
* Removed sample decks from Installation.
* Reduced executable size with 500KB.

**Changes in web site:**
* Added detials on the high quality of the database in Downloads page.
* Defaulted to Dark theme.

**Fixed bugs:**
* Fixed a regression from 3.206 when using the Card Art | Top and Card Art | Bottom menu commands raising an error.
* Fixed the Options | Morph icon to be the correct one.
* Fixed the checked state visualization in Card Art menu and card art popup for Card Art size, Align Left/Right, Top/Bottom.
* Fixed Search | General Filter check states of the menus.
* Fixed the checked state of the File | Mode menus.
* Fixed an exception being raised when closing the application (no user impact).
* Fixed correctly to display the shortcuts which do not have a menu image associated with them in Tools | Options | Shortcuts menu.
* Fixed not displaying the default icon for abilities which do not have an icon assigned in Abilities tree.
* Fixed the font of the selected mode in File | Mode to be same size as the non-selected modes.
* Fixed the display of mana production abilities in the Rules panel.

# Version 3.206 (October 14, 2024)

**Changes in database:**
* Added Mystery Booster 2 set cards.

**Changes in web site:**
* Removed references to MTG Studio being paid since it is free from version 3.205.
* Added Uptime badge and status page https://status.mtg.studio to wiki.
* Added build badges for the Linux, Mac, Windows, Web, Android, iOS builds to wiki page.

# Version 3.205 (September 29, 2024)

**Changes in application:**
* MTG Studio is now FREE (as beer). Removed license management.

# Version 3.204 (August 19, 2024)

**Changes in database:**
* Fixed missing sets from 3.203.

# Version 3.203 (July 14, 2024)

**Changes in database:**
* Added Fallout cards and tokens.
* Added Outlaws of Thunder Junction cards and tokens.
* Added Outlaws of Thunder Junction Alchemy cards.
* Added Outlaws of Thunder Junction Art Series cards.
* Added Outlaws of Thunder Junction Commander cards and tokens.
* Added The Big Score cards and tokens.
* Added Breaking News cards and tokens.
* Added Modern Horizons 3 cards, tokens and art series cards.
* Added Modern Horizons 3 Commander cards and tokens.

# Version 3.202 (February 16, 2024)

**Changes in database:**
* Added Ravnica Remastered cards and tokens.
* Added Murders at Karlov Manor cards and tokens.
* Added Murders at Karlov Manor Commander cards and tokens.
* Added Ravnica: Clue Edition cards.

# Version 3.201 (January 5, 2023)

**Changes in database:**
* Added 525 Secret Lair Drop cards.

**Fixed bugs:**
* Fixed bugs when selecting editions in Filter dialog.

# Version 3.200 (January 2, 2024)

**Changes in database:**
* Added 4 Magic × Duel Masters Japanese promos.
* Added 3 Summer Vacation Promos 2022 Japanese promos.
* Added 1 Kamigawa: Neon Dynasty Promos Planeswalker Stamped promo.
* Added 1 Kamigawa: Neon Dynasty Promos Showcase Planeswalker Stamped promo card.
* Added 79 Adventures in the Forgotten Realms promos.
* Added 23 Alchemy Horizons: Baldur's Gate cards.
* Added 5 Streets of New Capenna Commander cards.
* Added 8 Streets of New Capenna Commander Set Booster cards.
* Added 20 Streets of New Capenna Extended Art cards.
* Added 20 The Lord of the Rings: Tales of Middle-earth Serialized cards.
* Added 29 Tales of Middle-earth Commander Surge Foil Box Topper cards.
* Added 5 Shadows over Inistrad Tamiyo's Journal card variations.
* Added 3 Eldrich Moon cards.
* Added 24 Khans of Tarkir alternate art cards.
* Added 9 Legacy Championship cards.
* Added M15 Prerelease Challenge cards and tokens.
* Added 4 Magic Player Rewards 2010 cards.
* Added 2 Magic Player Rewards 2011 cards.
* Added 63 The Brothers' War Retro Artifacts Double Rainbow Foil Serialized artifacts.
* Added 3 The Brothers' War Southeast Asia tokens.
* Added 3 Dominaria United Southeast Asia tokens.
* Added 5 Dominaria United Japanese Promo tokens.
* Added 26 Innistrad: Crimson Vow Planeswalker stamped promos.
* Added 22 Adventures in the Forgotten Realms Alchemy cards.
* Added 50 The List cards.
* Added 350 Eighth Edition Foil-Only Booster cards.
* Added 7 Eighth Edition Starter Decks white border promos.
* Added 296 Warhammer 40'000 Collector's Edition Surge foils.
* Added 3 Mystery Booster card variations.
* Added 4 Duel Decks: Elves vs. Inventors tokens.
* Added 3 30th Anniversary Play promos.
* Added 78 MTG Arena promos.
* Added 26 Planeswalker Championship Japanese promos.
* Added 37 Media Insert cards.
* Added 1 Miscellaneous Book promo.
* Added 146 Magic Online promos.

# Version 3.199 (December 29, 2023)

**Changes in database:**
* Added 30 Alchemy: Ixalan cards.
* Added 68 The Lost Caverns of Ixalan Planeswalker stamped promos.
* Added 86 The Lost Caverns of Ixalan Datestamped promos.
* Added 80 Wilds of Eldraine Planeswalker stamped promos.
* Added 80 Wilds of Eldraine Datestamped promos.
* Added 6 The Lord of the Rings: Tales of Middle-earth Promos Alternate Art Borderless Prerelease promos.
* Added 80 The Lord of the Rings: Tales of Middle-earth Datestamped promos.
* Added 54 March of the Machines Planeswalker stamped promos.
* Added 80 March of the Machines Datestamped promos.
* Added 80 Phyrexia: All Will Be One Planeswalker stamped promos.
* Added 80 Phyrexia: All Will Be One Datestamped promos.
* Added 80 Dominaria United Planeswalker stamped promos.
* Added 80 Dominaria United Datestamped promos.
* Added 80 Streets of New Capenna Planeswalker stamped promos.
* Added 80 Streets of New Capenna Datestamped promos.
* Added 99 Commander Legends Battle for Baldur's Gate Datestamped promos.
* Added 17 Kamigawa: Neon Dynasty Alchemy cards.
* Added 2 Kamigawa: Neon Dynasty Set Extension cards.
* Added 2 The Brothers' War Promo tokens.
* Added 80 The Brothers' War Planeswalker promos.
* Added 89 The Brothers' War Datestamped promos. 
* Added 14 Store Championship 2023 cards.
* Added 1 Nationals Promos card.

# Version 3.198 (December 27, 2023)

**Changes in database:**
* Added 5 New Capenna Commander promo cards.
* Added 2 Throne of Eldraine Alchemy cards.
* Added 1 Modern Horizons promo card.
* Added 3 Aether Revolt card variations.
* Added all cards from 3.197.

# Version 3.197 (December 24, 2023)

**Changes in database:**
* Added Secret Lair Showdown cards.
* Added HasCon 2017 cards and token.
* Added 9 missing Unhinged/Foil-only Booster cards.
* Added Eternal Weekend promo cards.
* Removed the Alternate Art set and moved all cards under their corresponding sets.
* Added missing 2016, 2017, 2018 Grad Prix promos.
* Moved Grand Prix as a set instead of being a subset of Promotional.
* Added Magic Online avatars.
* Added Open the Helvault set cards.
* Added 10 Pro Tour promos.
* Added 2 Junior Series Europe 2008 cards.
* Added 2 Junior Series APAC 2008 cards.
* Added 4 Magic Player Rewards 2009 cards.
* Added 26 Resale promos.
* Added 1 World Championship promo card.
* Added 8 Grand Prix cards.
* Added 1 Oversized League Prices card.
* Added 4 Japan Junior Tournament promos.
* Added 1 Arena League Promos/1999 card.
* Added 1 missing DCI card.
* Moved all DCI cards under a dedicated set.
* Added Conspiracy: Take the Crown CN2 Foil-Only Booster card.
* Added 1 missing Special Guests card.
* Added 2 missing Dominaria United Set Extenions cards.
* Added 4 Kaladesh card variations.
* Added 6 Fate Reforged Foil-Only Booster cards.
* Added 1 Rivals of Ixalan promo.
* Added Core Set 2020 card variation.
* Added 10 Strixhaven: School of Mages Alchemy cards.
* Added 1 Dragons of Tarkir promo.
* Added 80 Modern Horizons 2 promos.
* Added 7 Battle of Zendikar Planeswalker stamped promos.
* Added 1 Jumpstart: Historic Horizons promo.
* Added 44 Streets of New Capenna Alchemy cards.
* Moved 4 Strets of New Capenna Showcase case to Etched.
* Added 2 Streets of New Capenna Set Extensions cards.
* Added 8 Innistrad: Midnight Hunt Alchemy cards.
* Added 11 Innistrad: Crimson Vow Alchemy cards.
* Added 1Oath of the Gatewatch card variation.
* Added 1 Aether Revolt promo.
* Added 1 Guilds of Ravnica promo.
* Added 1 War of the Spark Alchemy card.
* Added Global Series Jiang Yanggu & Mu Yanling token.
* Added 2 Hour of Devastation promo.

# Version 3.196 (December 7, 2023)

**Changes in database:**
* Added Ninth Edition foil-only booster cards.
* Added Ninth Edition Intro Pack white border cards.
* Added Pioneer Challenger Decks 2021 cards.

# Version 3.195 (December 1, 2023)

**Changes in database:**
* Added MagicFest 2024 cards.
* Added Shards of Alara Set Extensions cards.
* Added Tenth Edition Foil-Only Booster cards.
* Added Tenth Edition Simplified Chinese Alternate Art cards.
* Added Year of the Ox cards.
* Added 2 Guildpact card variations.
* Added 3 Odyssey card variations.
* Added 3 Invasion Simplified Chinese Alternate Art cards.
* Added 1 Mirage card variation.
* Added Jumpstart Alchemy cards.
* Added Ikoria: Lair of Behemoths Alchemy cards.
* Added Zendikar Rising Alchemy cards.
* Added 1 missing Wizards Play Network 2023 promo card.
* Added 30th Anniversary Misc promo cards.
* Added 30th Anniversary History promo cards.
* Added 5 Fifth Edition card variations.
* Added all cards announced in 3.194.

**Fixed bugs:**
* Fixed CMC for split cards to be calcualted as CMC = CMC(Left) + CMC(Right). Before that it was CMC = MAX(CMC(Left), CMC(Right))

# Version 3.194 (November 26, 2023)

**Changes in database:**
* Added Tales of Middle-earth Commander Holiday Scene Box, Holiday Collection Boosters, Silver-Foil Holiday cards.
* Added Wizards Play Network 2024 cards.
* Adding Special Guests set cards.
* Added The Lost Caverns of Ixalan Substitute cards.
* Added The Lost Caverns of Ixalan Art Series cards.
* Added Doctor Who tokens with collector numbers from 33 to 64.
* Added MagicFest 2023 cards.
* Added missing [10 Lands from BFZ](../../mtg.studio/issues/536)
* Added missing [Vorinclex, Monstrous Raider from KHM](../../mtg.studio/issues/550)
* Added Kaldheim Alchemy cards.
* Added March of the Machones Japanese Promo tokens with collector numbers from 7..12.
* Added 8 cards to Wizards Play Network 2023.
* Added 5 Judge Academy plains to Judge Gift Cards with collector numbers from 6..10.
* Added "Name Sticker" Goblin to Unfinity.
* Added 4 missing Arena Beginner Set cards.
* Added Heroes of the Realm 2021 cards.
* Added the 2 latest Happy Holidays cards - Chaos Wrap and Seasonal Sequels.
* Added 10 additional Doctor Who Tardis cards.
* Updated Comprehensive Card rules.

# Version 3.193 (November 19, 2023)

**Changes in database:**
* Added The Lord of the Rings: Tales of Middle-earth Surge Foil tokens.
* Added The Lord of the Rings: Tales of Middle-earth Alchemy cards.
* Added The Lord of the Rings: Tales of Middle-earth Map cards.
* Added all The Lord of the Rings: Tales of Middle-earth Showcase cards.
* Added all The Lord of the Rings: Tales of Middle-earth Extended Art cards.
* Added all The Lord of the Rings: Tales of Middle-earth Front cards.
* Added all The Lord of the Rings: Tales of Middle-earth promo cards.
* Added all The Lord of the Rings: Tales of Middle-earth Alternate Art cards.
* Added all The Lord of the Rings: Tales of Middle-earth Jumpstart cards.
* Added 2'500 Mox Diamong combos.
* Spell checked 24'000+ combos.

# Version 3.192 (November 13, 2023)

**Changes in database:**
* Added The Lost Caverns of Ixalan set cards and tokens.
* Added Lost Caverns of Ixalan Commander set cards and tokens.
* Added Jurassic World Collection set cards and tokens.

# Version 3.191 (October 22, 2023)

**Changes in database:**
* Added Doctor Who tokens.
* Added Angels: They're Just Like Us but Cooler and with Wings cards.
* Added From Cute to Brute cards.
* Added Innistrad: Midnight Hunt substitute cards.
* Added Alchemy: Wilds of Eldraine cards.
* Added The List (Unfinity Foil Edition) cards.
* Added Modern Horizons 1 Timeshifts cards.
* Added 2000 card notes from Decked Drafter.
* Added mana production abilities to 1300+ cards.

# Version 3.190 (October 16, 2023)

**Changes in database:**
* Added Doctor Who cards.

# Version 3.189 (October 5, 2023)

**Changes in database:**
* Added March of the Machines Art Series cards.
* Added Brother's War Art Series cards.
* Added Dominaria United Art Series cards.
* Added Streets of New Capenna Art Series cards.
* Added Kamigawa: Neon Dynasty Art Series cards.
* Added Innistrad: Crimson Vow Art Series cards.
* Added Innistrad: Midnight Hunt Art Series cards.
* Added Strixhaven: School of Mages Art Series cards.
* Added 14 new Secret Lair Drop/Universes Within cards.
* Added Explorer Anthology 1 set cards.
* Added Explorer Anthology 2 set cards.
* Added Explorer Anthology 3 set cards.
* Added Mystery Booster Playtest Cards 2021 cards.
* Added Mystery Booster Retail Edition Foils cards.
* Added Vintage Champtionship 2003-2022 cards.
* Added Kaldheim Minigames cards.
* Added Strixhaven: School of Mages Minigames cards.
* Added Modern Horizons 2 Minigames cards.
* Added Innistrad: Midnight Hunt Minigames cards.
* Added Innistrad: Crimson Vow Minigames cards.
* Added Kamigawa: Neon Dynasty Minigames cards.
* Added Streets of New Capenna Minigames cards.
* Added Commander Legends: Battle for Baldur's Gate Minigames cards.
* Added Dominaria United Minigames cards.
* Added The Brothers' War Minigames cards.
* Added Phyrexia: All Will Be One Minigames cards.
* Added Kaldheim Substitute cards.
* Added Strixhaven: School of Mages Substitute cards.
* Added Innistrad: Crimson Vow Substitute cards.
* Added Kamigawa: Neon Dynasty Substitute cards.
* Added March of the Machine Substitute cards.
* Added Alchemy: Kamigawa cards.
* Added Alchemy: New Capenna cards.
* Added Alchemy: Dominaria cards.
* Added Alchemy: The Brothers' War cards.
* Added Alchemy: Phyrexia cards.

# Version 3.188 (September 24, 2023)

**Changes in database:**
* Added Wilds of Eldraine set cards and tokens.
* Added Wilds of Eldraine Commander set cards and tokens.
* Added Wilds of Eldraine: Enchanting Tales set cards.

# Version 3.187 (September 19, 2023)

**Fixed bugs:**
* Fixed display of TCG Player prices.

# Version 3.186 (September 18, 2023)

**Changes in database:**
* Added Game Day Promos set cards.
* Added all The List cards.

# Version 3.185 (August 26, 2023)

**Changes in database:**
* Added Commander Masters set cards.

# Version 3.184 (August 19, 2023)

**Changes in database:**
* Added The Lord of the Rings: Tales of Middle-earth Commander decks set cards.
* Added LTR Release Notes, Cycles, Similar cards and trivia.
* Updated support for 14 card sets in Wagic.

# Version 3.183 (August 11, 2023)

**Changes in application:**
* Added Tools | Options | General | Defaults screen allowing to change the default values used while adding cards to Collection. ([#325](https://github.com/gaddlord/mtg.studio/issues/325))
* Added ability to edit the Added column of the collection cards with date and time picker. ([#476](https://github.com/gaddlord/mtg.studio/issues/476))

**Changes in database:**
* Added The Lord of the Rings: Tales of Middle-earth set cards and tokens.
* Added Historic Anthology 7 set cards.
* Currently working on 75 customer support tickets. Checking for missing cards from Discord channel.

# Version 3.182 (May 28, 2023)

**Changes in database:**
* Added March of the Machine: The Aftermath set cards.
* Added Shadows over Innistrad Remastered set cards.
* Added all Starter Commander Deck tokens (6 were missing).
* Added March of the Machine Jumpstart Front cards.
* Added Multiverse Legends Double Foil Rainbow Foil Serialized cards.
* Added Wizard Play Network 2023 card.
* Added Judge Gift Cards 2023 cards.
* Added March of the Machine Japanese Promo tokens.
* Added The Brothers' War Jumpstart Front cards.
* Added 8 extra Warhammer 40,000 tokens.
* Added missing Thought Vessel (001/001 P Bring-a-Friend) to Love Your LGS 2022 Promos.
* Added alternative Dismember card from Wizards Play Network 2022.
* Added 2 missing cards from Judge Gift Cards 2022 (P22).
* Added Path of Ancestry to Love Your LGS 2021/Other 2021.
* Fixed ~100 spelling mistakes in card rules, flavor and notes.
* Removed CHK/Token/Spirit (Card ID: 80822) as being duplicate of MPR/2004/Spirit [2004] (Card ID: 9647).

# Version 3.181 (April 30, 2023)

**Changes in database:**
* Added March of the Machine set cards and tokens.
* Added March of the Machine Commander set cards and tokens.
* Added Multiverse Legends set cards and tokens.
* Added Shadows of the Past set cards.

# Version 3.180 (April 1, 2023)

**Fixed bugs:**
* Fixed the database from 3.179 which had dropped the changes from 3.178 and was downgrading the content to version 3.177.

**Changes in database:**
* Added 2 missing Collector's Edition cards.
* Removed duplicate Ajani Vengeant [Launch Parties 3 Oct 2008 Foil] (id: 23558) card from Promotional\Launch Parties
* Added trivia card notes to 3250 cards from mtg.fandom.com
* Added Secret Lair 30th Anniversary Countdown Kit (SLC) cards.
* Added Starter Commander Decks set cards and tokens.
* Added missing Goblin token from Shards of Alara.
* Added missing Goblin token from Magic 2010.
* Added missing Boneyard Wurm from Ultimate Masters.
* Added missing Lord of the Undead [BT] from Promotional/BT sub set.
* Added missing Phoenix Heart, and Zur the Enchanter from Promotional/Unique.
* Moved the Robot Chicken to Promotional/Unique subset.
* "Commander" set renamed to "Commander 2011" for consistency.
* Removed duplicate Frenzied Geistblaster (Id: 68494) from Alchemy Innistrad.
* Removed duplicate Air Elemental (Id: 28713) from Collector's Edition.
* Removed duplicate Ancestral Recall (Id: 28714) from Collector's Edition.
* Removed duplicate Animate Artifact (Id: 28715) from Collector's Edition.
* Removed duplicate Animate Dead (Id: 28716) from Collector's Edition.
* Removed duplicate Animate Wall (Id: 28717) from Collector's Edition.
* Removed duplicate Ankh of Mishra (Id: 28718) from Collector's Edition.
* Removed duplicate Armageddon (Id: 28719) from Collector's Edition.
* Removed duplicate Aspect of Wolf (Id: 28720) from Collector's Edition.
* Removed duplicate Bad Moon (Id: 28721) from Collector's Edition.
* Removed duplicate Balance (Id: 28723) from Collector's Edition.
* Removed duplicate Basalt Monolith (Id: 28724) from Collector's Edition.
* Removed duplicate Bayou (Id: 28725) from Collector's Edition.
* Removed duplicate Benalish Hero (Id: 28726) from Collector's Edition.
* Removed duplicate Berserk (Id: 28727) from Collector's Edition.
* Removed duplicate Birds of Paradise (Id: 28728) from Collector's Edition.
* Removed duplicate Black Knight (Id: 28729) from Collector's Edition.
* Removed duplicate Auriok Salvagers (Id: 55524) from Double Masters.
* Removed duplicate Goblin [Token] (Id: 51220) from Elves VS Goblins.
* Removed duplicate Chromatic Sphere (Id: 54894) from Jumpstart.
* Removed duplicate Aerial Responder (Id: 58087) from Kaladesh Remastered.
* Removed Mystic Reflection [Token] (2) (Id: 60889) since there is no such token. It is available as extended art.
* Removed Morph (Id: 34553) from Khans of Tarkir. It is available as a token.
* Removed Snake (Id: 34551) from Khans of Tarkir. It is available as a token.
* Removed Spirit Warrior (Id: 34552) from Khans of Tarkir. It is available as a token.
* Removed Beats (1) (Id: 34531) from Magic 2015.  It is available as a token.
* Removed Beats (2) (Id: 34535) from Magic 2015.  It is available as a token.
* Removed Dragon (Id: 34533) from Magic 2015. It is available as a token.
* Removed Emblem (1) (Id: 34539) from Magic 2015. It is available as Ajani Steadfast Emblem [Token] token.
* Removed Emblem (2) (Id: 34540) from Magic 2015. It is available as Garruk, Apex Predator Emblem [Token] token.
* Removed Goblin (Id: 34534) from Magic 2015. It is available as a token.
* Removed Insect (Id: 34536) from Magic 2015. It is available as a token.
* Removed Land Mine (Id: 34538) from Magic 2015. It is available as a token.
* Removed Sliver (Id: 34527) from Magic 2015. It is available as a token.
* Removed Soldier (Id: 34528) from Magic 2015. It is available as a token.
* Removed Spirit (Id: 34529) from Magic 2015. It is available as a token.
* Removed Squid (Id: 34530) from Magic 2015. It is available as a token.
* Removed Treefolk Warrior (Id: 34537) from Magic 2015. It is available as a token.
* Removed Zombie (Id: 34532) from Magic 2015. It is available as a token.
* Removed duplicate Concentrate (Id: 51715) from Mystery Booster.
* Removed duplicate Decision Paralysis (Id: 51733) from Mystery Booster.
* Removed duplicate Elvish Fury (Id: 52585) from Mystery Booster.
* Removed duplicate Shaper Parasite (Id: 51875) from Mystery Booster.
* Removed non-existing Plains (Id: 39394) from Nissa VS Ob Nixilis.
* Removed duplicate Goliath Hatchery [Extended Art] (Id: 83581) from Phyrexia All Will Be One/Extended Art.
* Removed duplicate Kinzu of the Bleak Coven [Extended Art] (Id: 83579) from Phyrexia All Will Be One/Extended Art.
* Removed duplicate Rhuk, Hexgold Nabber [Extended Art] (Id: 83580) from Phyrexia All Will Be One/Extended Art.
* Removed duplicate Serum Sovereign [Extended Art] (Id: 83578) from Phyrexia All Will Be One/Extended Art.
* Removed duplicate Nantuko Husk [SP] (2) (Id: 53856) from Slavat 2005.
* Removed a non-existing Bloodcrazed Neonate card (Id: 65579) with collector number 083/006 P MagicFest from Wizards Play Network.
* Removed non-existing Goblin (Id: 21040) from Visions.
* Removed duplicate Orah, Skyclave Hierophant [Buy a Box] (Id: 56143) from Zendikar Rising/Buy a Box.
* Removed duplicate Sever Soul [SP] (Id: 53996) from Salvat 2005.
* Removed duplicates of Shinen of Fury's Fire [SP] (Id: 53998, 53999) from Salvat 2005.
* Removed duplicate Skyhunter Cub [IT] (Id: 54013) from Salvat 2005.
* Removed duplicate Skyhunter Patrol [IT] (1) (Id: 54017) from Salvat 2005.
* Removed duplicate Bird [Token] (Id: 50045) from Ravnica Allegiance Guild Kit/Tokens.
* Removed duplicate Blasphemous Act (Id: 54994) from Double Masters.
* Removed duplicate Chord of Calling (Id: 55647) from Double Masters.
* Removed duplicate Doubling Season (Id: 55006) from Double Masters.
* Removed duplicate Kemba, Kha Regent (Id: 54972) from Double Masters.
* Removed duplicate Master Transmuter (Id: 54982) from Double Masters.
* Removed duplicate Master of Etherium (Id: 54981) from Double Masters.
* Removed duplicate Phyrexian Metamorph (Id: 54983) from Double Masters.
* Removed duplicate Thraben Inspector (Id: 54975) from Double Masters.
* Removed duplicate Skithiryx, the Blight Dragon (Id: 54992) from Double Masters.
* Removed Myr [Token] (Id: 55814) from Double Masters/Token.
* Removed Thopher [Token] (Id: 55816) from Double Masters/Token.
* Removed Valorous Stance (Id: 54976) from Double Masters.
* Removed Blood Moon [Alternate Art] (Id: 83972) from Double Masters.
* Removed unnecessary Absorb (id: 27344) from Duels of Planeswalkers.
* Removed unnecessary Aether Adept (id: 27345) from Duels of Planeswalkers.
* Removed unnecessary Aether Figment (id: 27346) from Duels of Planeswalkers.
* Removed unnecessary Aether Mutation (id: 27347) from Duels of Planeswalkers.
* Removed unnecessary Alpha Myr (id: 27348) from Duels of Planeswalkers.
* Removed unnecessary Angel of Mercy (id: 27351) from Duels of Planeswalkers.
* Removed unnecessary Angel's Feather (id: 27352) from Duels of Planeswalkers.
* Removed unnecessary Angelic Blessing (id: 27349) from Duels of Planeswalkers.
* Removed unnecessary Angelic Wall (id: 27350) from Duels of Planeswalkers.
* Removed unnecessary Anowon, the Ruin Sage (id: 27353) from Duels of Planeswalkers.
* Removed unnecessary Archangel of Strife (id: 27354) from Duels of Planeswalkers.
* Removed unnecessary Archdemon of Unx (id: 27355) from Duels of Planeswalkers.
* Removed unnecessary Argentum Armor (id: 27356) from Duels of Planeswalkers.
* Removed unnecessary Armament Master (id: 27357) from Duels of Planeswalkers.
* Removed unnecessary Arrest (id: 27358) from Duels of Planeswalkers.
* Removed unnecessary Arrogant Bloodlord (id: 27359) from Duels of Planeswalkers.
* Removed unnecessary Artisan of Kozilek (id: 27360) from Duels of Planeswalkers.
* Removed unnecessary Assassinate (id: 27361) from Duels of Planeswalkers.
* Removed unnecessary Assault Strobe (id: 27362) from Duels of Planeswalkers.
* Removed unnecessary Assault Zeppelid (id: 27363) from Duels of Planeswalkers.
* Removed unnecessary Axegrinder Giant (id: 27364) from Duels of Planeswalkers.
* Removed unnecessary Baloth Woodcrasher (id: 27365) from Duels of Planeswalkers.
* Removed unnecessary Baneslayer Angel (id: 27366) from Duels of Planeswalkers.
* Removed unnecessary Barony Vampire (id: 27367) from Duels of Planeswalkers.
* Removed unnecessary Beacon of Unrest (id: 27368) from Duels of Planeswalkers.
* Removed unnecessary Beast Hunt (id: 27369) from Duels of Planeswalkers.
* Removed unnecessary Beastmaster Ascension (id: 27370) from Duels of Planeswalkers.
* Removed unnecessary Bestial Menace (id: 27371) from Duels of Planeswalkers.
* Removed unnecessary Blade of the Bloodchief (id: 27372) from Duels of Planeswalkers.
* Removed unnecessary Bladetusk Boar (id: 27373) from Duels of Planeswalkers.
* Removed unnecessary Blazing Specter (id: 27374) from Duels of Planeswalkers.
* Removed unnecessary Blightning (id: 27375) from Duels of Planeswalkers.
* Removed unnecessary Blind Phantasm (id: 27376) from Duels of Planeswalkers.
* Removed unnecessary Blood Seeker (id: 27381) from Duels of Planeswalkers.
* Removed unnecessary Bloodfire Colossus (id: 27377) from Duels of Planeswalkers.
* Removed unnecessary Bloodghast (id: 27378) from Duels of Planeswalkers.
* Removed unnecessary Bloodrage Vampire (id: 27379) from Duels of Planeswalkers.
* Removed unnecessary Bloodrite Invoker (id: 27380) from Duels of Planeswalkers.
* Removed unnecessary Bold Defense (id: 27382) from Duels of Planeswalkers.
* Removed unnecessary Bone Saw (id: 27383) from Duels of Planeswalkers.
* Removed unnecessary Borderland Behemoth (id: 27384) from Duels of Planeswalkers.
* Removed unnecessary Borderland Ranger (id: 27385) from Duels of Planeswalkers.
* Removed unnecessary Bottle Gnomes (id: 27386) from Duels of Planeswalkers.
* Removed unnecessary Bramblewood Paragon (id: 27387) from Duels of Planeswalkers.
* Removed unnecessary Brave the Elements (id: 27388) from Duels of Planeswalkers.
* Removed unnecessary Brion Stoutarm (id: 27389) from Duels of Planeswalkers.
* Removed unnecessary Broodmate Dragon (id: 27390) from Duels of Planeswalkers.
* Removed unnecessary Bull Cerodon (id: 27391) from Duels of Planeswalkers.
* Removed unnecessary Burst Lightning (id: 27392) from Duels of Planeswalkers.
* Removed unnecessary Butcher of Malakir (id: 27393) from Duels of Planeswalkers.
* Removed unnecessary Canyon Minotaur (id: 27394) from Duels of Planeswalkers.
* Removed unnecessary Captain of the Watch (id: 27395) from Duels of Planeswalkers.
* Removed unnecessary Captivating Vampire (id: 27396) from Duels of Planeswalkers.
* Removed unnecessary Centaur Courser (id: 27397) from Duels of Planeswalkers.
* Removed unnecessary Cerebral Eruption (id: 27398) from Duels of Planeswalkers.
* Removed unnecessary Chain Reaction (id: 27399) from Duels of Planeswalkers.
* Removed unnecessary Chandra's Outrage (id: 27400) from Duels of Planeswalkers.
* Removed unnecessary Chandra's Phoenix (id: 27401) from Duels of Planeswalkers.
* Removed unnecessary Child of Night (id: 27402) from Duels of Planeswalkers.
* Removed unnecessary Cho-Manno, Revolutionary (id: 27403) from Duels of Planeswalkers.
* Removed unnecessary Cinder Wall (id: 27404) from Duels of Planeswalkers.
* Removed unnecessary Claws of Valakut (id: 27405) from Duels of Planeswalkers.
* Removed unnecessary Cliff Threader (id: 27406) from Duels of Planeswalkers.
* Removed unnecessary Cloud Elemental (id: 27408) from Duels of Planeswalkers.
* Removed unnecessary Cloudcrown Oak (id: 27407) from Duels of Planeswalkers.
* Removed unnecessary Coiling Oracle (id: 27409) from Duels of Planeswalkers.
* Removed unnecessary Colossal Might (id: 27410) from Duels of Planeswalkers.
* Removed unnecessary Compulsive Research (id: 27411) from Duels of Planeswalkers.
* Removed unnecessary Concentrate (id: 27412) from Duels of Planeswalkers.
* Removed unnecessary Condemn (id: 27413) from Duels of Planeswalkers.
* Removed unnecessary Congregate (id: 27414) from Duels of Planeswalkers.
* Removed unnecessary Conquering Manticore (id: 27415) from Duels of Planeswalkers.
* Removed unnecessary Conqueror's Pledge (id: 27416) from Duels of Planeswalkers.
* Removed unnecessary Corrupt (id: 27417) from Duels of Planeswalkers.
* Removed unnecessary Counterspell (id: 27418) from Duels of Planeswalkers.
* Removed unnecessary Countersquall (id: 27419) from Duels of Planeswalkers.
* Removed unnecessary Craw Wurm (id: 27420) from Duels of Planeswalkers.
* Removed unnecessary Crucible of Fire (id: 27421) from Duels of Planeswalkers.
* Removed unnecessary Cryoclasm (id: 27422) from Duels of Planeswalkers.
* Removed unnecessary Cudgel Troll (id: 27423) from Duels of Planeswalkers.
* Removed unnecessary Cultivate (id: 27424) from Duels of Planeswalkers.
* Removed unnecessary Cunning Lethemancer (id: 27425) from Duels of Planeswalkers.
* Removed unnecessary Darksteel Axe (id: 27426) from Duels of Planeswalkers.
* Removed unnecessary Darksteel Colossus (id: 27427) from Duels of Planeswalkers.
* Removed unnecessary Darksteel Plate (id: 27428) from Duels of Planeswalkers.
* Removed unnecessary Dead Reckoning (id: 27429) from Duels of Planeswalkers.
* Removed unnecessary Deathbringer Thoctar (id: 27430) from Duels of Planeswalkers.
* Removed unnecessary Deathmark (id: 27431) from Duels of Planeswalkers.
* Removed unnecessary Deft Duelist (id: 27432) from Duels of Planeswalkers.
* Removed unnecessary Deprive (id: 27433) from Duels of Planeswalkers.
* Removed unnecessary Disentomb (id: 27434) from Duels of Planeswalkers.
* Removed unnecessary Disfigure (id: 27435) from Duels of Planeswalkers.
* Removed unnecessary Disorient (id: 27436) from Duels of Planeswalkers.
* Removed unnecessary Dispel (id: 27437) from Duels of Planeswalkers.
* Removed unnecessary Dispeller's Capsule (id: 27438) from Duels of Planeswalkers.
* Removed unnecessary Dispense Justice (id: 27439) from Duels of Planeswalkers.
* Removed unnecessary Divination (id: 27440) from Duels of Planeswalkers.
* Removed unnecessary Divine Verdict (id: 27441) from Duels of Planeswalkers.
* Removed unnecessary Dragon Fodder (id: 27442) from Duels of Planeswalkers.
* Removed unnecessary Dragon Roost (id: 27444) from Duels of Planeswalkers.
* Removed unnecessary Dragonmaster Outcast (id: 27443) from Duels of Planeswalkers.
* Removed unnecessary Dragonspeaker Shaman (id: 27445) from Duels of Planeswalkers.
* Removed unnecessary Drake Umbra (id: 27446) from Duels of Planeswalkers.
* Removed unnecessary Drana, Kalastria Bloodchief (id: 27447) from Duels of Planeswalkers.
* Removed unnecessary Dread (id: 27448) from Duels of Planeswalkers.
* Removed unnecessary Dream Fracture (id: 27449) from Duels of Planeswalkers.
* Removed unnecessary Dungrove Elder (id: 27450) from Duels of Planeswalkers.
* Removed unnecessary Duskhunter Bat (id: 27451) from Duels of Planeswalkers.
* Removed unnecessary Earth Servant (id: 27453) from Duels of Planeswalkers.
* Removed unnecessary Earthquake (id: 27452) from Duels of Planeswalkers.
* Removed unnecessary Edric, Spymaster of Trest (id: 27454) from Duels of Planeswalkers.
* Removed unnecessary Elephant Guide (id: 27455) from Duels of Planeswalkers.
* Removed unnecessary Elite Vanguard (id: 27456) from Duels of Planeswalkers.
* Removed unnecessary Elvish Lyrist (id: 27457) from Duels of Planeswalkers.
* Removed unnecessary Elvish Piper (id: 27458) from Duels of Planeswalkers.
* Removed unnecessary Ember Shot (id: 27459) from Duels of Planeswalkers.
* Removed unnecessary Emeria Angel (id: 27460) from Duels of Planeswalkers.
* Removed unnecessary Engulfing Slagwurm (id: 27461) from Duels of Planeswalkers.
* Removed unnecessary Epic Proportions (id: 27462) from Duels of Planeswalkers.
* Removed unnecessary Escaped Null (id: 27463) from Duels of Planeswalkers.
* Removed unnecessary Etched Champion (id: 27464) from Duels of Planeswalkers.
* Removed unnecessary Etherium Sculptor (id: 27465) from Duels of Planeswalkers.
* Removed unnecessary Evolving Wilds (id: 27466) from Duels of Planeswalkers.
* Removed unnecessary Excommunicate (id: 27467) from Duels of Planeswalkers.
* Removed unnecessary Executioner's Capsule (id: 27468) from Duels of Planeswalkers.
* Removed unnecessary Explore (id: 27469) from Duels of Planeswalkers.
* Removed unnecessary Explosive Vegetation (id: 27470) from Duels of Planeswalkers.
* Removed unnecessary Eyes of the Wisent (id: 27471) from Duels of Planeswalkers.
* Removed unnecessary Ezuri's Archers (id: 27473) from Duels of Planeswalkers.
* Removed unnecessary Ezuri, Renegade Leader (id: 27472) from Duels of Planeswalkers.
* Removed unnecessary Farhaven Elf (id: 27474) from Duels of Planeswalkers.
* Removed unnecessary Fault Line (id: 27475) from Duels of Planeswalkers.
* Removed unnecessary Feast of Blood (id: 27476) from Duels of Planeswalkers.
* Removed unnecessary Fervor (id: 27477) from Duels of Planeswalkers.
* Removed unnecessary Festering Goblin (id: 27478) from Duels of Planeswalkers.
* Removed unnecessary Fiery Hellhound (id: 27479) from Duels of Planeswalkers.
* Removed unnecessary Final Revels (id: 27480) from Duels of Planeswalkers.
* Removed unnecessary Fire Elemental (id: 27481) from Duels of Planeswalkers.
* Removed unnecessary Fire Servant (id: 27482) from Duels of Planeswalkers.
* Removed unnecessary Flame Slash (id: 27487) from Duels of Planeswalkers.
* Removed unnecessary Flame Wave (id: 27489) from Duels of Planeswalkers.
* Removed unnecessary Flameblast Dragon (id: 27483) from Duels of Planeswalkers.
* Removed unnecessary Flameborn Hellion (id: 27484) from Duels of Planeswalkers.
* Removed unnecessary Flamekin Brawler (id: 27485) from Duels of Planeswalkers.
* Removed unnecessary Flamekin Spitfire (id: 27486) from Duels of Planeswalkers.
* Removed unnecessary Flametongue Kavu (id: 27488) from Duels of Planeswalkers.
* Removed unnecessary Flamewave Invoker (id: 27490) from Duels of Planeswalkers.
* Removed unnecessary Flashfreeze (id: 27491) from Duels of Planeswalkers.
* Removed unnecessary Fledgling Griffin (id: 27492) from Duels of Planeswalkers.
* Removed unnecessary Fleeting Distraction (id: 27493) from Duels of Planeswalkers.
* Removed unnecessary Flow of Ideas (id: 27494) from Duels of Planeswalkers.
* Removed unnecessary Flowstone Overseer (id: 27495) from Duels of Planeswalkers.
* Removed unnecessary Font of Mythos (id: 27496) from Duels of Planeswalkers.
* Removed unnecessary Fountain of Youth (id: 27497) from Duels of Planeswalkers.
* Removed unnecessary Frontier Guide (id: 27498) from Duels of Planeswalkers.
* Removed unnecessary Furnace Whelp (id: 27499) from Duels of Planeswalkers.
* Removed unnecessary Furyborn Hellkite (id: 27500) from Duels of Planeswalkers.
* Removed unnecessary Gaea's Revenge (id: 27501) from Duels of Planeswalkers.
* Removed unnecessary Garruk's Companion (id: 27502) from Duels of Planeswalkers.
* Removed unnecessary Garruk's Packleader (id: 27503) from Duels of Planeswalkers.
* Removed unnecessary Gatekeeper of Malakir (id: 27504) from Duels of Planeswalkers.
* Removed unnecessary Gelectrode (id: 27505) from Duels of Planeswalkers.
* Removed unnecessary Giant Octopus (id: 27506) from Duels of Planeswalkers.
* Removed unnecessary Giant Scorpion (id: 27507) from Duels of Planeswalkers.
* Removed unnecessary Gideon's Avenger (id: 27508) from Duels of Planeswalkers.
* Removed unnecessary Gideon's Lawkeeper (id: 27509) from Duels of Planeswalkers.
* Removed unnecessary Glaze Fiend (id: 27510) from Duels of Planeswalkers.
* Removed unnecessary Glorious Anthem (id: 27511) from Duels of Planeswalkers.
* Removed unnecessary Glory Seeker (id: 27512) from Duels of Planeswalkers.
* Removed unnecessary Go for the Throat (id: 27524) from Duels of Planeswalkers.
* Removed unnecessary Goblin Arsonist (id: 27513) from Duels of Planeswalkers.
* Removed unnecessary Goblin Artillery (id: 27514) from Duels of Planeswalkers.
* Removed unnecessary Goblin Balloon Brigade (id: 27515) from Duels of Planeswalkers.
* Removed unnecessary Goblin Chieftain (id: 27516) from Duels of Planeswalkers.
* Removed unnecessary Goblin King (id: 27517) from Duels of Planeswalkers.
* Removed unnecessary Goblin Mountaineer (id: 27518) from Duels of Planeswalkers.
* Removed unnecessary Goblin Offensive (id: 27519) from Duels of Planeswalkers.
* Removed unnecessary Goblin Outlander (id: 27520) from Duels of Planeswalkers.
* Removed unnecessary Goblin War Paint (id: 27522) from Duels of Planeswalkers.
* Removed unnecessary Goblin Wardriver (id: 27521) from Duels of Planeswalkers.
* Removed unnecessary Godsire (id: 27523) from Duels of Planeswalkers.
* Removed unnecessary Golden Urn (id: 27526) from Duels of Planeswalkers.
* Removed unnecessary Goldenglow Moth (id: 27525) from Duels of Planeswalkers.
* Removed unnecessary Golem's Heart (id: 27527) from Duels of Planeswalkers.
* Removed unnecessary Goliath Sphinx (id: 27528) from Duels of Planeswalkers.
* Removed unnecessary Gravedigger (id: 27529) from Duels of Planeswalkers.
* Removed unnecessary Grazing Gladehart (id: 27530) from Duels of Planeswalkers.
* Removed unnecessary Great Sable Stag (id: 27531) from Duels of Planeswalkers.
* Removed unnecessary Grim Lavamancer (id: 27532) from Duels of Planeswalkers.
* Removed unnecessary Grixis Battlemage (id: 27533) from Duels of Planeswalkers.
* Removed unnecessary Grizzly Bears (id: 27534) from Duels of Planeswalkers.
* Removed unnecessary Guard Duty (id: 27535) from Duels of Planeswalkers.
* Removed unnecessary Gust-Skimmer (id: 27536) from Duels of Planeswalkers.
* Removed unnecessary Guul Draz Vampire (id: 27537) from Duels of Planeswalkers.
* Removed unnecessary Hamletback Goliath (id: 27538) from Duels of Planeswalkers.
* Removed unnecessary Harmless Assault (id: 27539) from Duels of Planeswalkers.
* Removed unnecessary Harrow (id: 27540) from Duels of Planeswalkers.
* Removed unnecessary Heartstabber Mosquito (id: 27541) from Duels of Planeswalkers.
* Removed unnecessary Heat Ray (id: 27542) from Duels of Planeswalkers.
* Removed unnecessary Heedless One (id: 27543) from Duels of Planeswalkers.
* Removed unnecessary Hellkite Charger (id: 27544) from Duels of Planeswalkers.
* Removed unnecessary Hellkite Overlord (id: 27545) from Duels of Planeswalkers.
* Removed unnecessary Hero of Oxid Ridge (id: 27546) from Duels of Planeswalkers.
* Removed unnecessary Hidden Horror (id: 27547) from Duels of Planeswalkers.
* Removed unnecessary Hideous End (id: 27548) from Duels of Planeswalkers.
* Removed unnecessary Hollowborn Barghest (id: 27549) from Duels of Planeswalkers.
* Removed unnecessary Holy Day (id: 27550) from Duels of Planeswalkers.
* Removed unnecessary Holy Strength (id: 27551) from Duels of Planeswalkers.
* Removed unnecessary Hostility (id: 27552) from Duels of Planeswalkers.
* Removed unnecessary Howling Mine (id: 27553) from Duels of Planeswalkers.
* Removed unnecessary Hunger of the Nim (id: 27554) from Duels of Planeswalkers.
* Removed unnecessary Hungry Spriggan (id: 27555) from Duels of Planeswalkers.
* Removed unnecessary Hunted Wumpus (id: 27556) from Duels of Planeswalkers.
* Removed unnecessary Hunters' Feast (id: 27557) from Duels of Planeswalkers.
* Removed unnecessary Hurricane (id: 27558) from Duels of Planeswalkers.
* Removed unnecessary Inferno Elemental (id: 27559) from Duels of Planeswalkers.
* Removed unnecessary Inferno Titan (id: 27560) from Duels of Planeswalkers.
* Removed unnecessary Infiltration Lens (id: 27561) from Duels of Planeswalkers.
* Removed unnecessary Inkwell Leviathan (id: 27562) from Duels of Planeswalkers.
* Removed unnecessary Insurrection (id: 27563) from Duels of Planeswalkers.
* Removed unnecessary Into the Roil (id: 27564) from Duels of Planeswalkers.
* Removed unnecessary Isleback Spawn (id: 27565) from Duels of Planeswalkers.
* Removed unnecessary Jace's Ingenuity (id: 27566) from Duels of Planeswalkers.
* Removed unnecessary Jagged Lightning (id: 27567) from Duels of Planeswalkers.
* Removed unnecessary Jayemdae Tome (id: 27568) from Duels of Planeswalkers.
* Removed unnecessary Joraga Warcaller (id: 27569) from Duels of Planeswalkers.
* Removed unnecessary Kalonian Behemoth (id: 27570) from Duels of Planeswalkers.
* Removed unnecessary Karplusan Strider (id: 27571) from Duels of Planeswalkers.
* Removed unnecessary Karrthus, Tyrant of Jund (id: 27572) from Duels of Planeswalkers.
* Removed unnecessary Kiln Fiend (id: 27573) from Duels of Planeswalkers.
* Removed unnecessary Kiss of the Amesha (id: 27574) from Duels of Planeswalkers.
* Removed unnecessary Kitesail Apprentice (id: 27575) from Duels of Planeswalkers.
* Removed unnecessary Kitesail (id: 27576) from Duels of Planeswalkers.
* Removed unnecessary Knight of the Skyward Eye (id: 27577) from Duels of Planeswalkers.
* Removed unnecessary Kor Cartographer (id: 27578) from Duels of Planeswalkers.
* Removed unnecessary Kor Duelist (id: 27579) from Duels of Planeswalkers.
* Removed unnecessary Kor Hookmaster (id: 27580) from Duels of Planeswalkers.
* Removed unnecessary Kor Outfitter (id: 27581) from Duels of Planeswalkers.
* Removed unnecessary Kor Sanctifiers (id: 27582) from Duels of Planeswalkers.
* Removed unnecessary Kor Skyfisher (id: 27583) from Duels of Planeswalkers.
* Removed unnecessary Koth's Courier (id: 27584) from Duels of Planeswalkers.
* Removed unnecessary Kozilek, Butcher of Truth (id: 27585) from Duels of Planeswalkers.
* Removed unnecessary Kraken Hatchling (id: 27586) from Duels of Planeswalkers.
* Removed unnecessary Krovikan Mist (id: 27587) from Duels of Planeswalkers.
* Removed unnecessary Lava Axe (id: 27588) from Duels of Planeswalkers.
* Removed unnecessary Lavaborn Muse (id: 27589) from Duels of Planeswalkers.
* Removed unnecessary Lead the Stampede (id: 27590) from Duels of Planeswalkers.
* Removed unnecessary Leatherback Baloth (id: 27591) from Duels of Planeswalkers.
* Removed unnecessary Leonin Scimitar (id: 27592) from Duels of Planeswalkers.
* Removed unnecessary Levitation (id: 27593) from Duels of Planeswalkers.
* Removed unnecessary Lightning Bolt (id: 27594) from Duels of Planeswalkers.
* Removed unnecessary Lightning Helix (id: 27595) from Duels of Planeswalkers.
* Removed unnecessary Living Destiny (id: 27596) from Duels of Planeswalkers.
* Removed unnecessary Lord of the Unreal (id: 27597) from Duels of Planeswalkers.
* Removed unnecessary Lorthos, the Tidemaker (id: 27598) from Duels of Planeswalkers.
* Removed unnecessary Loyal Sentry (id: 27599) from Duels of Planeswalkers.
* Removed unnecessary Luminarch Ascension (id: 27600) from Duels of Planeswalkers.
* Removed unnecessary Luminesce (id: 27601) from Duels of Planeswalkers.
* Removed unnecessary Lys Alana Scarblade (id: 27602) from Duels of Planeswalkers.
* Removed unnecessary Madrush Cyclops (id: 27603) from Duels of Planeswalkers.
* Removed unnecessary Maelstrom Pulse (id: 27604) from Duels of Planeswalkers.
* Removed unnecessary Magister Sphinx (id: 27605) from Duels of Planeswalkers.
* Removed unnecessary Magma Phoenix (id: 27606) from Duels of Planeswalkers.
* Removed unnecessary Magma Rift (id: 27607) from Duels of Planeswalkers.
* Removed unnecessary Makindi Griffin (id: 27608) from Duels of Planeswalkers.
* Removed unnecessary Malakir Bloodwitch (id: 27609) from Duels of Planeswalkers.
* Removed unnecessary Manic Vandal (id: 27610) from Duels of Planeswalkers.
* Removed unnecessary Marsh Threader (id: 27611) from Duels of Planeswalkers.
* Removed unnecessary Martial Coup (id: 27612) from Duels of Planeswalkers.
* Removed unnecessary Mass Calcify (id: 27613) from Duels of Planeswalkers.
* Removed unnecessary Mass Polymorph (id: 27614) from Duels of Planeswalkers.
* Removed unnecessary Master of Etherium (id: 27615) from Duels of Planeswalkers.
* Removed unnecessary Memory Erosion (id: 27616) from Duels of Planeswalkers.
* Removed unnecessary Merchant of Secrets (id: 27617) from Duels of Planeswalkers.
* Removed unnecessary Merfolk Looter (id: 27618) from Duels of Planeswalkers.
* Removed unnecessary Meteor Storm (id: 27619) from Duels of Planeswalkers.
* Removed unnecessary Might of the Masses (id: 27620) from Duels of Planeswalkers.
* Removed unnecessary Mindless Null (id: 27621) from Duels of Planeswalkers.
* Removed unnecessary Mirri the Cursed (id: 27623) from Duels of Planeswalkers.
* Removed unnecessary Mirri, Cat Warrior (id: 27622) from Duels of Planeswalkers.
* Removed unnecessary Mirrorworks (id: 27624) from Duels of Planeswalkers.
* Removed unnecessary Mnemonic Wall (id: 27625) from Duels of Planeswalkers.
* Removed unnecessary Molten Ravager (id: 27626) from Duels of Planeswalkers.
* Removed unnecessary Momentous Fall (id: 27627) from Duels of Planeswalkers.
* Removed unnecessary Mudbutton Torchrunner (id: 27628) from Duels of Planeswalkers.
* Removed unnecessary Multani, Maro-Sorcerer (id: 27629) from Duels of Planeswalkers.
* Removed unnecessary Nath of the Gilt-Leaf (id: 27630) from Duels of Planeswalkers.
* Removed unnecessary Nature's Lore (id: 27631) from Duels of Planeswalkers.
* Removed unnecessary Nekrataal (id: 27632) from Duels of Planeswalkers.
* Removed unnecessary New Frontiers (id: 27633) from Duels of Planeswalkers.
* Removed unnecessary Nicol Bolas (id: 27634) from Duels of Planeswalkers.
* Removed unnecessary Nighthaze (id: 27635) from Duels of Planeswalkers.
* Removed unnecessary Nightmare (id: 27636) from Duels of Planeswalkers.
* Removed unnecessary Nimbus Wings (id: 27637) from Duels of Planeswalkers.
* Removed unnecessary Nissa's Chosen (id: 27638) from Duels of Planeswalkers.
* Removed unnecessary Niv-Mizzet, the Firemind (id: 27639) from Duels of Planeswalkers.
* Removed unnecessary Norwood Ranger (id: 27640) from Duels of Planeswalkers.
* Removed unnecessary Oakgnarl Warrior (id: 27641) from Duels of Planeswalkers.
* Removed unnecessary Obsidian Battle-Axe (id: 27642) from Duels of Planeswalkers.
* Removed unnecessary Ogre's Cleaver (id: 27643) from Duels of Planeswalkers.
* Removed unnecessary Ondu Giant (id: 27644) from Duels of Planeswalkers.
* Removed unnecessary Onyx Goblet (id: 27645) from Duels of Planeswalkers.
* Removed unnecessary Oran-Rief Recluse (id: 27646) from Duels of Planeswalkers.
* Removed unnecessary Ornithopter (id: 27647) from Duels of Planeswalkers.
* Removed unnecessary Oxidda Scrapmelter (id: 27648) from Duels of Planeswalkers.
* Removed unnecessary Pacifism (id: 27649) from Duels of Planeswalkers.
* Removed unnecessary Paladin en-Vec (id: 27650) from Duels of Planeswalkers.
* Removed unnecessary Pariah (id: 27651) from Duels of Planeswalkers.
* Removed unnecessary Pennon Blade (id: 27652) from Duels of Planeswalkers.
* Removed unnecessary Persuasion (id: 27653) from Duels of Planeswalkers.
* Removed unnecessary Pestilence Demon (id: 27654) from Duels of Planeswalkers.
* Removed unnecessary Phantasmal Bear (id: 27655) from Duels of Planeswalkers.
* Removed unnecessary Phantasmal Dragon (id: 27656) from Duels of Planeswalkers.
* Removed unnecessary Phantom Beast (id: 27657) from Duels of Planeswalkers.
* Removed unnecessary Pilgrim's Eye (id: 27658) from Duels of Planeswalkers.
* Removed unnecessary Plague Beetle (id: 27659) from Duels of Planeswalkers.
* Removed unnecessary Plague Wind (id: 27660) from Duels of Planeswalkers.
* Removed unnecessary Plains (id: 27661) from Duels of Planeswalkers.
* Removed unnecessary Planar Cleansing (id: 27662) from Duels of Planeswalkers.
* Removed unnecessary Platinum Angel (id: 27663) from Duels of Planeswalkers.
* Removed unnecessary Plummet (id: 27664) from Duels of Planeswalkers.
* Removed unnecessary Polymorph (id: 27665) from Duels of Planeswalkers.
* Removed unnecessary Primeval Light (id: 27666) from Duels of Planeswalkers.
* Removed unnecessary Primeval Titan (id: 27667) from Duels of Planeswalkers.
* Removed unnecessary Prosperity (id: 27668) from Duels of Planeswalkers.
* Removed unnecessary Psychosis Crawler (id: 27669) from Duels of Planeswalkers.
* Removed unnecessary Pulse Tracker (id: 27670) from Duels of Planeswalkers.
* Removed unnecessary Punishing Fire (id: 27671) from Duels of Planeswalkers.
* Removed unnecessary Puresteel Paladin (id: 27672) from Duels of Planeswalkers.
* Removed unnecessary Purity (id: 27673) from Duels of Planeswalkers.
* Removed unnecessary Put Away (id: 27674) from Duels of Planeswalkers.
* Removed unnecessary Pyroclasm (id: 27675) from Duels of Planeswalkers.
* Removed unnecessary Quag Vampires (id: 27676) from Duels of Planeswalkers.
* Removed unnecessary Quest for Pure Flame (id: 27677) from Duels of Planeswalkers.
* Removed unnecessary Quicksilver Geyser (id: 27678) from Duels of Planeswalkers.
* Removed unnecessary Raging Goblin (id: 27679) from Duels of Planeswalkers.
* Removed unnecessary Raise Dead (id: 27680) from Duels of Planeswalkers.
* Removed unnecessary Rally the Forces (id: 27681) from Duels of Planeswalkers.
* Removed unnecessary Rampaging Baloths (id: 27682) from Duels of Planeswalkers.
* Removed unnecessary Razorfield Rhino (id: 27683) from Duels of Planeswalkers.
* Removed unnecessary Razorfield Thresher (id: 27684) from Duels of Planeswalkers.
* Removed unnecessary Razormane Masticore (id: 27685) from Duels of Planeswalkers.
* Removed unnecessary Recumbent Bliss (id: 27686) from Duels of Planeswalkers.
* Removed unnecessary Relentless Assault (id: 27687) from Duels of Planeswalkers.
* Removed unnecessary Remove Soul (id: 27688) from Duels of Planeswalkers.
* Removed unnecessary Repay in Kind (id: 27689) from Duels of Planeswalkers.
* Removed unnecessary Repulse (id: 27690) from Duels of Planeswalkers.
* Removed unnecessary Revoke Existence (id: 27691) from Duels of Planeswalkers.
* Removed unnecessary Reya Dawnbringer (id: 27692) from Duels of Planeswalkers.
* Removed unnecessary Rhys the Exiled (id: 27693) from Duels of Planeswalkers.
* Removed unnecessary Rip-Clan Crasher (id: 27694) from Duels of Planeswalkers.
* Removed unnecessary Rite of Replication (id: 27695) from Duels of Planeswalkers.
* Removed unnecessary Rites of Flourishing (id: 27696) from Duels of Planeswalkers.
* Removed unnecessary Rockslide Elemental (id: 27697) from Duels of Planeswalkers.
* Removed unnecessary Rorix Bladewing (id: 27698) from Duels of Planeswalkers.
* Removed unnecessary Royal Assassin (id: 27699) from Duels of Planeswalkers.
* Removed unnecessary Ruby Medallion (id: 27700) from Duels of Planeswalkers.
* Removed unnecessary Ruthless Cullblade (id: 27701) from Duels of Planeswalkers.
* Removed unnecessary Safe Passage (id: 27702) from Duels of Planeswalkers.
* Removed unnecessary Sanctum Gargoyle (id: 27703) from Duels of Planeswalkers.
* Removed unnecessary Sangrite Surge (id: 27704) from Duels of Planeswalkers.
* Removed unnecessary Sangromancer (id: 27705) from Duels of Planeswalkers.
* Removed unnecessary Sanguine Bond (id: 27706) from Duels of Planeswalkers.
* Removed unnecessary Scarland Thrinax (id: 27707) from Duels of Planeswalkers.
* Removed unnecessary Seer's Sundial (id: 27708) from Duels of Planeswalkers.
* Removed unnecessary Seismic Assault (id: 27709) from Duels of Planeswalkers.
* Removed unnecessary Serra Angel (id: 27710) from Duels of Planeswalkers.
* Removed unnecessary Serra's Embrace (id: 27711) from Duels of Planeswalkers.
* Removed unnecessary Serrated Arrows (id: 27712) from Duels of Planeswalkers.
* Removed unnecessary Sever Soul (id: 27713) from Duels of Planeswalkers.
* Removed unnecessary Shadowmage Infiltrator (id: 27714) from Duels of Planeswalkers.
* Removed unnecessary Shape Anew (id: 27715) from Duels of Planeswalkers.
* Removed unnecessary Sharding Sphinx (id: 27716) from Duels of Planeswalkers.
* Removed unnecessary Shatter (id: 27717) from Duels of Planeswalkers.
* Removed unnecessary Shatterskull Giant (id: 27718) from Duels of Planeswalkers.
* Removed unnecessary Shepherd of the Lost (id: 27719) from Duels of Planeswalkers.
* Removed unnecessary Shivan Hellkite (id: 27720) from Duels of Planeswalkers.
* Removed unnecessary Sigil Blessing (id: 27721) from Duels of Planeswalkers.
* Removed unnecessary Signal Pest (id: 27722) from Duels of Planeswalkers.
* Removed unnecessary Simic Sky Swallower (id: 27723) from Duels of Planeswalkers.
* Removed unnecessary Sizzle (id: 27724) from Duels of Planeswalkers.
* Removed unnecessary Skeletal Vampire (id: 27725) from Duels of Planeswalkers.
* Removed unnecessary Skeletonize (id: 27726) from Duels of Planeswalkers.
* Removed unnecessary Sky Ruin Drake (id: 27728) from Duels of Planeswalkers.
* Removed unnecessary Skyhunter Skirmisher (id: 27727) from Duels of Planeswalkers.
* Removed unnecessary Skyshroud Claim (id: 27729) from Duels of Planeswalkers.
* Removed unnecessary Slavering Nulls (id: 27730) from Duels of Planeswalkers.
* Removed unnecessary Sleep (id: 27731) from Duels of Planeswalkers.
* Removed unnecessary Snapping Creeper (id: 27732) from Duels of Planeswalkers.
* Removed unnecessary Snapsail Glider (id: 27733) from Duels of Planeswalkers.
* Removed unnecessary Solemn Offering (id: 27734) from Duels of Planeswalkers.
* Removed unnecessary Soot Imp (id: 27735) from Duels of Planeswalkers.
* Removed unnecessary Soul Warden (id: 27737) from Duels of Planeswalkers.
* Removed unnecessary Soulquake (id: 27736) from Duels of Planeswalkers.
* Removed unnecessary Sower of Temptation (id: 27738) from Duels of Planeswalkers.
* Removed unnecessary Sphinx of Lost Truths (id: 27739) from Duels of Planeswalkers.
* Removed unnecessary Sphinx of Magosi (id: 27740) from Duels of Planeswalkers.
* Removed unnecessary Spikeshot Elder (id: 27741) from Duels of Planeswalkers.
* Removed unnecessary Spire Barrage (id: 27742) from Duels of Planeswalkers.
* Removed unnecessary Spirit of the Hearth (id: 27743) from Duels of Planeswalkers.
* Removed unnecessary Spitting Earth (id: 27744) from Duels of Planeswalkers.
* Removed unnecessary Spread the Sickness (id: 27745) from Duels of Planeswalkers.
* Removed unnecessary Sprouting Thrinax (id: 27746) from Duels of Planeswalkers.
* Removed unnecessary Stalking Bloodsucker (id: 27747) from Duels of Planeswalkers.
* Removed unnecessary Steel Overseer (id: 27748) from Duels of Planeswalkers.
* Removed unnecessary Steppe Lynx (id: 27749) from Duels of Planeswalkers.
* Removed unnecessary Stoic Rebuttal (id: 27750) from Duels of Planeswalkers.
* Removed unnecessary Stomper Cub (id: 27751) from Duels of Planeswalkers.
* Removed unnecessary Stone Golem (id: 27754) from Duels of Planeswalkers.
* Removed unnecessary Stonebrow, Krosan Hero (id: 27752) from Duels of Planeswalkers.
* Removed unnecessary Stoneforge Mystic (id: 27753) from Duels of Planeswalkers.
* Removed unnecessary Stream of Life (id: 27755) from Duels of Planeswalkers.
* Removed unnecessary Strider Harness (id: 27756) from Duels of Planeswalkers.
* Removed unnecessary Summoner's Bane (id: 27757) from Duels of Planeswalkers.
* Removed unnecessary Sunspear Shikari (id: 27758) from Duels of Planeswalkers.
* Removed unnecessary Sunspring Expedition (id: 27759) from Duels of Planeswalkers.
* Removed unnecessary Suntail Hawk (id: 27760) from Duels of Planeswalkers.
* Removed unnecessary Surrakar Spellblade (id: 27761) from Duels of Planeswalkers.
* Removed unnecessary Sword of War and Peace (id: 27762) from Duels of Planeswalkers.
* Removed unnecessary Sylvan Ranger (id: 27763) from Duels of Planeswalkers.
* Removed unnecessary Tendrils of Corruption (id: 27764) from Duels of Planeswalkers.
* Removed unnecessary Tephraderm (id: 27765) from Duels of Planeswalkers.
* Removed unnecessary Terminate (id: 27766) from Duels of Planeswalkers.
* Removed unnecessary Terra Stomper (id: 27768) from Duels of Planeswalkers.
* Removed unnecessary Terramorphic Expanse (id: 27767) from Duels of Planeswalkers.
* Removed unnecessary Territorial Baloth (id: 27769) from Duels of Planeswalkers.
* Removed unnecessary Threaten (id: 27770) from Duels of Planeswalkers.
* Removed unnecessary Thrun, the Last Troll (id: 27771) from Duels of Planeswalkers.
* Removed unnecessary Tidal Kraken (id: 27772) from Duels of Planeswalkers.
* Removed unnecessary Tidehollow Strix (id: 27773) from Duels of Planeswalkers.
* Removed unnecessary Tidings (id: 27774) from Duels of Planeswalkers.
* Removed unnecessary Time Warp (id: 27775) from Duels of Planeswalkers.
* Removed unnecessary Tinker (id: 27776) from Duels of Planeswalkers.
* Removed unnecessary Titania's Chosen (id: 27777) from Duels of Planeswalkers.
* Removed unnecessary Titanic Ultimatum (id: 27778) from Duels of Planeswalkers.
* Removed unnecessary Tome Scour (id: 27779) from Duels of Planeswalkers.
* Removed unnecessary Torch Slinger (id: 27780) from Duels of Planeswalkers.
* Removed unnecessary Tormented Soul (id: 27781) from Duels of Planeswalkers.
* Removed unnecessary Traumatize (id: 27782) from Duels of Planeswalkers.
* Removed unnecessary Treasure Hunt (id: 27783) from Duels of Planeswalkers.
* Removed unnecessary Triskelion (id: 27784) from Duels of Planeswalkers.
* Removed unnecessary Trusty Machete (id: 27785) from Duels of Planeswalkers.
* Removed unnecessary Tundra Wolves (id: 27786) from Duels of Planeswalkers.
* Removed unnecessary Ulamog, the Infinite Gyre (id: 27787) from Duels of Planeswalkers.
* Removed unnecessary Undermine (id: 27788) from Duels of Planeswalkers.
* Removed unnecessary Urge to Feed (id: 27789) from Duels of Planeswalkers.
* Removed unnecessary Valiant Guard (id: 27790) from Duels of Planeswalkers.
* Removed unnecessary Vampire Aristocrat (id: 27791) from Duels of Planeswalkers.
* Removed unnecessary Vampire Lacerator (id: 27792) from Duels of Planeswalkers.
* Removed unnecessary Vampire Nighthawk (id: 27793) from Duels of Planeswalkers.
* Removed unnecessary Vampire Nocturnus (id: 27794) from Duels of Planeswalkers.
* Removed unnecessary Vampire Outcasts (id: 27795) from Duels of Planeswalkers.
* Removed unnecessary Vampire's Bite (id: 27796) from Duels of Planeswalkers.
* Removed unnecessary Vampiric Dragon (id: 27797) from Duels of Planeswalkers.
* Removed unnecessary Vein Drinker (id: 27798) from Duels of Planeswalkers.
* Removed unnecessary Vendetta (id: 27799) from Duels of Planeswalkers.
* Removed unnecessary Venerable Monk (id: 27800) from Duels of Planeswalkers.
* Removed unnecessary Vengeful Firebrand (id: 27801) from Duels of Planeswalkers.
* Removed unnecessary Venser's Journal (id: 27802) from Duels of Planeswalkers.
* Removed unnecessary Veteran Armorsmith (id: 27803) from Duels of Planeswalkers.
* Removed unnecessary Veteran Swordsmith (id: 27805) from Duels of Planeswalkers.
* Removed unnecessary Veteran's Reflexes (id: 27804) from Duels of Planeswalkers.
* Removed unnecessary Vicious Hunger (id: 27806) from Duels of Planeswalkers.
* Removed unnecessary Vicious Shadows (id: 27807) from Duels of Planeswalkers.
* Removed unnecessary Violent Ultimatum (id: 27808) from Duels of Planeswalkers.
* Removed unnecessary Viridian Emissary (id: 27809) from Duels of Planeswalkers.
* Removed unnecessary Viridian Shaman (id: 27810) from Duels of Planeswalkers.
* Removed unnecessary Voice of All (id: 27811) from Duels of Planeswalkers.
* Removed unnecessary Volcanic Dragon (id: 27812) from Duels of Planeswalkers.
* Removed unnecessary Volcanic Hammer (id: 27813) from Duels of Planeswalkers.
* Removed unnecessary Volcanic Strength (id: 27814) from Duels of Planeswalkers.
* Removed unnecessary Voracious Dragon (id: 27815) from Duels of Planeswalkers.
* Removed unnecessary Vulshok Berserker (id: 27816) from Duels of Planeswalkers.
* Removed unnecessary Vulshok Heartstoker (id: 27817) from Duels of Planeswalkers.
* Removed unnecessary Wall of Air (id: 27818) from Duels of Planeswalkers.
* Removed unnecessary Wall of Fire (id: 27819) from Duels of Planeswalkers.
* Removed unnecessary Wall of Swords (id: 27820) from Duels of Planeswalkers.
* Removed unnecessary Wall of Vines (id: 27821) from Duels of Planeswalkers.
* Removed unnecessary Wanderer's Twig (id: 27822) from Duels of Planeswalkers.
* Removed unnecessary Wheel of Fortune (id: 27823) from Duels of Planeswalkers.
* Removed unnecessary Wild Swing (id: 27825) from Duels of Planeswalkers.
* Removed unnecessary Wildheart Invoker (id: 27824) from Duels of Planeswalkers.
* Removed unnecessary Windborne Charge (id: 27826) from Duels of Planeswalkers.
* Removed unnecessary Wolfbriar Elemental (id: 27827) from Duels of Planeswalkers.
* Removed unnecessary Woolly Thoctar (id: 27828) from Duels of Planeswalkers.
* Removed unnecessary Wrath of God (id: 27829) from Duels of Planeswalkers.
* Removed unnecessary Wurmcoil Engine (id: 27830) from Duels of Planeswalkers.
* Removed unnecessary Xathrid Demon (id: 27831) from Duels of Planeswalkers.
* Removed unnecessary Yavimaya's Embrace (id: 27832) from Duels of Planeswalkers.
* Removed unnecessary Youthful Knight (id: 27833) from Duels of Planeswalkers.
* Removed unnecessary Zombie Outlander (id: 27834) from Duels of Planeswalkers.
* Removed unnecessary Zombify (id: 27835) from Duels of Planeswalkers.
* Fixed collector number of Terramorphic Expanse from Commander Anthology Volume II.
* Fixing ~1000 missing card art images.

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

**Changes in the card database:**
* Added Gift Pack 2017 set cards.
* Added Gift Pack 2018 set cards.
* Added Ravnica Allegiance Guild Kits set cards.


# Version 3.92 (December 23, 2019)

**Changes in the application:**
* Added MTGO, MTGA, Duels as new Print Type options when classifying cards in your collection.

**Changes in the card database:**
* Added Game Night 2019 set cards.
* Added Ravnica Allegiance Mythic Edition set cards.
* Added Wars of the Spark Mythic Edition set cards.
* Updated mythic editions with high-quality card art.
* Added information about the planes of the cards in an edition. https://github.com/gaddlord/mtg.studio/discussions/310

# Version 3.91 (November 19, 2019)

**Changes in the card database:**
* Added better quality card art for Conspiracy: Take the Crown, Core Set 2019, Throne of Eldraine.
* Updates for the lately banned cards.

**Fixed bugs:**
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

**Changes in the card database:**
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