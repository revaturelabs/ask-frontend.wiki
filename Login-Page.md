We designed the login page to utilize an Authguard and an Authservice. The Authguard is in place to prevent users of our application from being able to access any of the pages besides the login page unless they have successfully logged in. The Authservice was used to both verify that the user's id was in the database and to retrieve their account object. We designed it to utilize a dropdown instead of a typical username & password combination because this is just a temporary login page and we just needed to view the full functionality of our application by having access to both the associate and expert sides. There are two unique users for each user type.

## HTML

## TS

### @Output()

### @Input()

### Variables

### Constructor

### Functions