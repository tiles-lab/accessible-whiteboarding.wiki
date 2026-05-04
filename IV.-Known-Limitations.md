# Miro Web SDK

- Although the API allows users to retrieve the name of the current board, the web SDK does not currently permit this.

- The web SDK provides an [experimental method for updating a board](https://developers.miro.com/docs/websdk-reference-ui#experimentalitemsupdate-event) when any item on the board has changed. However, this method limits the definition of an item update to a change in an items dimensions or placement.

# Modals

- We do not have the ability to natively set a title element for Miro modals. This creates an accessibility issue where screen readers cannot announce the title of a modal. An [existing issue](https://github.com/tiles-lab/accessible-whiteboarding/issues/8) notes additional behavioral problems. Currently, we attempt to remedy these issues by making the title a focusable element with the tab index property and immediately focusing on the title when the modal DOM loads. The [pull request that introduces this functionality](https://github.com/tiles-lab/accessible-whiteboarding/pull/13) provides additional context.

- When handling successes (i.e. on `handleToast`), there is a check to confirm that a modal is open before triggering the action to close the modal. However, this check does not confirm that the modal to close is the same modal that triggered the `handleToast()` call. Theoretically, a user could quickly close the modal with the successful action and open a new modal that would close automatically as a result of the previous modal's manual closure.

## Connect Modal

To avoid reading through long text/sticky notes, this approach truncates them after the first 15 characters. There is currently no way to view the full content of the item.

# useBoardItems Hook / Fetching Board Items

The application makes calls to Miro every five seconds to ensure that board item data used in the panel does not become stale. When the [event listener](https://developers.miro.com/docs/websdk-reference-ui#on) for item updates becomes stable and expands to include all data-type updates, this function should be updated to leverage that instead of manually requesting new data from Miro.