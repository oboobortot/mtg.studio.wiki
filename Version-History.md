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
* Added a table view for search results with a column chooser, saved column layouts, a page total, copying of the visible columns and your own colour-coding rules for rows.
* Added a "unique printings" switch that shows each card once, and an "Owned only" switch that limits results to cards in your collections.
* Added Browse to explore the whole card pool, a Random card button, recent-search suggestions and the "/" key to jump to the search box.
* Added saved filter profiles and card bookmarks.
* Added export of search results to CSV, printable HTML, text, XML, Excel and PDF.
* Added a card detail window (from search, decks and collections) with rules text, abilities, combos, similar cards, reprint notes, cycles, other printings, format legality badges and the decks that use the card.
* Added curated card notes in the card detail, grouped by source (Card of the Day, reviews, rulings, trivia), each section collapsible.
* Added previous/next and arrow-key navigation, Copy card name, Flip for double-faced cards, Save image, and quantity, foil and signed choices when adding a card from the card detail.
* Added "Find on" links to Gatherer, Scryfall, TCGplayer, eBay and Google.
* Added cultured mana symbols and ability icons across the app, and a floating full-card preview when hovering cards (with a size setting).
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
* Added deck statistics: mana curve, colors, types, editions and rarity, a Mana Analyzer, a Power/Toughness Analyzer, mana sources compared with the cultured mana needed, a per-turn mana curve and a deck strategy reading. Unrecognized cards are left out and counted.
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
* Added a notifications centre for announcements, which you can archive.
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
* Fixed the demo staying active after signing out, demo search ignoring what you typed and demo statistics treating every card as colourless.
* Fixed the MTG Studio logo and header icons: the logo returns to the home page, and icons sit centred in their buttons.
* Fixed Marvel Universe showing the Spider-Man set symbol.

**Behind the scenes:**
* Faster first load: Playtest and the camera scanner load only when opened, the page draws before the full stylesheet arrives, sets and banned lists are cached on your device, and compression roughly halves load times on slow connections. The home page scores 98 to 100 for mobile performance.
* The mtg.studio security certificate now renews automatically.
* Strengthened security: a strict content security policy, limits on repeated sign-in and password reset attempts, safer handling of search and import input, and no internal details in error messages.
* Saving a deck or collection again after a dropped connection no longer creates a duplicate, and you stay signed in when the server restarts for updates.
* MTG Studio uses its own private crash reporting instead of a third-party service, and reports from automated browsers and crawlers are ignored.
* Every change is checked automatically for accessibility (WCAG AA), complete translations in all 36 languages and correct behaviour in Chrome, Firefox and Safari.

**Other:**
* Added an MTG Studio server for AI assistants (MCP) that can search cards and read and manage your decks, collections and feedback, with an optional read-only mode.
* Retired the previous Flutter-based web app.

# Version 3.231 (not yet released)

**Changes in application:**
* Added six formats to deck legality checks and reports: Oathbreaker, Historic, Alchemy, Explorer, Timeless and Historic Brawl.
* Added a health check when your collection opens, with an automatic backup and an offer to restore it if the collection file is damaged.
* Added Price, Price Low and Price High columns to the CSV collection export.
* Added set symbols for The Big Score Promos and MagicFest 2026.
* Rebuilt the deck statistics charts (colours, rarity, card types, mana curve, mana production and power analyzer) on a new charting engine.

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