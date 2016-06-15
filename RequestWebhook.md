## RequestWebhookEvent

#### Public Methods and Properties

**String event.getMethod()**

Returns the current request method - GET, POST, PUT, DELETE or HEAD

**Object event.getQuery()**

Returns an object with the GET/POST parameters

**Object event.getHeaders()**

Returns an object with the request headers

**String event.getContent()**

Returns the request content (body)

## RequestWebhookResponse

#### Public Methods and Properties

**response.setContentType(contentType:String)**

Sets the response content type. Example: 'text/plain'

**response.setStatusCode(statusCode:Integer)**

Sets the response status code. Example: 200

**response.setContent(content)**

Sets the response content.

**response.send()**

Packages and sends the response back to the phone
