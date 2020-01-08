This component allows experts to choose their tags on the settings page.

## HTML

Display all skills with checkmarks so to allow the Expert to choose which skill sets will appear for answering.

Save button calls `onSubmit()` function.

## TS

### Variables
`tags`: [Tag](models/tag) array<br/>
`isChecked`: boolean<br/>
`expertId`: [AuthService](services/auth).account.id<br/>
`expertSkills`: string array<br/>
`currentExpert`: any

### Constructor
`tagService`: [TagService](services/services)<br/>
`authService`: [AuthService](services/auth)<br/>
`snackBar`: [MatSnackBar](angular)

### Functions
`toggle(event, id)`: Check and uncheck tags use toggle to add and remove tags from list of expert associated tags to be updated


