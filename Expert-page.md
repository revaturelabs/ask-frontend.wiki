## Routes from App-Component

[app-navbar (navbar)](static/navbar): The navbar at the top of the page.

[router-outlet (Filtered Question List)](static/filtered-question-list): List of current questions within the database.

[app-footer (footer)](static/footer): The static footer of the site.

## Routes for navbar links

[All Questions](static/filtered-question-list): List of all the questions that are available within the system.

[Assigned Questions](static/expert-questions): List of all the questions assigned to the expert that is logged in.

[Settings](expert/settings): Configuration of all the skills the logged in expert has.

[Logout](static/navbar): Calls the navbar `onLogout()` function to log out the current user and redirects back to the login page.
