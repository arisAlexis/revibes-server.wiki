Info (generic structure for describing actions (streams/notifications whatever) that happened in the system

String origin Retweet/Stream/Like/Comment/Geolocation

String[] sourceCanonicalNames (usually the username)

String[] sourceIds

String[] targetCanonicalNames (title of the activity or username)

String[] targetIds

List<String> sourceImages

String[] targetImages

String[] referenceCanonicalNames (usually the username)

String[] referenceIds

String[] referenceImages

String sourceType

String targetType (User/Activity)

long timestamp

String action any of the Actions class constants

String payload (containts links or other info, maybe a json object)

Comment[] comments

User[] likers (list of usernames of people who like this)