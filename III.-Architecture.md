# Web App

## Modules
The web app is organized into folders by module:

```ts
data
|- sample-items.json
|- // other offline data useful for prototyping
src
|- components // React components to render the prototype hierarchy
|- config // Global config objects
|- hooks // React hooks
|- styles // css styles the components
|- utils // helper functions, NOTE: should be split further into modules
app.tsx // root hierarchy with search function, NOTE: search functionality should be separated
modals // all CRUD functionality
```

# React Components
See `src/components/hierarchy.tsx`.

The current Miro board is represented as a hierarchy in the prototype. Among the various [board item types](https://developers.miro.com/docs/miro-web-sdk-board-items-crud) Miro offers, our prototype only supports the following:
* Frames
* Clusters
* Sticky Notes
* Text

Anything else will not appear in the hierarchy.

## Board Item Representations
Each Miro Board Item is represented as a list item in the prototype hierarchy. If a board item is considered a tree, it is rendered as a collapsible `<detail>` element with all its children and descendants listed underneath.

1. `<HierarchyBoard>` - represents the current Board as the top-level list item. All direct children are listed under it.
1. `<BoardItem>` - generic component reused by non-tree board items, rendered as an `<article>` element.
1. `<TreeBoardItem>` - generic component reused by tree board items, rendered as a `<detail>` element to allow for collapsing the list.

## Tree Board Items

<img width="278" height="479" alt="image" src="https://github.com/user-attachments/assets/31345b72-6f83-43b7-b892-92a2f65b2666" />

1. `<FrameTypeBoardItem>` - represents a [Frame](https://developers.miro.com/docs/websdk-reference-frame)
1. `<ClusterTypeBoardItem>` - represents a Cluster, technically a [Frame](https://developers.miro.com/docs/websdk-reference-frame) but we choose to render it distinctly
1. `<StickyNoteTypeBoardItem>` - represents a [Sticky Note](https://developers.miro.com/docs/websdk-reference-sticky-note)

### Frames
Frames contain either a Sticky Note or a Text board item. While visually Frames can overlap and look like one is enclosed inside a bigger frame, we cannot nest frames in the prototype hierarchy. All frames are technically listed as direct children of the Board.

<img width="1109" height="459" alt="image" src="https://github.com/user-attachments/assets/207ea31b-6a8a-4dcc-b41e-b7b83b70bea8" />

### Clusters
Clusters are technically Frame types. Even though they are semantically and visually distinct, Miro chooses to set its `type` attribute to `frame`. The only metadata we have to differentiate Clusters from a basic Frame is when their label is prefixed by `Cluster: `.
NOTE: Minor bug, it's showing `Frame:` in the prototype but it should be `Cluster: `.

<img width="572" height="309" alt="image" src="https://github.com/user-attachments/assets/12f3e85b-920b-40f6-8148-c1e1005f6683" />


### Sticky Notes
Sticky Notes are connected to other Sticky Notes or Text board items through unidirectional arrows.
A Sticky Note can be connected to multiple children.
NOTE: We currently do not support looping or cyclic graphs. A child Sticky Note cannot loop back to a parent or ancestor.

<img width="884" height="481" alt="image" src="https://github.com/user-attachments/assets/0d029bbe-72a9-4750-b59a-ff5000080e5b" />


## Non-tree Board Items
1. `<TextTypeBoardItem>`

<img width="918" height="142" alt="image" src="https://github.com/user-attachments/assets/448e213f-7c66-4d7a-a7ce-2f8a071739e3" />

## Unsupported Board Items
1. `<UnsupportedTypeBoardItem>`

Note: While we do not render unsupported board items in the list, we still define a custom component as a clean fallback.

<img width="712" height="255" alt="image" src="https://github.com/user-attachments/assets/24247da9-4b59-4138-b697-59a9f588e065" />

# Utilities