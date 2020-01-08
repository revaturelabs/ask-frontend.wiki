### QuestionService
**Fields**
- `questionId`
**Methods**
- `constructor`
- - dependency injection (parameter): `private http: HttpClient`
- `getQuestions`
- - no parameters
- - return: `Observable<Question[]>`
- - GET request
- `setQuestionId`
- - parameter: `questionId`
- `getQuestionId`
- - no parameters
- `getQuestionById`
- - parameter: `questionId`
- - return: `Observable<Question>`
- - GET request
- `getQuestionImages`
- - parameter: `questionId`
- - return: `Observable<Image[]>`
- `saveQuestion`
- - parameter: `question`
- - return: `Observable<Question>`
- - POST request
- `updateQuestion`
- - parameter: `question`
- - return: `Observable<Question>`
- - PUT request
- `highlightResponse`
- - parameter: `question`
- - return: `Observable<Question>`
- - PATCH request
- `removePost(question): Observable<Question>`
- - parameter: `question`
- - return: `Observable<Question>`
- - DELETE request

### ResponseService
**Fields**

**Methods**
- `constructor`
- - dependency injection (parameter): `private http: HttpClient`
- `getResponses

### TagsService

### AuthService

