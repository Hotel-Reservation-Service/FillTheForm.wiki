##Idea

As a Developer or QA Team member:
- I want to use keyboard less.
- I want to be more efficient and concentrate on the task at hand.
- I don't want to remember different test accounts (usernames, passwords, streets, telephone numbers etc.).

The goal is to avoid repeatable tasks but still be flexible enough to provide custom input when needed.

##Solution requirements

1. Fill out every EditText with appropriate data using long press or focus change actions.
2. Enable user to switch test data context easily. Avoid having to perform codebase changes to do this.
3. Be able to easily share test information in the team.

## FillTheForm

is an Android app that that helps you to develop and test your apps faster.

1. It uses Accessibility Service to detect EditText elements + long press or focus change actions.
2. FillTheForm [Dialog](https://github.com/Hotel-Reservation-Service/FillTheForm/wiki/Dialog) enables user to switch test data context easily. Without having to redeploy the app.
3. FillTheForm [Configuration File](https://github.com/Hotel-Reservation-Service/FillTheForm/wiki/Configuration-File) enables flexible test data setup using [Random Constants](https://github.com/Hotel-Reservation-Service/FillTheForm/wiki/Random-Constants) and easy sharing between team members.