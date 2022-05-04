MTG Studio is Drag and Drop enabled.

You can drag and drop cards between the cards database and the deck. And vice versa.


**Select cards:** You must click with the **left mouse button** on a row in the grid in order to select a card.

The selected cards is can be distinguished by its highlighted color.

If you wish to make a multiple selection (select many cards at a time), hold the Ctrl key from the keyboard while clicking on a row.

Multiple rows will be highlighted.


If you wish to remove a card from the selection, hold **Shift** key from the keyboard and click on a card which you would like to exclude from the selection.

While dragging cards are drawn with transparency:

![showdraggedcard_scrnsht](https://user-images.githubusercontent.com/279005/166836570-0b62191b-442d-4173-9ce8-b994e66ce3a5.png)

**Dragging from Cards Grid to Deck:**

| Cursor      | Description |
| ----------- | ----------- |
| ![Nodropcard](https://user-images.githubusercontent.com/279005/164325912-e57d8f6d-46bf-45b9-9da9-a2d35eaa8e3e.gif) | You **can not drag** the selected cards into the deck. Perhaps there is not a deck opened. |
| ![Dragcard](https://user-images.githubusercontent.com/279005/164325989-099bbfac-ec28-4c84-a4c4-51ee1ffa1ef8.gif) | You have **selected one card** from the Cards grid and you can drop it in the deck. The card will be added to the deck with deck quantity equal to 1 and sideboard quantity equal to 0. If the card is already present in the deck, its deck quantity will be increased. |
| ![Dragcards](https://user-images.githubusercontent.com/279005/164326216-fe2e7dec-e831-4325-bda6-41678641cb0b.gif) | You have **selected more than one** card from the Cards grid and you can drop them in the deck. The cards will be added to the deck with deck quantity equal to 1 and sideboard quantity equal to 0. If a card is already present in the deck, its deck quantity will be increased. |
| ![Dragcards4](https://user-images.githubusercontent.com/279005/164326341-71a031e1-f734-45f2-b4ad-2289b8c00d0b.gif) | You have **selected more than one card** with **Ctrl** key pressed during dragging. The cards will be added to the deck with deck quantity equal to maximum number of same cards and sideboard quantity equal to 0. If a card is already present in the deck, its deck quantity will be increased by maximum number of same cards but not more than the maximum number of same cards. |
| ![Dragcards4](https://user-images.githubusercontent.com/279005/164326467-57a75103-a09e-4fb2-905c-6a147b7c2355.gif) | You have **selected more than one card** with **Shift** key pressed during dragging. The cards will be added to the deck with deck quantity equal to 0 and sideboard quantity equal to 1. If a card is already present in the deck sideboard, its sideboard quantity will be increased. |
| ![Dragcards4](https://user-images.githubusercontent.com/279005/164326555-c10713af-e6e7-488b-8411-aa871d40e99e.gif) | You have **selected more than one card** with **Ctrl and Shift** keys pressed during dragging. A dialog box will appear and prompt you for the exact number of card duplicates you want to add to the deck cards. The cards will be added to the deck with deck quantity equal to specified number of duplicates and sideboard quantity equal to 0. If a card is already present in the deck, its deck quantity will be increased. |

**NOTE:** If the deck quantity has already reached the maximum number of same cards in the deck, the card would not be added.

By default the maximum number of same cards in the deck is equal to 4 (as described in General Rules).

This value can be edited in View | Options | Deck dialog box.


**Dragging cards from Deck to Cards Grid:**

You can select cards from the Deck in the same manner as you select cards in the Cards Grid. Multiple selections are allowed.

Drag and drop cards from the Deck to the Cards Grid will cause the deck quantity of the selected cards to decrease.

If the deck quantity reaches 0 the card is automatically removed from the deck.
 