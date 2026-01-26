# Murder Board Changelog

***
## 1.6.0 - 2026.01.12

### Major Features

- GM can now hide and reveal any Item on the board. Connections to and from hidden Items are also hidden until revealed.
- GMs and Players can now Lock Items, preventing them from being rotated, moved, resized, etc..
- Connections can now be shown above or below Items via a per-board setting.

## Bug Fixe

- Prevented delete events from propagating to Foundry scenes from Murder Board.

## 1.5.0 - 2026.01.12

### Major Features

- **Free Resize for All Items:** Drag corner handles to resize Notes, Text, Images, and Documents
  - Real-time visual feedback during resize
  - Persists across sessions

- **Visual Rotation Handle:** Green circular icon above selected item
  - Drag to rotate freely, hold Shift to snap to 15° increments
  - Complements existing CTRL+SHIFT+wheel rotation

- **Enhanced Board Settings Panel:**

  - Default Font selection (applies to new items)
  - Default Font Color picker
  - Default Connection Color picker
  - Default Connection Size slider
  - Per-board permission controls (view/edit restrictions per player)

- **Connection Labels and now Full Text Items:**
  - Can be fully repositioned, styled, and sized just as any text item. 

### UI/UX Improvements

- Right-click and drag to pan the Murder board. This is consistent with Foundry scene defaults. 
- Replaced custom inline editing with ApplicationV2 dialog system for consistent form styling
- Unified creation flow for all item types (Documents now show dialog before creation)
- Font dropdown in context menus now full-width for better visibility
- Connection toggle button redesigned as icon-only, repositioned to bottom-left
- Board Settings panel reorganized: Delete button left-aligned, Save/Cancel right-aligned
- Import/Export buttons moved to main toolbar (between Settings and View Controls)
- Edit button in context menu repositioned to the top after z-index controls

## Import/Export

- Import always creates a new board instead of overwriting current board
- Imported boards automatically named with "- Imported YYYY-MM-DD" suffix
- Board selector dropdown properly updates after board deletion
- Fixed board data preservation during import (items and connections now properly imported)

### Bug Fixes

- Fixed Text items to edit displayed content (data.text) instead of internal label
- Added backwards compatibility for Document items missing data.text property
- Fixed connection labels to properly populate text in edit forms
- Board Settings dialog now closes properly after board deletion
- Board selector updates correctly after deletions
- Replaced deprecated Dialog.confirm with ApplicationV2's DialogV2.confirm
- Fixed EEXIST error handling for directory creation during import

### Performance Optimizations

- Applied requestAnimationFrame throttling to all mouse operations (rotation, panning, dragging, resizing, box selection, hover)
  - Ensures smooth 60fps maximum instead of hundreds of redraws per second
- Added viewport culling for connections (skip off-screen connections)
- Optimized hit detection to use cached board data
- Removed intermediate saves during drag operations (only save on mouse up)
- Fixed socket echo loops that caused repeated broadcasts

### Technical

- Connection labels default to `acceptsConnections: false`
- Improved synchronization and socket message handling
- Better dimension calculation for all item types


## 1.3.0 - 2025.12.23

### Changed Stuff **IMPORTANT!**

- Moved board storage from Scenes to World. This allows you to see all of your boards regardless of which scene you're on. An automatic migration will happen the first time you load a world with this version installed. You can see the details and results in the dev console (F12).

### New Stuff

- Groups are now in Murder Board! Select a bunch of stuff and use the context menu option to Group them. Or use one of the new shortcuts (see below).
- Font selection dropdown added to all relevant Item context menus.

#### New Keyboard Shortcuts:
- Ctrl+C - Create connections between selected items
- Ctrl+D - Duplicate selected items
- Ctrl+G - Toggle group/ungroup selected items
- G - Toggle group border visualization

### Technical Improvements
- Fixed (hopefully) canvas artifact issue on certain setups.
- Canvas renderer enhancements for group border rendering
- Enhanced error handling and logging

## 1.2.1 - 2025.12.14

### Fixed

- Custom fonts now render in the font select dropboxes

### Changed

- Removed delete confirmaiton dialoge when deletign items from the board.

## 1.2.0 - 2025.12.14

### Added Features

**Custom Board Background Images**
- You can now add any image you want to act as the board background. It will sit below everything on the canvas at the canvas' center and remain in place when pannning or zooming.
- You can scale the image up or down via the slider in Board Settings. This can be used to fine tune how things look or how big of a board you want.

**New Text Items**
- Text items can now be created directely and moved arounf the board
- Text items do not accept connecitons by default so that they can easily positioned near and over other items.
- Text itmes have drag handles to control word wrap if desired.
- Scale in Edit or by using the right-click context menu slider.
- Any font you have installed in Foundy can be used. (see below)

**Foundry Font Integration**
- All items and modal panels now use font selectors that pull directly from Foundry and your custom fonts.

**File Picker Support**
- Multi-platform file picker integration for Forge, Sqyre, and standard Foundry
- Handlebars helper `{{#file-picker type="image"}}` for reusable file picker buttons
- Added better file picker support to item dialogs and board settings dialog
- Unified file picker implementation across all dialogs ahead of Defiler integration.

**Color Picker Improvements**
- Module-wide implementaiton of 5 last used color swatches in addition to picker

**Foundry Native Element Dragging**
- Added ability to drag many Foundry elements directly to the canvas. This will be expanded greatly in upcoming releases.
- Added ability to drag Actors, Items, Journals, Journal Pages, and Scenes directly to Murder Board. These all behave is specific ways according to type.
  - Actors use actor portrait
  - Items use item image
  - Journals create Document and use Journal titel as initial text.
  - Journal Text Pages create Document and use the text of the page.
  - Journal Image Pages create Image and use the image of the page.
  - Journal Page PDFs and Videos not implemented yet.
 



### Bugs Squashed

**Canvas & Layout**
- Fixed canvas display issues - now properly fills entire window
- Fixed gray background artifacts on load and resize
- Fixed window layout cascade via `setPosition()` trigger
- Removed window position/size memory system

**Context Menu**
- Fixed critical stale closure bug affecting multiple context menu handlers:
  - Fastener buttons no longer reset when changing other options
  - Font color buttons maintain state across multiple changes
  - Shadow buttons preserve settings when switching between options
  - Size buttons no longer reset when changing other properties
  - Paper type buttons maintain selection
  - Document size buttons properly apply changes
  - Document effect buttons apply effects without reverting previous changes
  - Effect intensity slider and seed slider work independently without interfering
  - Border color buttons apply colors without resetting image size
- Fixed issue where changing one context menu option would reset others to stale values

**Image Handling**
- Fixed transparent image rendering (removed blocking white background)
- Transparent images now display correctly with proper alpha channels
- Fixed item-image dialog layout (button and input now stack vertically)

**Document Sizing**
- Added missing `xlarge` document size configuration
- X-large documents now properly larger than large documents
- Fixed sizing mismatch between UI options and canvas rendering

**UI & Styling**
- Removed toolbar hover effect that turned white in dark mode
- Dark mode styling now stable and consistent
- Fixed input field naming mismatches

**Error Handling**
- Fixed `addRecentColor()` error in Document Item Dialog (changed to `addColorToPalette()`)
- Fixed "Please provide an image URL" error when dragging scenes without images


## 1.0.0 - 2025.12.3

### Initial Release