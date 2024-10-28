
# Types.js Documentation

The `Types.js` file defines custom types for structured data within the application. These types assist with consistency in data handling and validation.

## Types

### `Child`
Represents a child entity with standard properties.

- **Properties**:
    - `id`: `string` – Unique identifier for the child.
    - `name`: `string` – Name of the child.
    - `age`: `number` – Age of the child.

- **Example**:
    ```javascript
    const exampleChild = { id: 'c1', name: 'Alice', age: 7 };
    ```

### `Wallet`
Represents a wallet entity with balance and transaction history.

- **Properties**:
    - `id`: `string` – Unique identifier for the wallet.
    - `balance`: `number` – Current balance of the wallet.
    - `transactions`: `array` – List of transactions.

- **Example**:
    ```javascript
    const exampleWallet = { id: 'w1', balance: 1000, transactions: [] };
    ```

---
