# expert module:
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
* **auth** 
     * **auth.guard.ts:** 
* **question.service.ts:** 
* **response.service.ts:** 
* **tags.service.ts:** 
# static module:
* **footer:** a normal footer
* **login-page:** the page that you use to log in, the first page anyone sees
* **navbar:** a navbar
* **preview-question:** a preview for a question posting
* **question:** when a question is viewed, this component goes front and center, showing the question of interest
* **question-filter:** when viewing a questions-list, this component shows up above the list to enable filtering by tags
* **question-list:** a list of preview-question components, showing a variety of questions (see the second to last component)
* **response:** a single response to a question
* **view-question:** shows a single question and all of the responses to it
# users module:
* **ask question:** a form for submitting a question (to Ask an Expert)