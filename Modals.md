# Background

While the application itself opens in a [panel](https://developers.miro.com/docs/app-panels-and-modals#panel), actions you can take within the application typically open in a [modal](https://developers.miro.com/docs/app-panels-and-modals#modal).

Modals exist inside of their own iframe and render with their own instance of React.

# Functionality

## Add

## Connect

## Delete

## Edit

## User Feedback

### Error Handling
A `handleError` function accepts two arguments: a simple, developer-created error message to display to users and an error object (of `unknown` type) to display in the console.

### Success Handling
A `handleToast` function accepts a developer-created message as an argument to display to users. After 2 seconds, it closes the modal.

# Known Limitations

- We do not have the ability to natively set a title element for Miro modals. This creates an accessibility issue where screen readers cannot announce the title of a modal. An [existing issue](https://github.com/tiles-lab/accessible-whiteboarding/issues/8) notes additional behavioral problems. Currently, we attempt to remedy these issues by making the title a focusable element with the tab index property and immediately focusing on the title when the modal DOM loads. The [pull request that introduces this functionality](https://github.com/tiles-lab/accessible-whiteboarding/pull/13) provides additional context.

- When handling successes (i.e. on `handleToast`), there is a check to confirm that a modal is open before triggering the action to close the modal. However, this check does not confirm that the modal to close is the same modal that triggered the `handleToast()` call. Theoretically, a user could quickly close the modal with the successful action and open a new modal that would close automatically as a result of the previous modal's manual closure.