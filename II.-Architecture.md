# Web App

## Modules
The web app is organized into folders by module:

```ts
data
|- sample-items.json
|- // other offline data useful for prototyping
src
|- assets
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

# Modals

While the application itself opens in a [panel](https://developers.miro.com/docs/app-panels-and-modals#panel), actions you can take within the application typically open in a [modal](https://developers.miro.com/docs/app-panels-and-modals#modal).

Modals exist inside of their own iframe and render with their own instance of React.

## File Structure

```ts
components // Render inside of the React div
|- AddModal.tsx
|- ConnectModal.tsx
|- DeleteModal.tsx
|- EditModal.tsx
inputs
|- ColorOptions.tsx
|- InputElement.tsx
|- RichTextInput.tsx
index.html // Creating a div for the React component
index.tsx // Creating the React component modals render with
```

## Rendering Modals

After the user [opens a modal](https://github.com/tiles-lab/accessible-whiteboarding/wiki/III.-Algorithms#launching-modals), the modal window opens and displays it content using a React component created in `index.tsx`. There are three parts to this component: a heading/title, action-specific content, and user feedback.

### Headings/Titles

<img width="688" height="80" alt="Screenshot of a Modal with a heading of 'Add Text'" src="https://github.com/user-attachments/assets/e4807d63-a507-475f-9ab3-7d412492b37d" />

Each modal renders with a heading specific to the action it performs. This heading should match the title of the modal itself and is the first content the user focuses on. Due to lack of control over how this iframe renders, we manually adjust the focus of the modal to match the heading. Refer to the [Known Limitations](https://github.com/tiles-lab/accessible-whiteboarding/wiki/IV.-Known-Limitations#modals) section for further information.

### Action-Specific Content

Refer to the [Modal Types](https://github.com/tiles-lab/accessible-whiteboarding/wiki/II.-Architecture#modal-types) section for further information.

### User Feedback

We wrap network requests involving form data submission in try/catch blocks for error-handling and also to provide feedback with users. We typically call `handleError` in the catch block and `handleToast` when all calls have been successfully made.

#### Error Handling

<img width="467" height="274" alt="Screenshot of the Delete Sticky Note modal with a failure message of 'Error deleting item'" src="https://github.com/user-attachments/assets/23f805f5-2d88-4710-959b-7fd33dcb18bf" />

<img width="489" height="57" alt="Screenshot of the error message in the console after failing to delete a sticky note" src="https://github.com/user-attachments/assets/5ec3c42d-20f7-41b5-806b-c0e57816ef72" />

A `handleError` function accepts two arguments: a simple, developer-created error message to display to users and an error object (of `unknown` type) to display in the console.

#### Success Handling
<img width="544" height="174" alt="Screenshot of the Edit Frame modal with a success toast of 'Item edited'" src="https://github.com/user-attachments/assets/9fdc7709-0c0f-4dd1-9ec2-00e277bb5930" />
A `handleToast` function accepts a developer-created message as an argument to display to users. After 2 seconds, it closes the modal.

## Modal Types

### Add

<img width="729" height="519" alt="Screenshot of the Add Sticky Note modal" src="https://github.com/user-attachments/assets/87b316e9-dd00-48f5-8e2a-aaf1bbdb9bd8" />

The add modal renders a form for creating a new (supported) board item. It looks at the shape of the `modalData` it receives to infer the item type. It then uses this item type to determine field definitions to pass to [`InputElement`](https://github.com/tiles-lab/accessible-whiteboarding/wiki/II.-Architecture#modal-input).

On submit, it reads `formData` and uses a `create` method from Miro determined by the item type. Then, it calls `placeItem` to [position the new item relative to its parent in the hierarchy](https://github.com/tiles-lab/accessible-whiteboarding/wiki/III.-Algorithms#item-placement), where its hierarchy parent is determined by the `hierarchyItem` property on `modalData`.

This modal also uses increments a `resetKey` state value to force InputElement to remount and clear its internal state. This is helpful when working with color maps.

Refer to [selecting a parent frame](https://github.com/tiles-lab/accessible-whiteboarding/wiki/II.-Architecture#selecting-a-parent-frame) in the edit section for more information about creating items assigned to a parent.

### Connect

<img width="723" height="522" alt="Screenshot of the Sticky Note Connections modal" src="https://github.com/user-attachments/assets/8a5d4500-e554-4fa5-a3cc-49953b83dce0" />

The connect modal manages connector relationships between board items. As noted elsewhere, only bidirectional connections are supported.

The modal displays a list of connections an item currently has and allow users to remove these connections using a remove button. It also displays a list of items that are currently available to connect to and allows users to add connections to these items using an add button. When a user creates a connection from an item, the item they create the connection from is considered the parent in the relationship.

These connections use a snapped right-to-left [connector type](https://developers.miro.com/docs/connector_intro).

### Delete

<img width="470" height="269" alt="Screenshot of the Delete Text modal" src="https://github.com/user-attachments/assets/10279980-e249-4224-b613-ba4653ce6cf6" />

The delete modal is a confirmation dialog. It is also the only modal to open at a smaller size (300 px width x 150 px height, as opposed to 600 px width x 400 px height).

This modal offers two options: confirm and cancel. On confirm, it fetches the item corresponding to the item ID and removes it from the board.

### Edit

<img width="722" height="523" alt="Screenshot of the Edit Text modal" src="https://github.com/user-attachments/assets/15724404-c985-4fe9-9272-5f0d16b60a1f" />

The edit modal renders with data that the existing item pre-populates.

On submit, it uses the existing item's ID to fetch the item from Miro, iterate over the form fields to update each value (using dot-notation path splitting to update nested item properties without needing knowledge of their structure), and saves and syncs the item.

### Selecting a Parent Frame

Both the add modal and the edit modal fetch all existing frames on the board (via `fetchParentIds`) and forwards these IDs and titles to the `InputElement` to populate a [parent frame selector](https://github.com/tiles-lab/accessible-whiteboarding/wiki/II.-Architecture#parent).

If an item already exists and has a `parentId` we would like to change, we must first disconnect that item from its previous parent (`disconnectFromParent()`, then calling the `sync` method on the item). We can then [place the item](https://github.com/tiles-lab/accessible-whiteboarding/wiki/III.-Algorithms#item-placement) appropriately in an empty space on the board. Likewise, when we want to edit an item such that it no longer has a parent ID (i.e. its parent is the board itself), then we should call `findFramePlacement()` to find an empty space on the board.

## Modal Input

To make the code more reusable, a single `InputElement` component exists that renders an input using **implicit labeling**.

The `InputElement` maps a field `fieldType` to an appropriate UI component. It uses other properties from the `field` property from either `AddModalData` or `EditModalData` to further determine/fill out properties for a selected UI component. The `InputElement` also accepts an optional `parentFrames` attribute used exclusively in the [parent input](https://github.com/tiles-lab/accessible-whiteboarding/wiki/II.-Architecture#parent) component.

Some components (defined further in the following sections) are custom components. By default though, the `InputElement` will return a standard `input` element whose `type` is determined by the `fieldType` property.

### Color Map

<img width="630" height="435" alt="Screenshot of a field labeled 'Fill Color' that uses a color map input" src="https://github.com/user-attachments/assets/4b73b1d2-7694-456d-8aad-dd0f1e631c68" />

Sometimes Miro allows users to choose any color they would like for a field. At other times, Miro limits the user to a specific range of colors. The color map component renders a select element that limits user selection to this specific range of colors. When no option has been selected, the light yellow option renders as the default.

The `ColorOptions` component refers to an object that defines the possible values Miro accepts as colors for sticky notes.

### Color

<img width="262" height="325" alt="Screenshot of a 'Style.fillColor' field that uses an optional color picker input" src="https://github.com/user-attachments/assets/4f139fbe-6d0f-4d3e-9953-8d77f93461d6" />

In contrast to the color map component, there are other times when Miro allows the user to select any color they would like. However, the user is not required to pick a color, and, when no color is present, the color should be considered transparent.

To create a transparent item, the form data should not send a color value to Miro. However, the native browser color picker does not allow users to "clear" out color values, so a color value (by default black) will always be sent. To circumvent this issue, this component wraps the color input inside of a checkbox toggle so that the user can choose whether or not they would like to set a color. When they do not want to select a color, the form data will not send a color and thus we achieve the transparent color. This input is hidden and disabled when the checkbox is unchecked.

Note that when if a user **is** required to pick a color, the default input component will handle rendering the input.

### Parent

<img width="617" height="167" alt="Screenshot of a 'Frame' field that uses the parent input" src="https://github.com/user-attachments/assets/47f26859-34c5-43c4-b506-7b15d715d434" />

This renders a `select` element that allows users to reassign the parent frame of an item. By default, the parent frame for an item is the "Board" option (i.e. an empty value, no parent). When an item has a parent, the `select` element renders with that parent pre-selected.

This component renders option using the title of the frame. However, the value of each option is its ID.

### Rich Text/Extended Rich Text

<img width="610" height="120" alt="Screenshot of a 'Content' field that uses the non-extended rich text input" src="https://github.com/user-attachments/assets/27ed1611-c522-4344-9b5d-3d7bc3d44743" />

<img width="605" height="122" alt="Screenshot of a 'Content' field that uses the extended rich text input" src="https://github.com/user-attachments/assets/a94e80e4-9fc5-4c4d-98b0-0138584117c7" />

Some Miro fields offer input in rich text. These fields accept input in HTML, render it as rich text, and then return output in HTML again. (Miro selectively offers list input, so the difference between choosing the `extended` variant or not is the ability to add semantic list items.)

Instead of installing an additional package to handle rich text input, the `RichTextInput` is our own custom, HTML-based rich text editor. The editor directly manipulate the DOM for formatting operations instead of relying on [execCommand](https://developer.mozilla.org/en-US/docs/Web/API/Document/execCommand), which has since been deprecated. The editor syncs HTML content with a hidden `<input>` element that leverages a `syncToHidden()` function. This way, the form that renders the rich text input can read the value on submit through `FormData`. When the user is editing an existing item (i.e. an item with existing rich text), the `currentValue` of the form writes directly to the editor's `innerHTML`.

The component has a toolbar that gives users access to the same formatting options available in Miro. Each button calls the `handleButtonMouseDown` function which prevents the default action (i.e. the focus changing) before the operation completes.

| Toolbar Item | Implementation Strategy |
| ------------ | ----------------------- |
| Inline elements (`strong`, `em`, `u`, `s`, `a`) | `insertAtCursor` wraps the current select in the tag (or otherwise, unwraps it if the cursor is already inside of the tag) |
| Line breaks (`br`) | `insertAtCursor` inserts a raw break node at the cursor point |
| Lists (`ul`, `ol`) | `insertList` wraps the current paragraph in the selected list type (or otherwise either toggles the list off if the selection is already inside of a list; or switches between list types if the selection represents a different list type) |
| Link insertion | Opens a prompt window where users can enter link text/URL. Before opening the prompt window, we save the current selection so that we can restore it once the prompt window closes |

The behavior of the `ENTER` key (adjusted using the `handleKeyDown()` handler) changes depending on the context. Generally, it creates a new paragraph element. However, exceptions to this are listed in the following table.

| Context | Enter Key Behavior |
| ------- | ------------------ |
| Inside of a list item element | Splits the list item into sibling list items |
| Inside an empty list item element | Inserts a new paragraph element after the list and exits the list |
| Inside of a paragraph element | Splits the paragraph into two paragraph elements |

Additionally, the rich text input only supports plain-text pasting to improve predictably and consistency.