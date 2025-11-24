# Version 3.227 (under development)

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
* Deck Registration settings are saved now in mtrgstudio.conf file instead of separate DeckRegistrationSheet.desk file.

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


For any previous changes check: [Previous Versions](https://github.com/gaddlord/mtg.studio/wiki/Previous-Versions)