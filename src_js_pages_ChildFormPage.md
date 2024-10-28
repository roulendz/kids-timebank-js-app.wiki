
# ChildFormPage.js Documentation

The `ChildFormPage.js` file defines a page that displays the form for creating or editing a child's details. This page component includes a form for user input and handles form submission and data validation.

## Functions and Methods

### `ChildFormPage` (Constructor)
Initializes the ChildFormPage, setting up the form and any necessary data for pre-filled entries when editing.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    const childFormPage = new ChildFormPage();
    childFormPage.render();
    ```

### `render`
Renders the child form page, including the form layout and input fields for child details.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    childFormPage.render();
    ```

### `handleSubmit`
Handles form submission, including validation checks and the creation or updating of the child's data.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    childFormPage.handleSubmit = (event) => {
        event.preventDefault();
        console.log("Form submitted successfully");
    };
    ```

---
