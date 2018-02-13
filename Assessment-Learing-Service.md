* Actor K answered test/quiz/exam A, item 1.
answeredQuizQuestions(actor,objectID,reSuccess,reResponse,instructor,parentID);

* Actor K began to take test/quiz/exam A.
attemptedQuiz(actor,objectID,start,instructor);

* Actor K completed taking test/quiz/exam A.
completedQuiz(actor,objectID,totalItems,reDuration,end,min,raw,max,instructor);

* Actor K interacted with test/quiz/exam A, item 1, option B.
choseCorrectOption(actor,objectID,reResponse,parentID);

* Actor K read feedback/hint when answering test/quiz/exam A, item 1.
readQuizHints(actor,objectID,hint,reDuration,instructor,parentID);

## Functions
### answeredQuizQuestions()
* Description: Actor K answered test/quiz/exam A, item 1.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>actor</td>
<td>Agent Object</td>
<td>Person who answered the question</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>Hyperlink of the question</td>
</tr>
<tr>
<td>reSuccess</td>
<td>Boolean</td>
<td>Correct or not</td>
</tr>
<tr>
<td>reResponse</td>
<td>String</td>
<td>Content of answer</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Instructor</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>Parent activity hyperlink of this question</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/1";
var reSuccess = true;
var reResponse = "king";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");
var parentID = "http://visca.com/assessment/id/1";

visca.answeredQuizQuestions(actor,objectID,reSuccess,reResponse,instructor,parentID);
```

### attemptedQuiz()
* Description: Actor K began to take test/quiz/exam A.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>actor</td>
<td>Agent Object</td>
<td>Person who took the assessment</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>Hyperlink of the assessment</td>
</tr>
<tr>
<td>start</td>
<td>ISO 8601 String</td>
<td>Timestamp of taking the assessment (Start)</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Instructor</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@gmail.com");
var objectID = "http://visca.com/assessment/id/1";
var start = "2015-09-21T05:45:30Z";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");

visca.attemptedQuiz(actor,objectID,start,instructor);
```

### completedQuiz()
* Description: Actor K completed taking test/quiz/exam A.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>actor</td>
<td>Agent Object</td>
<td>Person who completed the assessment</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>Hyperlink of the assessment</td>
</tr>
<tr>
<td>totalItems</td>
<td>Integer</td>
<td>The amount of questions</td>
</tr>
<tr>
<td>reDuration</td>
<td>ISO 8601 String</td>
<td>Time spent on taking the assessment</td>
</tr>
<tr>
<td>end</td>
<td>ISO 8601 String</td>
<td>Timestamp of completing taking the assessment (the end)</td>
</tr>
<tr>
<td>min</td>
<td>Decimal number less than max</td>
<td>Minimum score</td>
</tr>
<tr>
<td>raw</td>
<td>Decimal number between min and max</td>
<td>Actor’s score</td>
</tr>
<tr>
<td>max</td>
<td>Decimal number greater than min</td>
<td>Maximum score</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>教師</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/assessment/id/1";
var totalItems = 10;
var reDuration = "PT1H";
var end = "2015-09-21T05:45:30Z";
var min = 20;
var raw = 90;
var max = 90;
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");

visca.completedQuiz(actor,objectID,totalItems,reDuration,end,min,raw,max,instructor);
```

### choseCorrectOption()
* Description: Actor K interacted with test/quiz/exam A, item 1, option B.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>actor</td>
<td>Agent Object</td>
<td>Person who interacted with the item</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>Hyperlink of the question</td>
</tr>
<tr>
<td>reResponse</td>
<td>String</td>
<td>Content of answer</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>Parent activity hyperlink of this question</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/2";
var reResponse = "king";
var parentID = "http://visca.com/assessment/id/1";

visca.choseCorrectOption(actor,objectID,reResponse,parentID);
```

### readQuizHints()
* Description: Actor K read feedback/hint when answering test/quiz/exam A, item 1.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>actor</td>
<td>Agent Object</td>
<td>Person who read the feedback</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>Hyperlink of the question</td>
</tr>
<tr>
<td>hint</td>
<td>String/Activity Object/URL</td>
<td>Hint or feedback revealed</td>
</tr>
<tr>
<td>reDuration</td>
<td>ISO 8601 String</td>
<td>Time spent</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Instructor</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>Parent activity hyperlink of this question</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/2";
var hint = "Your hint!";
var reDuration = "PT1M10S";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");
var parentID = "http://visca.com/assessment/id/1";

visca.readQuizHints(actor,objectID,hint,reDuration,instructor,parentID);
```