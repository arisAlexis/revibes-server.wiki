Entity User:

String email NOT NULL

String username

String firstName NOT NULL MIN 2

String lastName NOT NULL MIN 2

Integer registrationDate

String facebookId

List<Rating> ratings

Map<String,Object> preferences

Integer messages (epoch days)

Boolean online

String address

List<Map> notifications;

Map password { hash,salt }

Boolean emailVerified

String phone

Integer birthdate (epoch days)

String description

List<String> tags

String mainImage="http://"+ Globals.S3_BUCKET+".s3.amazonaws.com/"+Globals.S3_FOLDER+"/user.png"; //default

List<String> images

Integer vibes=0

Double lat

Double lon

Long lastLogin