Generic entity for activities,events and whatever else can appear on the stream. It has a one-to-many relationship to user's that liked it but embedded for caching. 

User owner (stripped down)

String referenceId (a stream usually but any vertex can do)

Long timestamp

String body

String id

User[] likers (same as above)