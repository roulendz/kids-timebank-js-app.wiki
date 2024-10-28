
# Constants.js Documentation

The `Constants.js` file defines essential constants used throughout the application, including color codes, route paths, and keys for local storage. These constants provide a standardized way to access shared values across various components.

## Constants

### `COLORS`
Defines color constants for the application’s UI.

- **Properties**:
    - `BACKGROUND`: `#ADD8E6` – Default background color.
    - `ACCENT`: `#E6E6FA` – Accent color.
    - `DEPOSIT`: `#98FF98` – Color for deposits.
    - `USE`: `#FFFACD` – Color for usage actions.

### `ROUTES`
Defines path constants for application navigation.

- **Properties**:
    - `INDEX`: `/` – Home page.
    - `CHILDREN`: `/children` – Child list page.
    - `CHILDREN_CREATE`: `/children/create` – New child form page.
    - `DEPOSIT`: `/deposit` – Deposit page.

- **Example**:
    ```javascript
    const childListPath = Constants.ROUTES.CHILDREN;
    ```

### `LOCAL_STORAGE`
Keys used for accessing local storage.

- **Properties**:
    - `CHILDREN`: Key for storing children data.
    - `WALLETS`: Key for storing wallet data.

---
