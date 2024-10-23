# Version 3.207 (under development)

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

For any previous changes check: [Previous Versions](https://github.com/gaddlord/mtg.studio/wiki/Previous-Versions)