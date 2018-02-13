* setActorByMbox(name,mbox);
* setActorByMboxSha1sum(name,mbox_sha1sum);
* setActorByOpenid(name,openid);
* setActorByAccount(name,homePage,accountName);
* setVerb(id,display);
* setDisplay(language1,value1,...,languageN,valueN);
* setObject(id,definition);
* setDefinition(name,description,type,extensions,interactionType,correctResponsesPattern,choices);
* setName(language1,value1,...,languageN,valueN);
* setDescription(language1,value1,...,languageN,valueN);
* setExtensions(extension1,...,extensionN);
* setCorrectResponsesPattern(pattern1,...,patternN);
* setChoices(id1,description1,...,idN,descriptionN);
* setResult(duration,extensions,response,score,success);
* setScore(min,raw,max);
* setContext(instructor,language,contextActivities,platform,extensions);
* setInstructorByMbox(name,mbox);
* setInstructorByMboxSha1sum(name,mbox_sha1sum);
* setInstructorByOpenid(name,openid);
* setInstructorByAccount(name,homePage,accountName);
* setContextActivities(parent,group,category);
* setParent(id1,definition1,...,idN,definitionN);
* setCategory(id1,...,idN);
* setAuthorityByMbox(name,mbox);
* setAuthorityByMboxSha1sum(name,mbox_sha1sum);
* setAuthorityByOpenid(name,openid);
* setAuthorityByAccount(name,homePage,accountName);
* setTimestamp();

## Functions

### setActorByMbox()

* Description: Actor set by the mbox.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>mbox</td>
<td>mailto IRI</td>
<td>The required format is "mailto:email address". Only email addresses that have only ever been and will ever be assigned to this Agent, but no others, should be used for this property and mbox_sha1sum.</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByMbox("Crystal","mailto:crystal@visca.com");
```

### setActorByMboxSha1sum()

* Description: Actor set by the mbox_sha1sum.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>mbox_sha1sum</td>
<td>mailto IRI</td>
<td>The SHA1 hash of a mailto IRI (i.e. the value of an mbox property). An LRS MAY include Agents with a matching hash when a request is based on an mbox.</td>
</tr>
</table>

###### Example

```javascript
var actor = visca.setActorByMboxSha1sum("Crystal","mailto:crystal@visca.com");
```
```json
{
"objectType": "Agent",
"name": "Crystal",
"mbox_sha1sum": "0e2b882ae30d010c80e93d2cbd134076d8e1fad3"
}
```

### setActorByOpenid()

* Description: Actor set by the openid.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>openid</td>
<td>URI</td>
<td>An openID that uniquely identifies the Agent.</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByOpenid("Crystal","http://crystal.openid.example.org/");
```

### setActorByAccount()

* Description: Actor set by the account.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>homePage</td>
<td>IRL</td>
<td>The canonical home page for the system the account is on. This is based on FOAF's accountServiceHomePage.</td>
</tr>
<tr>
<td>accountName</td>
<td>String</td>
<td>The unique id or name used to log in to this account. This is based on FOAF's accountName.</td>
</tr>
</table>

###### Example
```javascript
var actor = visca.setActorByAccount("Crystal","https://auth.ischool.com.tw/","f9e2t55c-7451-4d0b-ac3r-7201q1a6dfgf");
```

### setVerb()

* Description: Set up verb.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>id</td>
<td>URL</td>
<td>Corresponds to a Verb definition. Each Verb definition corresponds to the meaning of a Verb, not the word. The IRI should be human-readable and contain the Verb meaning.</td>
</tr>
<tr>
<td>display</td>
<td>Object</td>
<td>The human readable representation of the Verb in one or more languages. This does not have any impact on the meaning of the Statement, but serves to give a human-readable display of the meaning already determined by the chosen Verb.</td>
</tr>
</table>

###### Example

```javascript
var id = "https://w3id.org/xapi/acrossx/verbs/watched";
var display = visca.setDisplay("zh-TW","觀看");
var verb = visca.setVerb(id,display);
```

### setDisplay()

* Description: Set up a multi-language display.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>language</td>
<td>String</td>
<td>Language code</td>
</tr>
<tr>
<td>value</td>
<td>String</td>
<td>Display content</td>
</tr>
</table>

###### Example
```javascript
var display = visca.setDisplay("zh-TW","跳過");
```
```javascript
var display = visca.setDisplay("zh-TW","跳過","en-US","skipped");
```


### setObject()

