
# ChildForm.js Documentation

The `ChildForm.js` component provides a form to collect information about a "child" entity in the application. This form handles user input and validation, submitting the collected data when the user completes the form.

## Functions and Methods

### `ChildForm` (Constructor)
Initializes the form, setting up input fields and attaching submit events.

- **Parameters**:
    - `parentElement`: `HTMLElement` – The DOM element to which the form is appended.
- **Returns**: `void`

- **Example**:
    ```javascript
    const childForm = new ChildForm(document.getElementById('form-container'));
    childForm.render();
    ```

### `render`
Renders the form by creating input fields, labels, and a submit button. Appends the form to the specified `parentElement`.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    childForm.render();
    ```

### `handleSubmit`
Handles form submission, validating inputs and triggering the save function for the child entity.

- **Parameters**: None
- **Returns**: `void`

- **Example**:
    ```javascript
    childForm.handleSubmit = (event) => {
        event.preventDefault();
        console.log("Form submitted");
    };
    ```

---
