
# ModalManager.js Documentation

The `ModalManager.js` file manages modal dialogs in the application. It includes functions for showing, hiding, and handling different types of modals. Modals are used for displaying forms, alerts, and information overlays.

## Functions and Methods

### `showModal`
Displays a specified modal by setting its visibility and loading any required data.

- **Parameters**:
    - `modalID`: `string` – The ID of the modal to display.
    - `data`: `object` – Optional data to pass to the modal, such as form data or text content.
- **Returns**: `void`

- **Example**:
    ```javascript
    ModalManager.showModal('addWalletModal', { walletType: 'Holiday' });
    ```

### `hideModal`
Hides the specified modal, removing it from view and resetting its contents.

- **Parameters**:
    - `modalID`: `string` – The ID of the modal to hide.
- **Returns**: `void`

- **Example**:
    ```javascript
    ModalManager.hideModal('addWalletModal');
    ```

### `initializeModals`
Prepares all modals on the page, attaching necessary event listeners for opening and closing actions.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    ModalManager.initializeModals();
    ```

---
