# Background

While the application itself opens in a [panel](https://developers.miro.com/docs/app-panels-and-modals#panel), actions you can take within the application typically open in a [modal](https://developers.miro.com/docs/app-panels-and-modals#modal).

Modals exist inside of their own iframe and render with their own instance of React.

# Actions

## Add

## Connect

To avoid reading through long text/sticky notes, this approach truncates them after the first 15 characters. There is currently no way to view the full content of the item.

## Delete

## Edit

# Functionality

## Board Updates

Miro provides an [event listener](https://developers.miro.com/docs/websdk-reference-ui#on), but this listener does not cover all possible events with board items. (For example, deleting and adding items have dedicated listeners, but listening to item updates is currently an experimental feature.)

To circumvent this, we call `notifyBoardUpdate()` after performing any action that mutates the board or its items. The `notifyBoardUpdate` function ultimately relies on a hook (`useBoardItems()`) that makes calls to the Miro SDK to get items at intervals of every 5 seconds.

**Note that once the item update event listener is no longer experimental, we should leverage that instead of polling Miro so often.**

## Inputs

To make the code more reusable, a single `InputElement` component exists that renders an input using **implicit labeling**.

### Color Map

Sometimes Miro allows users to choose any color they would like for a field. At other times, Miro limits the user to a specific range of colors. The color map component renders a select element that limits user selection to this specific range of colors.

### Color

In contrast to the color map component, there are other times when Miro allows the user to select any color they would like. However, the user is not required to pick a color, and, when no color is present, the color should be considered transparent.

### Parent

This is another select element that allows users to choose a different frame, where the value of the select input is the ID of the frame and its label is its name.

### Rich Text/Extended Rich Text

Some Miro fields offer input in rich text. These fields accept input in HTML, render it as rich text, and then return output in HTML again. Miro selectively offers list input, so the difference between extended and not extended is the ability to add semantic list items.

## User Feedback

We wrap network requests involving form data submission in try/catch blocks for error-handling and also to provide feedback with users. We typically call `handleError` in the catch block and `handleToast` when all calls have been successfully made.

### Error Handling
A `handleError` function accepts two arguments: a simple, developer-created error message to display to users and an error object (of `unknown` type) to display in the console.

### Success Handling
A `handleToast` function accepts a developer-created message as an argument to display to users. After 2 seconds, it closes the modal.

# Known Limitations

- We do not have the ability to natively set a title element for Miro modals. This creates an accessibility issue where screen readers cannot announce the title of a modal. An [existing issue](https://github.com/tiles-lab/accessible-whiteboarding/issues/8) notes additional behavioral problems. Currently, we attempt to remedy these issues by making the title a focusable element with the tab index property and immediately focusing on the title when the modal DOM loads. The [pull request that introduces this functionality](https://github.com/tiles-lab/accessible-whiteboarding/pull/13) provides additional context.

- When handling successes (i.e. on `handleToast`), there is a check to confirm that a modal is open before triggering the action to close the modal. However, this check does not confirm that the modal to close is the same modal that triggered the `handleToast()` call. Theoretically, a user could quickly close the modal with the successful action and open a new modal that would close automatically as a result of the previous modal's manual closure.

- As discussed in the board updates section, the application makes calls to Miro every five seconds to ensure that the panel does not have stale data.