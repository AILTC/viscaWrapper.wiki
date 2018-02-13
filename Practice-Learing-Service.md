* Actor K answered question item X embedded in Video V (position T).
answeredVideoPracticeQuestions(actor,objectID,interactionType,reDuration,reResponse,reSuccess,parentID,time);

* Actor K answered question item Y embedded in eBook B (page P).
answeredEBookPracticeQuestions(actor,objectID,interactionType,reDuration,reResponse,reSuccess,parentID,page);

* Actor K read feedback/hint when answering quiz item X embedded in Video V.
readVideoHints(actor,objectID,interactionType,hint,parentID);

* Actor K read feedback/hint when answering quiz item X embedded in Book B.
readEBookHints(actor,objectID,interactionType,hint,parentID);

## Functions
### answeredVideoPracticeQuestions()
* Description: Actor K answered question item X embedded in Video V (position T).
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
<td>interactionType</td>
<td>String</td>
<td>question type:see [interactions](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#interactionacts)</td>
</tr>
<tr>
<td>reDuration</td>
<td>ISO 8601 String</td>
<td>time spent on answering the question</td>
</tr>
<tr>
<td>reResponse</td>
<td>String</td>
<td>user's answer</td>
</tr>
<tr>
<td>reSuccess</td>
<td>Boolean</td>
<td>Correct or not</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>Parent activity hyperlink of this question</td>
</tr>
<tr>
<td>time</td>
<td>ISO 8601 String</td>
<td>the video time point the question prompts</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/1";
var interactionType = "fill-in";
var reDuration = "PT20S";
var reResponse = "2[,]4";
var reSuccess = true;
var parentID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var time = "PT1M";

visca.answeredVideoPracticeQuestions(actor,objectID,interactionType,reDuration,reResponse,reSuccess,parentID,time);
```

### answeredEBookPracticeQuestions()
* Description: Actor K answered question item Y embedded in eBook B (page P).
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
<td>the unique identifier for the question</td>
</tr>
<tr>
<td>interactionType</td>
<td>String</td>
<td>question type:see interactions</td>
</tr>
<tr>
<td>reDuration</td>
<td>ISO 8601 String</td>
<td>time spent on answering the question</td>
</tr>
<tr>
<td>reResponse</td>
<td>String</td>
<td>user's answer</td>
</tr>
<tr>
<td>reSuccess</td>
<td>Boolean</td>
<td>Correct or not</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>ebook id(URL)</td>
</tr>
<tr>
<td>page</td>
<td>Integer</td>
<td>the page number that the question is located</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/3";
var interactionType = "true-false";
var reDuration = "PT20S";
var reResponse = "false";
var reSuccess = false;
var parentID = "http://visca.com/book/id/1";
var page = 8;

visca.answeredEBookPracticeQuestions(actor,objectID,interactionType,reDuration,reResponse,reSuccess,parentID,page);
```

### readVideoHints()
* Description: Actor K read feedback/hint when answering quiz item X embedded in Video V.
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
<td>Hyperlink of the quiz</td>
</tr>
<tr>
<td>interactionType</td>
<td>String</td>
<td>Single choice quiz,for different quiz type, refer to [Interaction Activities](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#interactionacts)</td>
</tr>
<tr>
<td>hint</td>
<td>String/Activity Object/URL</td>
<td>Hint or feedback revealed</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>Video parent ID</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/2";
var interactionType = "choice";
var hint = "Your hint!";
var parentID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";

visca.readVideoHints(actor,objectID,interactionType,hint,parentID);
```

### readEBookHints()
* Description: Actor K read feedback/hint when answering quiz item X embedded in Book B.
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
<td>Hyperlink of the quiz</td>
</tr>
<tr>
<td>interactionType</td>
<td>String</td>
<td>Single choice quiz,for different quiz type, refer to [Interaction Activities](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#interactionacts)</td>
</tr>
<tr>
<td>hint</td>
<td>String/Activity Object/URL</td>
<td>Hint or feedback revealed</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>Parent EBook Activity</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/1";
var interactionType = "choice";
var hint = "Your hint!";
var parentID = "http://visca.com/book/id/1";

visca.readEBookHints(actor,objectID,interactionType,hint,parentID);
```