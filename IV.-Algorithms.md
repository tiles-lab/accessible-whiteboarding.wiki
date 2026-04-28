See `src/utils`.

# Hierarchy and Record Builders
Miro Board Items are fetched as a list but we need to transform them into a tree model to render the hierarchy.
The following records index often referenced items in the list for optimized processing:

1. Item Record
2. Connection Record
3. Tag Record

<img width="1013" height="566" alt="image" src="https://github.com/user-attachments/assets/5991ae24-7a7d-4c2e-82b8-33387ca1d463" />

## Steps
1. We fetch board items from the Miro Web SDK.
2. We transform the list of items into `HierarchyItem` tree models.  
  2.1 To optimize transforming the list into a tree structure, we build records to index commonly referenced entities.  
  2.2 We then process each item into a `HierarchyItem` model using the records.  
3. The resulting list of `HierarchyItem` models  are passed to the hierarchy root for rendering.

# Hierarchy Item Metadata
Some visual cues we wanted to expose that BLV users might find useful are related to a topic's tree density: how many sub-topics it contains and how deep a sub-topic goes. Since screenreader navigation can employ breadth or depth-first traversal of the hierarchy, we believe this information will help BLV users anticipate the time and effort needed to explore the topic.

<img width="798" height="501" alt="image" src="https://github.com/user-attachments/assets/0668f926-e47d-40b9-be1b-8f3a7e1cb59e" />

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