* Description: Set up object.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>id</td>
<td>IRI</td>
<td>An identifier for a single unique Activity.</td>
</tr>
<tr>
<td>definition</td>
<td>Object</td>
<td>Metadata.</td>
</tr>
</table>

###### Example

```javascript
var id = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var name = visca.setName("zh-TW","Future Learning");
var description = visca.setDescription("zh-TW","【親子天下】《翻轉教育：未來教育 Future Learning》");
var type = "https://w3id.org/xapi/acrossx/activities/video";
var extensions = visca.setExtension("duration","PT12M47S");
var definition = visca.setDefinition(name,description,type,extensions,null,null,null);
var object = visca.setObject(id,definition);
```

### setDefinition()

* Description: Set up metadata.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>Object</td>
<td>The human readable/visual name of the Activity.</td>
</tr>
<tr>
<td>description</td>
<td>Object</td>
<td>A description of the Activity.</td>
</tr>
<tr>
<td>type</td>
<td>URL</td>
<td>The type of Activity.</td>
</tr>
<tr>
<td>extensions</td>
<td>Object</td>
<td>A map of other properties as needed.</td>
</tr>
<tr>
<td>interactionType</td>
<td>String</td>
<td>As in "cmi.interactions.n.type" as defined in the SCORM 2004 4th Edition Run-Time Environment.</td>
</tr>
<tr>
<td>correctResponsesPattern</td>
<td>Array of Strings</td>
<td>Corresponds to "cmi.interactions.n.correct_responses.n.pattern" as defined in the SCORM 2004 4th Edition Run-Time Environment, where the final n is the index of the array.</td>
</tr>
<tr>
<td>choices</td>
<td>Array of Objects</td>
<td>Specific to the given interactionType.</td>
</tr>
</table>

###### Example
```javascript
var name = visca.setName("zh-TW","1");
var description = visca.setDescription("zh-TW","哪一個人最帥?");
var type = "http://adlnet.gov/expapi/activities/cmi.interaction";
var interactionType = "choice";
var correctResponsesPattern = visca.setCorrectResponsesPattern("king");
var id1 = "king";
var king = visca.setDescription("zh-TW","金城武");
var id2 = "ming";
var ming = visca.setDescription("zh-TW","明金城");
var choices = visca.setChoices(id1,king,id2,ming);
var definition = visca.setDefinition(name,description,type,extensions,interactionType,correctResponsesPattern,choices);
```

### setName()
* Description:Set up name.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>language</td>
<td>String</td>
<td>Language code</td>
</tr>
<tr>
<td>value</td>
<td>String</td>
<td>Display content</td>
</tr>
</table>

###### Example
```javascript
var name = visca.setName("zh-TW","《老人與海》");
```

### setDescription()
* Description: Set up description.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>language</td>
<td>String</td>
<td>Language code</td>
</tr>
<tr>
<td>value</td>
<td>String</td>
<td>Display content</td>
</tr>
</table>

###### Example

```javascript
var description = visca.setDescription("zh-TW","作者是海明威");
```

### setExtension()

* Description: Set up the extension.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>key</td>
<td>String</td>
<td>Additional category name</td>
</tr>
<tr>
<td>value</td>
<td>String/Activity Object/URL/Integer/ISO 8601 String/Array of String</td>
<td>Additional content</td>
</tr>
</table>

###### Example
```javascript
var bloomsLevel = visca.setExtension("blooms-level","Applying");
```

```javascript
var page = visca.setExtension("page",8);
```

```javascript
var browserInfo = visca.setExtension("browser-info");
```

### setExtensions()

* Description: Set up extensions.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>extension</td>
<td>Object</td>
<td>Set up additional JSON object</td>
</tr>
</table>

###### Example
```javascript
var alignment = visca.setExtension("alignment",["社4-4-2-4","語1-1-2-2"]);
var duration = visca.setExtension("duration","PT12M47S");
var extensions = visca.setExtensions(alignment,duration);
```

### setCorrectResponsesPattern()

* Description: Set up the correct responses pattern.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>pattern</td>
<td>String</td>
<td>Correct answer</td>
</tr>
</table>

###### Example
```javascript
var correctResponsesPattern = visca.setCorrectResponsesPattern("king");
```

### setChoices()

* Description: Set up choices.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>id</td>
<td>String</td>
<td>Option ID</td>
</tr>
<tr>
<td>description</td>
<td>Object</td>
<td>Description of content option.</td>
</tr>
</table>

###### Example

```javascript
var id1 = "king";
var king = visca.setDescription("zh-TW","金城武");
var id2 = "ming";
var ming = visca.setDescription("zh-TW","明金城");
var choices = visca.setChoices(id1,king,id2,ming);
```

