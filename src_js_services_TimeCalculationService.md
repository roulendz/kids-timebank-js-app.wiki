
# TimeCalculationService.js Documentation

The `TimeCalculationService.js` file provides methods for handling time-related calculations, such as date arithmetic and formatting. It assists with tasks requiring manipulation of time data within the application.

## Functions and Methods

### `calculateElapsedTime`
Calculates the elapsed time between a start and end date.

- **Parameters**:
    - `startDate`: `Date` – The starting date.
    - `endDate`: `Date` – The ending date.
- **Returns**: `number` – The elapsed time in milliseconds.

- **Example**:
    ```javascript
    const elapsedTime = TimeCalculationService.calculateElapsedTime(new Date('2023-10-01'), new Date());
    console.log(`Elapsed Time: ${elapsedTime} ms`);
    ```

### `formatTime`
Formats a given time in milliseconds to a human-readable string (e.g., "2 hours, 15 minutes").

- **Parameters**:
    - `timeInMs`: `number` – The time duration in milliseconds.
- **Returns**: `string` – A formatted string representing the time duration.

- **Example**:
    ```javascript
    const formattedTime = TimeCalculationService.formatTime(7200000);  // Output: "2 hours, 0 minutes"
    console.log(formattedTime);
    ```

---
