* [Instructor O assigned Actor K to watch Video V.](#assignV)

wasAssignedVideo(actor, objectID, duration, instructor, authority);

* [Actor K watched Video V.](#watchV)
watchedVideoClips(actor, objectID, duration, instructor, start, end);

* [Actor K skipped Video V.](#skipV)
skippedVideoClips(actor, objectID, duration, instructor, start, end);

* [Actor K took a note on timeline position T.](#noteV)

tookVideoNotes(actor, objectID, duration, instructor, reDuration, reResponse,time);

* [Actor K answered quiz item X embedded in Video V (position T).](#answerV)
answeredVideoQuestions(actor, objectID, interactionType, instructor, reDuration, reResponse, reSuccess, parentID, time);

* [Actor K read feedback/hint when answering quiz item X embedded in Video V (position T).](#readV)

readVideoHints(actor, objectID, interactionType, instructor, hint, parentID);

#### Supported versions: 1.x.x or later.

## Functions

<a name="assignV"></a>

### wasAssignedVideo()

* Description: Instructor O assigned Actor K to watch Video V.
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
<td>The person who was assigned to watch the video.</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>The link to the video.</td>
</tr>
<tr>
<td>duration</td>
<td>ISO 8601 String</td>
<td>The length of the video.</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Teacher</td>
</tr>
<tr>
<td>authority</td>
<td>Agent Object</td>
<td>Teacher</td>
</tr>
</table>

###### Example

```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var duration = "PT12M47S";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");
var authority = visca.setAuthorityByMbox("Teacher","teacher@visca.com");

visca.wasAssignedVideo(actor, objectID, duration, instructor, authority);
```

<a name="watchV"></a>

### watchedVideoClips()

* Description: Actor K watched Video V.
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
<td>The person who watched the video clips.</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>The link to the video.</td>
</tr>
<tr>
<td>duration</td>
<td>ISO 8601 String</td>
<td>The length of the video.</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Teacher</td>
</tr>
<tr>
<td>start</td>
<td>ISO 8601 String</td>
<td>The time that the actor start watching video.</td>
</tr>
<tr>
<td>end</td>
<td>ISO 8601 String</td>
<td>The time that the actor end watching video.</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var duration = "PT12M47S";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");
var start = "PT5S";
var end = "PT2M37S";

visca.watchedVideoClips(actor, objectID, duration, instructor, start, end);
```

<a name="skipV"></a>

### skippedVideoClips()

* Description: Actor K skipped Video V.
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
<td>The person who skipped the video clips.</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>The link to the video.</td>
</tr>
<tr>
<td>duration</td>
<td>ISO 8601 String</td>
<td>The length of the video</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Teacher</td>
</tr>
<tr>
<td>start</td>
<td>ISO 8601 String</td>
<td>The time that the actor start watching video.</td>
</tr>
<tr>
<td>end</td>
<td>ISO 8601 String</td>
<td>The time that the actor end watching video.</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var duration = "PT12M47S";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");
var start = "PT0S";
var end = "PT5S";

visca.skippedVideoClips(actor, objectID, duration, instructor, start, end);
```

<a name="noteV"></a>

### tookVideoNotes()

* Description: Actor K took a note on timeline position T.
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
<td>The people who took notes.</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>The link to the video.</td>
</tr>
<tr>
<td>duration</td>
<td>ISO 8601 String</td>
<td>The length of the video.</td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Teacher</td>
</tr>
<tr>
<td>reDuration</td>
<td>ISO 8601 String</td>
<td>The time that actor spend on taking notes.</td>
</tr>
<tr>
<td>reResponse</td>
<td>String</td>
<td>The content of notes.</td>
</tr>
<tr>
<td>time</td>
<td>ISO 8601 String</td>
<td>The time that actor took notes.</td>
</tr>
</table>

###### Example

```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var duration = "PT12M47S";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");
var reDuration = "PT30S";
var reResponse = "Education is important.";
var time = "PT2M20S";

visca.tookVideoNotes(actor, objectID, duration, instructor, reDuration, reResponse, time);
```

<a name="answerV"></a>

### answeredVideoQuesions()

* Description: Actor K answered quiz item X embedded in Video V (position T).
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
<td>The person who answered the question.</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>The link to the question.</td>
</tr>
<tr>
<td>interactionType</td>
<td>String</td>
<td>The type of the question. Refer to <a href="https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#interactionacts">Interaction Activities</a></td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Teacher</td>
</tr>
<tr>
<td>reDuration</td>
<td>ISO 8601 String</td>
<td>The amount of time actor spend answering a question.</td>
</tr>
<tr>
<td>reResponse</td>
<td>String</td>
<td>The content that actor answered.</td>
</tr>
<tr>
<td>reSuccess</td>
<td>Boolean</td>
<td>It's the correct answer or not.</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>The link to the video of parent activity.</td>
</tr>
<tr>
<td>time</td>
<td>ISO 8601 String</td>
<td>The time that the question appeared.</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/1";
var interactionType = "fill-in";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");var reDuration = "PT20S";
var reResponse = "2[,]6";
var reSuccess = false;
var parentID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var time = "PT1M";

visca.answeredVideoQuestions(actor, objectID, interactionType, instructor, reDuration, reResponse, reSuccess, parentID, time);
```

<a name="readV"></a>
### readVideoHints()

* Description: Actor K read feedback/hint when answering quiz item X embedded in Video V (position T).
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
<td>The person who read the supplemental information or hint of the question.</td>
</tr>
<tr>
<td>objectID</td>
<td>URL</td>
<td>The link to question.</td>
</tr>
<tr>
<td>interactionType</td>
<td>String</td>
<td>The type of the question. Refer to <a href="https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#interactionacts">Interaction Activities</a></td>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Teacher</td>
</tr>
<tr>
<td>hint</td>
<td>String/Activity Object/URL</td>
<td>Hint or feedback revealed.</td>
</tr>
<tr>
<td>parentID</td>
<td>URL</td>
<td>The link to the video of parent activity.</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","crystal@visca.com");
var objectID = "http://visca.com/question/id/2";
var interactionType = "choice";
var instructor = visca.setInstructorByMbox("Teacher","teacher@visca.com");
var hint = "Your hint!";
var parentID = "https://www.youtube.com/watch?v=sQcwRGTW5mw";

visca.readVideoHints(actor, objectID, interactionType, instructor, hint, parentID);
```