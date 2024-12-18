# Version 3.215 (under development)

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

For any previous changes check: [Previous Versions](https://github.com/gaddlord/mtg.studio/wiki/Previous-Versions)