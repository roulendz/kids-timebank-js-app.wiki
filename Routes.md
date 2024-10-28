# `src/js/utils/Constants.js` Documentation

This file defines core constants used across the application, including color themes, route paths, and local storage keys. Constants are organized into objects for clear accessibility and consistency. Below are details for each route path, including expected variables, and examples of how to use them in the application code.

---

## Color Constants

### `Constants.COLORS`

These constants define standard colors used in the application for background, accent elements, and wallet actions like deposits and usage.

- **Example**:
    ```javascript
    import { Constants } from './utils/Constants';

    const backgroundColor = Constants.COLORS.BACKGROUND;
    document.body.style.backgroundColor = backgroundColor;  // Applies background color to the body
    ```

- **Properties**:
    - `BACKGROUND`: `#ADD8E6` – Default background color.
    - `ACCENT`: `#E6E6FA` – Accent color for UI highlights.
    - `DEPOSIT`: `#98FF98` – Color for deposit actions.
    - `USE`: `#FFFACD` – Color for usage or expenditure actions.

---

## Route Path Constants

### `Constants.ROUTES`

The `ROUTES` object contains paths for different sections of the application, allowing for easy navigation reference in routing components. Each route corresponds to a unique page or functionality in the app. Below is an overview of each route and its intended purpose.

- **Example**:
    ```javascript
    import { Constants } from './utils/Constants';

    // Routing in application
    function navigateToChildrenPage() {
        window.location.href = Constants.ROUTES.CHILDREN;  // Navigates to the children list page
    }
    ```

### Available Routes and Descriptions

- **`INDEX`**: `/`
  - **Description**: Represents the homepage or landing page of the application.
  - **Usage**: Used as a fallback or main entry route when no specific path is defined.

- **`CHILDREN`**: `/children`
  - **Description**: Lists all children registered in the app. It serves as the primary view for managing child entities.
  - **Expected Variables**: None.

- **`CHILDREN_CREATE`**: `/children/create`
  - **Description**: Route for a page where new child profiles are created. Provides a form for inputting child details.
  - **Expected Variables**: None, but could use dynamic route variables or query parameters for prefilling data if needed.

- **`CHILDREN_EDIT`**: `/children/edit`
  - **Description**: Opens a page to edit an existing child's details. Typically accessed with a specific child's ID.
  - **Expected Variables**: 
      - **childID**: String or number, passed through query or URL parameter to identify which child's data to edit.

    - **Example Usage**:
        ```javascript
        function getEditChildRoute(childID) {
            return `${Constants.ROUTES.CHILDREN_EDIT}?id=${childID}`;  // Constructs edit route for a child
        }
        ```

- **`CHILDREN_WALLET`**: `/children/wallet`
  - **Description**: Displays the wallet information for a specific child, including available balance, transactions, and usage history.
  - **Expected Variables**: 
      - **childID**: Required to fetch and display the correct wallet data.

- **`DEPOSIT`**: `/deposit`
  - **Description**: Page for performing a deposit transaction into a child's wallet.
  - **Expected Variables**: None, but could use child-related variables if targeting a specific child directly.

- **`USE`**: `/use`
  - **Description**: Route for the page handling usage transactions, where users can record an expense or deduction from a child’s wallet.
  - **Expected Variables**: None, but child-related parameters may be integrated to target specific wallets.

---

## Local Storage Keys

### `Constants.LOCAL_STORAGE`

This object contains keys used for storing and retrieving application data in the browser’s local storage. Consistent key naming ensures data is accessed reliably across sessions.

- **Example**:
    ```javascript
    import { Constants } from './utils/Constants';

    // Storing user data in local storage
    localStorage.setItem(Constants.LOCAL_STORAGE.CHILDREN, JSON.stringify(childrenData));
    ```

- **Properties**:
    - `CHILDREN`: Key for storing children data.
    - `WALLETS`: Key for storing wallet-related data across sessions.

---

This structure standardizes data handling, promotes reusability, and simplifies route and color management within the application.
