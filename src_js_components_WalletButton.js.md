
# WalletButton.js Documentation

The `WalletButton.js` component renders a button specifically designed for wallet actions. It can handle actions like viewing, creating, or modifying wallet information when clicked.

## Functions and Methods

### `WalletButton` (Constructor)
Creates a new WalletButton instance, initializing the button with event listeners.

- **Parameters**:
    - `parentElement`: `HTMLElement` – The DOM element to which the button is appended.
    - `label`: `string` – Text displayed on the button.
- **Returns**: `void`

- **Example**:
    ```javascript
    const walletButton = new WalletButton(document.getElementById('wallet-buttons'), 'Add Wallet');
    walletButton.render();
    ```

### `render`
Appends the button to the `parentElement` and sets its label.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    walletButton.render();
    ```

### `handleClick`
Defines the button click event, executing the assigned action when the button is clicked.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    walletButton.handleClick = () => {
        console.log("Wallet button clicked");
    };
    ```

---
