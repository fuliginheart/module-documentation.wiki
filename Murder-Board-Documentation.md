# Murder Board
Murder Board is a module used to heighten the immersion for investigation-type games, or provide useful group or GM-based tools to visualize and trivialize notetaking procedures.
## Getting Started
### Installing
<table>
<tr>
<td width="40">⚠️</td>
<td>
<b>Keep in mind</b> that this module is only supported for Foundry V13+
</td>
</tr>
</table>

Currently, Murder Board can only be installed if you are a subscriber at the supporter tier and does NOT have an active manifest link, so you must install and update it manually via the download on the Patreon. The steps to install the module are provided in the [post itself.](https://www.patreon.com/cw/FuliginHeart)
### Accessing
In order to access the Murder Board, you must enable it like any other module and then appearing on the main (left) sidebar will have a new icon: 
 
<img width="80" height="72" alt="image-removebg-preview (2)" src="https://github.com/user-attachments/assets/4993a5d3-97fb-41b1-959c-d5608bcaf691" />

After clicking this icon you will be able to fully access the Murder Board canvas.

## Features
### Boards
In order to add images and customize the canvas you must first create a board. You can have multiple boards with their own configurations and set of items at the same time. Players can also be on separate boards of their own choosing. By default a board is first created with a blank background image and nothing on it. The Center View button will center your canvas view on the center, Show Center is a toggle that activates an overlay showing where the center is, and Fullscreen makes the canvas into a Fullscreen.

If you wish to configure the scale, background image, and default settings of a board, you must access board settings by clicking the gear icon at the top of the tab. 


<img width="790" height="45" alt="Screenshot 2025-12-26 185827" src="https://github.com/user-attachments/assets/1a50416d-a142-4ec2-a00a-1ea17359a190" />

In board settings, you can:
* Change the default canvas color. This will appear by default when there is no custom background image active.
* Change the background image to anything of your choosing, it will be layered over your chosen canvas color and stretch to your chosen background scale.
* Change the background scale, this will make the background image larger or smaller, conversely making the canvas items smaller or larger.
* Change the default connection color, this will make all connections start at the color you choose.
* Alter player's permissions to edit the canvas, or allow all players to edit the canvas.
* You may also export or import a JSON of a board of your choosing, allowing you to share or receive others' boards.

### Canvas
When you right-click the Canvas a pop-up will show allowing you to add the item of your choice. All items when uploaded then can be edited by right-clicking on them. Murder Board currently supports 4 types of uploads:
* Sticky Notes
* Text
* Images
* Documents
### Fonts
Most of these items will have text related to them, and by default Murder Board pulls directly from Foundry and your custom fonts.
### Connections
Any item can be **Connected** with each-other by either dragging one into the other or using Ctrl+C on the selected items. You can edit them by right-clicking the connection. Currently you can add a label to them, change their color, or change their size. Every item can be altered to accept or reject connections. 

<img width="414" height="158" alt="image" src="https://github.com/user-attachments/assets/f03f7056-99df-46b8-bb9c-b0706408c68d" />

### Sticky Notes
Sticky Notes provided a seamless way for you to have immersive text on the board. Currently they cannot be re-sized, but you may:
* Change the color of the note.
* Change the text color.
* Change the font.
* Enable a drop-shadow or not.

<img width="320" height="316" alt="image" src="https://github.com/user-attachments/assets/6719e2e2-6a23-4481-945a-57354ab53b96" />

### Text
Text, unlike Sticky Notes allows you to simply place text onto the Board without any image or other item attached to it. Text items do not accept connections by default so they can easily positioned near and over other items. Text items have drag handles to control word wrap if desired.
You may:
* Change the font size.
* Change the text color.
* Change the font.
* Enable a drop-shadow or not.

<img width="314" height="316" alt="image" src="https://github.com/user-attachments/assets/2305e18a-0392-44c1-b6b5-6d509701d7de" />

### Images
Images are a versatile item that allows you to upload any kind of image you want to the board. Players can add their own images by pasting their own image URL or drag-and-dropping. You can also drag-and-drop actor **Images will be automatically uploaded** to a new folder called `murder-board-uploads` in your Foundry User Data. You may:
* Change the image size. A special type of size is: **Polaroid**. This will make the smallest possible image with a custom polaroid background configured for it.
* Change the border color, or make it have none.
* Change the type of fastener. This will change how the image looks like it is attached to the board.
* Enable a drop-shadow or not.

<img width="317" height="285" alt="image" src="https://github.com/user-attachments/assets/53fdbf10-562c-4cef-a30d-608f9a667aff" />

### Documents
Documents, similar to Sticky Notes, create a custom immersive image with a text-overlay. You may:
* Change the document text.
* Change the document size.
* Change the document type to an immersive style of your choosing.
* Alter the type of fastener.
* Change the color of the document.
* Enable a drop-shadow or not.
* Change the effect of the document. This will make it look as if the document were crumpled, torn, or burned.
* Change the document's font.

<img width="322" height="426" alt="image" src="https://github.com/user-attachments/assets/e6787c96-b879-49d2-bc6b-41c81ea42cec" />

## Layering
Murder Board supports a z-index similar to Foundry's default canvas. The UI for it will appear on every item on the canvas, and it allows you to layer items below or above relatively. Items in the front will display above items below, meaning higher numbers take priority. Using the arrow buttons will allow you to quickly bring items to the front or back. Make sure when layering that the items you are layering are rejecting Connections.

<img width="321" height="33" alt="image" src="https://github.com/user-attachments/assets/a65f88c3-461d-4520-8475-478203338685" />

## Groups
Groups are a useful function that allows you to quickly move or alter the z-index of a chosen group of items on the canvas. In order to group a set of items you must select multiple of them and right-click the item and click 'Group'. This will then allow you to move them around together or bring them to the front or back on the z-index. 
## Foundry Native Element Dragging
Murder Board allows you to drag many default Foundry elements right to the canvas. You may drag Actors, Items, Journals, Journal Pages, and Scenes directly to Murder Board. These all behave in specific ways according to the type.
* Actors use the actor portrait.
* Items use the item image.
* Journals create a Document and use the Journal Title as initial text.
* Journal Text Pages create a Document and use the text of the page.
* Journal Image Pages create an Image and use the image of the page.
* Scenes create an Image and use the Image of the scene.
* Journal Page PDFs and Videos are not implemented yet.
## Keyboard Shortcuts
* Ctrl+C - Create connections between selected items
* Ctrl+D - Duplicate selected items
* Ctrl+G - Toggle group/ungroup selected items
* G - Toggle group border visualization