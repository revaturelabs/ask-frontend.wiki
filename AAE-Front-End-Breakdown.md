## Application Routes

**path**: ''<br/>
**component**: LoginPageComponent

**path**: 'ask'<br/>
**component**: AskQuestionComponent
  
**path**: 'view-question'<br/>
**component**: ViewQuestionComponent

**path**: 'settings'<br/>
**component**: SettingsComponent

**path**: 'questions'<br/>
**component**: FilteredQuestionListComponent

**path**: 'expert-questions'<br/>
**component**: ExpertQuestionsComponent

**path**: 'user-questions'<br/>
**component**: UserQuestionsComponent

# expert module: #
_(contains components used by experts)_
* **enter-response:** When viewing a single question, this appears at the bottom of the page if an expert is logged in 
* **self-tags:** settings panel for an expert to configure which tags apply to their profile (this feature is looking increasingly extraneous)
* **tag creation:** Allows you to create a tag
* **settings:** the settings page, only contains the self-tags component
# models:
* **Account.ts:** 
* **Question.ts:** 
* **Response.ts:** 
* **Tag.ts:** 
# services:
* **auth** (folder) 
     * **auth.guard.spec.ts:** 
     * **auth.guard.ts:** 
     * **auth.guard.spec.ts:** 
     * **auth.service.ts:** 
* **question.service.ts:** 
* **response.service.ts:** 
* **tags.service.ts:** 
# static module: #
_(contains components used by both experts and users)_
* **expert-questions:** a header followed by the _question-list_ component, shows the expert questions that are tagged to their skillset
* **filtered-question-list:** FILL THIS OUT
* **footer:** a normal footer
* **highlighted-response:** a special version of the response component that shows up on the page when the question asker has highlighted a response
* **login-page:** the page that you use to log in, the first page anyone sees
* **navbar:** the navbar
* **preview-question:** a preview for a question posting
* **question:** when a question is viewed, this component goes front and center, showing the question of interest
* **question-filter:** when viewing a questions-list, this component shows up above the list to enable filtering by tags
* **question-list:** a list of preview-question components, showing a variety of questions (see the second to last component)
* **response:** a single response to a question
* **user-questions:** a header followed by the _question-list_ component, shows the user the questions that they submitted
* **view-question:** shows a single question and all of the responses to it
# users module: #
_(contains components used by users)_
* **ask question:** a form for submitting a question (to Ask an Expert)
# assets:
* **logo.png:** the logo on the login page
# environments
# material-import:
* **material-import.module.ts:** ALL Angular Material imports go in this file