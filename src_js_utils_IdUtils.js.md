
# IdUtils.js Documentation

The `IdUtils.js` file provides utility functions for generating and validating unique identifiers. These functions are essential for creating unique IDs for application entities like children and wallets.

## Functions and Methods

### `generateUniqueId`
Generates a unique identifier, typically used for new entries.

- **Parameters**: None
- **Returns**: `string` – A newly generated unique ID.

- **Example**:
    ```javascript
    const newId = IdUtils.generateUniqueId();
    console.log(newId);  // Outputs: "id_123456789"
    ```

### `validateId`
Validates a given ID against a specific format or length.

- **Parameters**:
    - `id`: `string` – The ID to validate.
- **Returns**: `boolean` – `true` if the ID is valid, otherwise `false`.

- **Example**:
    ```javascript
    const isValid = IdUtils.validateId('id_123456789');
    console.log(isValid);  // Outputs: true
    ```

---
