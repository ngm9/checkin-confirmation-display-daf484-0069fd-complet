# Patient Check-In Confirmation

## Task Overview

You are working on the front-desk check-in page for a small clinic. When a receptionist types a patient's name and clicks the **Check In** button, a confirmation message should appear below the form to acknowledge that the patient has been successfully checked in. Currently, the button click does nothing visible — the form reads the input correctly, but no confirmation is ever shown to the receptionist. Your job is to make the confirmation message appear with appropriate styling so the front desk can confidently confirm each check-in without the page reloading.

## Objectives

- Clicking **Check In** displays a confirmation message inside the message area below the form.
- The confirmation message correctly includes the patient's name as entered.
- The message area is visually styled to indicate a successful check-in (green background, white text).
- The page does not reload when the button is clicked.

## Helpful Tips

- Consider how JavaScript can update the content of an existing HTML element without refreshing the page.
- Think about how CSS classes already defined in `styles.css` can be applied to an element from JavaScript at the right moment.
- Review how a function receives and uses a value passed to it as an argument.
- Explore browser developer tools (F12) to inspect the `#msg` element and observe its state before and after interaction.

## How to Verify

- Open `index.html` in a browser, type a patient name (e.g., `Mia`), and click **Check In**.
- A styled confirmation box should appear below the form displaying `Patient Mia checked in`.
- The message area should have a green background with white text.
- The page must not reload — the message appears dynamically.
- Try a different name to confirm the message updates correctly with the new name.