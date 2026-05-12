See `src/utils`.

# Hierarchy and Record Builders
Miro Board Items are fetched as a list but we need to transform them into a tree model to render the hierarchy.
The following records index often referenced items in the list for optimized processing:

1. Item Record
2. Connection Record
3. Tag Record

<img width="1013" height="566" alt="image" src="https://github.com/user-attachments/assets/5991ae24-7a7d-4c2e-82b8-33387ca1d463" />

## Steps
1. We [fetch board items](https://github.com/tiles-lab/accessible-whiteboarding/wiki/IV.-Algorithms#fetching-board-items) from the Miro Web SDK.
2. We transform the list of items into `HierarchyItem` tree models.  
  2.1 To optimize transforming the list into a tree structure, we build records to index commonly referenced entities.  
  2.2 We then process each item into a `HierarchyItem` model using the records.  
3. The resulting list of `HierarchyItem` models  are passed to the hierarchy root for rendering.

# Hierarchy Item Metadata
Some visual cues we wanted to expose that BLV users might find useful are related to a topic's tree density: how many sub-topics it contains and how deep a sub-topic goes. Since screenreader navigation can employ breadth or depth-first traversal of the hierarchy, we believe this information will help BLV users anticipate the time and effort needed to explore the topic.

<img width="854" height="495" alt="image" src="https://github.com/user-attachments/assets/7a872be0-6969-4a7c-a5b2-8687a508bc6a" />


## Metadata
We currently have the following metadata:
1. total sub-topics - number of descendant items from Sticky Note tree
2. levels deep - highest number of levels between the Sticky Note and deepest descendant

# Search and Filtering
See `src/utils/search.ts`.

We support the following techniques of filtering the hierarchy:
1. Text Search
2. Filter by type

Note that the direct results are displayed as the first level in the hierarchy, along with their descendants.

<img width="357" height="25" alt="image" src="https://github.com/user-attachments/assets/a2998042-0ec4-41e9-8a0b-118c897a0c7e" />

## Text Search
Users can filter board items by a combination of:
- StickyNote labels, tags, and color
- Text content
- Frame titles and color

This can be extended by adding more properties in the query builder (see `isTextMatch` and `getSearchableText`).

<img width="703" height="319" alt="image" src="https://github.com/user-attachments/assets/5009b6ed-f4a0-40c5-bde1-812372066f82" />

## Filter by type
Combined with text searching, we can further narrow down the list of search results by filtering by board item type:
1. Sticky Note
2. Frame
3. Text

By default, we display all types.

<img width="180" height="106" alt="image" src="https://github.com/user-attachments/assets/ccb5e799-c84a-48cf-a14e-abd21adfd901" />


# Canvas Functions
See `src/utils/canvas-geometry.ts` and `src/utils/canvas-items.ts`.

Miro's Canvas elements do not have a standard way of defining their bounds. Depending on whether an item is positioned relative to the board or a parent (`relativeTo` property), the value of the `origin` property changes:

1. Relative to the board (see [Miro docs](https://developers.miro.com/docs/boards#position-relative-to-the-board))
<img width="594" height="403" alt="image" src="https://github.com/user-attachments/assets/dac0e0ef-b315-4581-bd60-f74c88aec60d" />

2. Relative to the parent item (see [Miro docs](https://developers.miro.com/docs/boards#position-relative-to-parent-items))
<img width="591" height="330" alt="image" src="https://github.com/user-attachments/assets/6dc041af-ebe4-4d0e-b80a-ba66263e845b" />

Here are a few utility typings and functions we developed to normalize calculations. 

```ts
interface Bounds {
  xMin: number;
  yMin: number;
  xMax: number;
  yMax: number;
}
```

1. `getSpatialBounds(): Bounds` - Miro's items' `origin` property is at the center of the element, so we return an absolute position following Miro's canvas coordinate system.
2. `isOverlapping(a: Rect, b: Rect): boolean` - returns true whether two canvas elements overlap. Make sure to normalize both `Rect` with absolute positions.
3. `canBeContainedIn(candidateItem: RelativeBounds, frame: Frame): boolean` - helpful when calculating whether the Frame can completely wrap the candidate item or if we need to expand it.
4. `getAbsolutePosition(item: RelativeBounds, relativeParent?: HierarchyItemType): boolean` - normalizes a relatively positioned element (what Miro returns by default) to absolute bounds (Canvas' center as origin) to facilitate placement calculations.


# Item Placement
See `src/utils/item-placer.ts` and `src/utils/placement-strategy.ts`.

By default, creating new items with Miro's Web SDK does not check for overlaps. This is important when creating items from the prototype so sighted users avoid missing invisible items buried by overlapping elements. 
Miro's Web SDK has a [findEmptySpace()](https://developers.miro.com/docs/websdk-reference-board#findemptyspace) function, which is limited: placing an item within a frame is not possible because it considers that an overlap, and there's no option we can pass to fine-tune this.

So we developed a custom placement algorithm to avoid overlaps.

## Sticky Note and Text Placement Strategy
The current strategy we chose is a spiral to closely resemble how most concept mapping layouts look. New items follow a clockwise placement that spirals out from the parent Sticky Note. By default, the main Sticky Note will be calculated from the center of the frame or board.

<img width="617" height="395" alt="image" src="https://github.com/user-attachments/assets/c46e3c4d-86f1-4bb4-88b1-f414ac69bd31" />

The prototype will be able to support multiple placement strategies by simply defining another function in `placement-strategy.ts` and calling that.

## Frame Placement Strategy
Creating frames follow a grid alignment with top-bottom left-right ordering. Creating a new one would put it to the right of an existing frame.Each row consists of 4 frames and a new row is created below after the row is filled.

<img width="515" height="221" alt="image" src="https://github.com/user-attachments/assets/6de7ea03-4173-4489-90ab-bdefb729dd3d" />

## Expanding Frames
When a frame is full and a new item will risk overlapping an element, the prototype expands the frame to accommodate the new item in its target position.

<img width="773" height="505" alt="image" src="https://github.com/user-attachments/assets/3b7e4aac-3876-42be-9919-b55d4acc014f" />


Steps:
1. First create a new item at the desired absolute position. Using the parent's relative positions will fail because it will be out of bounds.
2. Miro's Web SDK fails to attach a new item to a Frame if any part of the new item is outside the Frame's bounds, so we try to expand the Frame towards that items' bounds with some margin.
3. We then attach the new item to the Frame by calling [Frame.add(item)](https://developers.miro.com/docs/websdk-reference-frame#add).

# Fetching Board Items

This application has a single hook called 'useBoardItems' (located in `src/hooks` unlike the other functions described here) for making sure items in the panel reflect the items on the board.

This handles four distinct paths for updating panel content:

1. Loading initial panel content from Miro
2. Refreshing content at scheduled intervals
3. Triggering [updates from the panel](https://github.com/tiles-lab/accessible-whiteboarding/wiki/IV.-Algorithms#updating-the-board)
4. Triggering updates from Miro's native [event listeners](https://developers.miro.com/docs/websdk-reference-ui#on)

It also ensures that the focus of a user's keyboard remains steady even when panel content updates.

```mermaid
flowchart TD
    Mount([Hook mounts]) --> InitFetch[miro.board.get]
    Mount --> Fallback["Fallback timeout (50 ms)"]
    InitFetch -->|resolves first| SetItems[setItems]
    Fallback -->|fires first| SetItems

    subgraph "Ongoing updates"
        Poll["Polling interval (5 000 ms)"] --> Refresh
        Broadcast["BroadcastChannel message\n(notifyBoardUpdate called by modal)"] --> Refresh
        Refresh[refresh: miro.board.get] --> SetItems
        MiroCreate["Miro event: items:create"] --> AppendItems[setItems — append]
        MiroDelete["Miro event: items:delete"] --> FilterItems[setItems — filter out]
    end

    SetItems --> Render([Re-render])
    AppendItems --> Render
    FilterItems --> Render
    Render --> FocusRestore["useLayoutEffect: restore focus\n(focusedIdRef)"]
```

## Steps

1. Call `miro.board.get()`. Wait 50 ms for the function to resolve, then use its data to set items in the panel. If it does not resolve within the allotted time, the function uses fallback data instead. If the call to get board items from Miro resolves first, the fallback items are never used.

2. Create a `refresh` callback function that resets the items the hook returns with fresh data from Miro.

3. Store the `id` of the element the user is currently focused on before updating state using a layout effect that re-focuses the same element after re-rendering.

4. Define a polling interval (currently 5 seconds) to call the `refresh` function. We call the `refresh` function at this rate to make sure we capture any updates users make outside of the current panel.

5. Subscribe to a broadcast channel shared with the `notifyBoardUpdate` function. We also call the `refresh` function whenever there is an update in this channel.

6. Listen to events that Miro covers (i.e. `miro.board.ui.on('items:create', ...)` and `miro.board.ui.on('items:delete', ...)` and use the data returned from these event listeners to update panel items.

# Updating the Board

As mentioned in the [Known Limitations](https://github.com/tiles-lab/accessible-whiteboarding/wiki/IV.-Known-Limitations#miro-web-sdk) section, Miro does not provide an event for listening to updates from board items that covers all types of data updates. (As of writing this, the [event listener](https://developers.miro.com/docs/websdk-reference-ui#on) for board item updates only covers updates to the positioning or dimensions of an item. Updates to its text content, for example, are not currently covered.)

To address this limitation, the application uses its own utility function, `notifyBoardUpdate`, to update the content of the application. The `notifyBoardUpdate` function relies on functionality established in the `useBoardItems` hook discussed previously.

Steps:
1. It opens a new [broadcast channel](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel) using a shared channel name (`'accessible-whiteboarding-board-update'`).
2. It posts a `null` message to all other same-origin browser contexts that are subscribed to the channel.
3. It closes the channel (no response anticipated).

We should call this function whenever we **edit** board content. Miro's native event listener can handle some actions (e.g. deleting, adding), but whenever an action involves updating an item, we need to call this utility to receive an immediate update to the board items on the panel. Although the edit modal explicitly edits items, some other actions (e.g. adding an item) can also qualify as editing an item whenever item creation is split across multiple steps. For this reason, the application calls `notifyBoardUpdate()` both when editing and adding items.

# Launching Modals

To perform CRUD actions on the board, we select one of the buttons in an [item located on the panel](https://github.com/tiles-lab/accessible-whiteboarding/wiki/II.-Architecture#tree-board-items). After a user selects a button, a modal appears.

We launch these modals by calling any of the following open modal functions:
- `openAddModal()`
- `openConnectModal()`
- `openDeleteModal()`
- `openEditModal()`

Each function accepts some number of properties dependent on the type of modal being opened. For example, the edit modal requires a title, item, fields (i.e. the type of fields to edit), and optionally, a parent ID. Additionally, each modal requires an `action` property that is defined within the respective open modal function itself.

Steps:
1. Call `miro.board.ui.canOpenModal()` to confirm no other modal is open (i.e. that we can currently open a new modal)
2. Call `miro.board.ui.openModal` using a generic type that corresponds the type of modal being opened (e.g. `<AddModalProperties>`)

# Playing Earcons

Earcons are short audio cues that convey a particular meaning without using words. We use them when users focus on board items to signal the fill color of a sticky note. When the summary of a sticky note receives focus, the earcon plays.

The `useAudio()` hook handles playing audio on keydown. The `useEarcon()` references the `useAudio()` after mapping the fill color of a sticky note to a particular sound.

## Map of Colors to Earcon Sounds

Base Color | Light Color | Dark Color | Base Sound | Light Sound | Dark Sound
-- | -- | -- | -- | -- | --
Yellow | Light Yellow | -- | Swell | Shakuhachi |  
Orange |   |   | Bassoon |   |  
Red |   |   | Tuba |   |  
Pink | Light Pink |   | Cello | Erhu |  
Violet |   |   | Piano |   |  
Blue | Light Blue | Dark Blue | Steel Drum | Handpan | Kulintang
Cyan |   |   | Harpsichord |   |  
Green | Light Green | Dark Green | Bass Drum | Udu | Kick Drum
Gray |   |   | Electric Guitar |   |  
Black |   |   | Guitar |   |  