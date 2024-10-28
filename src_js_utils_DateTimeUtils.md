
# DateTimeUtils.js Documentation

The `DateTimeUtils.js` file provides utility functions for handling dates and times, including formatting and calculations. It ensures consistent time operations across the application.

## Functions and Methods

### `formatDate`
Formats a JavaScript date object into a human-readable string.

- **Parameters**:
    - `date`: `Date` – The date to format.
- **Returns**: `string` – A formatted date string.

- **Example**:
    ```javascript
    const today = new Date();
    const formattedDate = DateTimeUtils.formatDate(today);
    console.log(formattedDate);  // Outputs: "October 28, 2024"
    ```

### `calculateDaysBetween`
Calculates the number of days between two dates.

- **Parameters**:
    - `startDate`: `Date` – The starting date.
    - `endDate`: `Date` – The ending date.
- **Returns**: `number` – Number of days between the dates.

- **Example**:
    ```javascript
    const daysBetween = DateTimeUtils.calculateDaysBetween(new Date('2024-10-01'), new Date('2024-10-28'));
    console.log(daysBetween);  // Outputs: 27
    ```

---
