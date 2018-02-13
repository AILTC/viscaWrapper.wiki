* Actor K posted on the forum
postedForum(actor, objectID, reDuration, reResponse, parentID, authority)

* P commented on K's post
commentedForumPost(actor, objectID, reDuration, reResponse, parentID, authority)

* R responded to P's comment
respondedForumComment(actor, objectID, reDuration, reResponse, parentID, authority)

* K edited the posted content
editedForumPosted(actor, objectID, reDuration, reResponse, parentID, authority)

* Q liked (voted up) P's comment
likedForumComment(actor, objectID, rawScore, reResponse, authority)

* Q disliked K's post
dislikedForumComment(actor, objectID, rawScore, reResponse, authority)

* Actor K posted on the forum from video V
postedForumVideo(actor, objectID, reDuration, reResponse, parentID, authority, time)

* Actor K read topic T (discussion thread) on the forum
readForumTopic(actor, objectID, reDuration, parentID, authority)

* Actor K deleted topic T (discussion thread) on the forum
deletedForumTopic(actor, objectID, parentID, authority)