### setResult()

* Description: Set up result.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>duration</td>
<td>ISO 8601 String</td>
<td>Period of time over which the Statement occurred.</td>
</tr>
<tr>
<td>extensions</td>
<td>Object</td>
<td>A map of other properties as needed.</td>
</tr>
<tr>
<td>response</td>
<td>String</td>
<td>A response appropriately formatted for the given Activity.</td>
</tr>
<tr>
<td>score</td>
<td>Object</td>
<td>The score of the Agent in relation to the success or quality of the experience.</td>
</tr>
<tr>
<td>success</td>
<td>Boolean</td>
<td>Indicates whether or not the attempt on the Activity was successful.</td>
</tr>
</table>

###### Example

```javascript
var duration = "PT20S";
var extensions = null;
var response = "king";
var score = visca.setScore(0,10,10);
var success = true;
var result = visca.setResult(duration,extensions,response,score,success);
```

### setScore()

* Description: Set up score.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>min</td>
<td>Decimal number less than max</td>
<td>Cf. 'cmi.score.min'</td>
</tr>
<tr>
<td>raw</td>
<td>Decimal number between min and max</td>
<td>Cf. 'cmi.score.raw'</td>
</tr>
<tr>
<td>max</td>
<td>Decimal number greater than min</td>
<td>Cf. 'cmi.score.max'</td>
</tr>
</table>

###### Example
```javascript
var score = visca.setScore(0,10,10);
```

### setContext()

* Description: Set up context.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>instructor</td>
<td>Agent Object</td>
<td>Instructor that the Statement relates to, if not included as the Actor of the Statement.</td>
</tr>
<tr>
<td>language</td>
<td>String</td>
<td>Code representing the language in which the experience being recorded in this Statement (mainly) occurred in, if applicable and known.</td>
</tr>
<tr>
<td>contextActivities</td>
<td>Object</td>
<td>Context type of information</td>
</tr>
<tr>
<td>platform</td>
<td>String</td>
<td>Platform used in the experience of this learning activity.</td>
</tr>
<tr>
<td>extensions</td>
<td>Object</td>
<td>A map of any other domain-specific context relevant to this Statement. For example, in a flight simulator altitude, airspeed, wind, attitude, GPS coordinates might all be relevant.</td>
</tr>
</table>

###### Example

```javascript
var instructor = visca.setInstructorByMbox("Crystal","mailto:crystal@visca.com");
var language = "zh-TW";
var contextActivities = visca.setContextActivities();
var context = visca.setContext(instructor);
```

### setInstructorByMbox()

* Description: Instructor set by the mbox.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>mbox</td>
<td>mailto IRI</td>
<td>The required format is "mailto:email address". Only email addresses that have only ever been and will ever be assigned to this Agent, but no others, should be used for this property and mbox_sha1sum.</td>
</tr>
</table>

###### Example
```javascript
var instructor = visca.setInstructorByMbox("Crystal","mailto:crystal@visca.com");
```

### setInstructorByMboxSha1sum()

* Description: Instructor set by the mbox_sha1sum.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>mbox_sha1sum</td>
<td>mailto IRI</td>
<td>The SHA1 hash of a mailto IRI (i.e. the value of an mbox property). An LRS MAY include Agents with a matching hash when a request is based on an mbox.</td>
</tr>
</table>

###### Example
```javascript
var instructor = visca.setInstructorByMboxSha1sum("Crystal","mailto:crystal@visca.com");
```
```json
{
"objectType": "Agent",
"name": "Crystal",
"mbox_sha1sum": "0e2b882ae30d010c80e93d2cbd134076d8e1fad3"
}
```

### setInstructorByOpenid()

* Description: Instructor set by the openid.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>openid</td>
<td>URI</td>
<td>An openID that uniquely identifies the Agent.</td>
</tr>
</table>

###### Example
```javascript
var instructor = visca.setInstructorByOpenid("Crystal","http://crystal.openid.example.org/");
```

### setInstructorByAccount()

* Description: Instructor set by the account.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>homePage</td>
<td>IRI</td>
<td>The canonical home page for the system the account is on. This is based on FOAF's accountServiceHomePage.</td>
</tr>
<tr>
<td>accountName</td>
<td>String</td>
<td>The unique id or name used to log in to this account. This is based on FOAF's accountName.</td>
</tr>
</table>

