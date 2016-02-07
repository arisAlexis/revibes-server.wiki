All rest endpoints deal with JSON data or query parameters in plain text and emit HTTP errors.

The {} notation indicates that the parameter is passed in the URL otherwise it must be posted as a JSON object or query params. 

**all requests go to https://exchange/rest + the rest of the endpoint**

hitting the endpoint with /me works instead of providing the userId

{user} is either the userId or the email
