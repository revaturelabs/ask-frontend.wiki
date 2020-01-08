## HTML

Enter Response component is used for the expert to enter a response to a question that an Associate has posed.

`md-editor` is used to create the input capabilities for the response to be written.

## TS

### @Output()

`newResponse`: [Response](modules/response) event emitter<br/>
`updatedResponse`: [Response](modules/response) event emitter

### @Input()
`isEdit`: Boolean<br/>
`response`: [Response](modules/response) (manually set default variables)

### Variables
`private options`: new [Markdownoptions](modules/markdownoptions)<br/>
`public mode`: String 'editor'
`questionId`: nubmer;

### Constructor
`private responseService`: [ResponseService](services/services)<br/>
`questionService`: [QuestionService](services/services)<br/>
`authService`: [AuthService](services/auth)<br/>
`_snackBar`: [MatSnackBar](angular)<br/>
`router`: [Router](angular)

### ngOnInit()
`questionId`: [QuestionService]().getQuestionId()

### Functions

`addResponse(body)`: Saves the response that has been entered within the page using the [ResponseService]().saveResponse(). All notifications to the end user utilizes the [MatSnackBar](snackbar).

`updateResponse()`: Intended to update the response. _Currently unused functionality._