###### Example
```javascript
var instructor = visca.setInstructorByAccount("Crystal","https://auth.ischool.com.tw/","f9e2t55c-7451-4d0b-ac3r-7201q1a6dfgf");
```

### setContextActivities()

* Description: Setting the type of activity context information.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>parent</td>
<td>Object</td>
<td>Parent activity</td>
</tr>
<tr>
<td>group</td>
<td></td>
<td></td>
</tr>
<tr>
<td>category</td>
<td>Object</td>
<td>Profile ID Activity</td>
</tr>
</table>

###### Example

```javascript
var id = "http://www.visca.com/plan/id/1";
var name = visca.setName("zh-TW","我的學習計畫");
var type = "https://w3id.org/xapi/acrossx/activities/learning-plan";
var definition = visca.setDefinition(name,null,type,null,null,null,null);
var parent = visca.setParent(id,definition);
var category = visca.setCategory("https://w3id.org/xapi/acrossx/profile/video");
var contextActivities = visca.setContextActivities(parent,null,category);
```

### setParent()

* Description:Set up a parent activity.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>id</td>
<td>IRI</td>
<td>An identifier for a single unique Activity</td>
</tr>
<tr>
<td>definition</td>
<td>Object</td>
<td>Metadata</td>
</tr>
</table>

###### Example

```javascript
var id = "https://www.youtube.com/watch?v=sQcwRGTW5mw";
var name = visca.setName("zh-TW","Future Learning");
var type = "https://w3id.org/xapi/acrossx/activities/video";
var extensions = visca.setExtension("duration","PT12M47S");
var definition = visca.setDefinition(name,null,type,extensions,null,null,null);
var parent = visca.setParent(id,definition);
```

### setCategory()

* Description: Set up profile ID activity.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>id</td>
<td>URL</td>
<td>Profile ID Activity</td>
</tr>
</table>

###### Example
```javascript
var category = visca.setCategory("https://w3id.org/xapi/acrossx/profile/video");
```

```javascript
var category = visca.setCategory("https://w3id.org/xapi/acrossx/profile/practice","https://w3id.org/xapi/acrossx/profile/ebook");
```

### setAuthorityByMbox()

* Description: Use mbox to set owner.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name</td>
</tr>
<tr>
<td>mbox</td>
<td>mailto IRI</td>
<td>The required format is "mailto:email address". Only email addresses that have only ever been and will ever be assigned to this Agent, but no others, should be used for this property and mbox_sha1sum.</td>
</tr>
</table>

###### Example
```javascript
var authority = visca.setAuthorityByMbox("Teacher","mailto:teacher@visca.com");
```

### setAuthorityByMboxSha1sum()

* Description: Use mbox_sha1sum to set owner.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name</td>
</tr>
<tr>
<td>mbox_sha1sum</td>
<td>mailto IRI</td>
<td>The SHA1 hash of a mailto IRI (i.e. the value of an mbox property). An LRS MAY include Agents with a matching hash when a request is based on an mbox.</td>
</tr>
</table>

###### Example

```javascript
var authority = visca.setAuthorityByMboxSha1sum("Teacher","mailto:teacher@visca.com");
```
```json
{
"objectType": "Agent",
"name": "Teacher",
"mbox_sha1sum": "e81c473d8eb3d276bd7d696adfe9c8275b3969ae"
}
```

### setAuthorityByOpenid()

* Description: Use openid to set owner.
* Parameters:

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the authority.</td>
</tr>
<tr>
<td>openid</td>
<td>URI</td>
<td>An openID that uniquely identifies the agent.</td>
</tr>
</table>

###### Example
```javascript
var authority = visca.setAuthorityByOpenid("Teacher","http://teacher.openid.example.org/");
```


### setAuthorityByAccount()

* Description: Use account to set owner.
* Parameters:

###### Example

```javascript
var authority = visca.setAuthorityByAccount("Teacher","http://www.example.com","13936749");
```

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>name</td>
<td>String</td>
<td>Full name of the Agent.</td>
</tr>
<tr>
<td>homePage</td>
<td>IRI</td>
<td>The canonical home page for the system the account is on. This is based on FOAF's accountServiceHomePage.</td>
</tr>
<tr>
<td>accountName</td>
<td>String</td>
<td>The unique id or name used to log in to this account. This is based on FOAF's accountName.</td>
</tr>
</table>

### setTimestamp()

* Description: set time stamp.
* Parameters: no.
* Return：Format [YYYY]-[MM]-[DD]T[hh]:[mm]:[ss.sss]Z of ISO String

###### Example

```javascript
var timestamp = visca.setTimestamp();
```