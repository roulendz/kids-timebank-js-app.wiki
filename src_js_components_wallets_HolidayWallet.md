
# HolidayWallet.js Documentation

The `HolidayWallet.js` component manages a wallet dedicated to holiday-related activities. It tracks funds, expenses, and allows the user to add or use holiday-specific funds.

## Functions and Methods

### `HolidayWallet` (Constructor)
Sets up a new holiday wallet, initializing properties like balance and transaction history.

- **Parameters**:
    - `initialBalance`: `number` – Starting balance for the holiday wallet.
- **Returns**: `void`

- **Example**:
    ```javascript
    const holidayWallet = new HolidayWallet(1000);  // Initialize with a balance of 1000
    holidayWallet.displayBalance();
    ```

### `addFunds`
Adds funds to the holiday wallet, updating the balance.

- **Parameters**:
    - `amount`: `number` – The amount to add to the wallet balance.
- **Returns**: `void`

- **Example**:
    ```javascript
    holidayWallet.addFunds(200);  // Adds 200 to the wallet
    ```

### `useFunds`
Deducts funds from the wallet balance, typically for holiday expenses.

- **Parameters**:
    - `amount`: `number` – The amount to deduct from the wallet.
- **Returns**: `void`

- **Example**:
    ```javascript
    holidayWallet.useFunds(150);  // Deducts 150 from the wallet
    ```

---
