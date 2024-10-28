
# TodayWallet.js Documentation

The `TodayWallet.js` component represents a wallet focused on daily or current-day transactions. It provides methods to manage funds and track daily usage or deposits.

## Functions and Methods

### `TodayWallet` (Constructor)
Sets up a new daily wallet, initializing it with a balance and transaction tracking for today.

- **Parameters**:
    - `initialBalance`: `number` – Starting balance for the today wallet.
- **Returns**: `void`

- **Example**:
    ```javascript
    const todayWallet = new TodayWallet(500);  // Initialize with a balance of 500
    todayWallet.displayBalance();
    ```

### `deposit`
Adds funds to the daily wallet, updating the current day's balance.

- **Parameters**:
    - `amount`: `number` – The amount to add to the balance.
- **Returns**: `void`

- **Example**:
    ```javascript
    todayWallet.deposit(50);  // Adds 50 to today's balance
    ```

### `spend`
Reduces funds from the daily wallet balance for current-day expenditures.

- **Parameters**:
    - `amount`: `number` – The amount to deduct from the balance.
- **Returns**: `void`

- **Example**:
    ```javascript
    todayWallet.spend(30);  // Deducts 30 from today's balance
    ```

---
