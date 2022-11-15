RestTemplate.execute() throws a RestClientException, which is the parent of several distinct errors that you may want to log or respond to differently:

## ResourceAccessException 
_(Spring says: I didn't get a response)_

This shows up when there is an IO errors of some kind (lost connection, etc).  Generally your API's response should be a 504 in this case, as you've failed to effectively act as a gateway to another service.

## UnknownContentTypeException 
_(Spring says: I got a response but I don't understand it)_

This shows up when the response from the service you're calling doesn't match the type you're tyring to assign it to.  Generally you API's response should be a 500, as something has gone wrong in the expected contract between your service and the downstream service.  Likely this is either your fault for changing your expectation or ignoring some breaking change, or the downstream services fault for not properly communicating a breaking change.

## RestClientResponseException & HttpStatusCodeException 
_(Spring says: I got a response, I understand it, but I don't like the status code)_

This is another parent class that covers scenarios where a HTTP status code is received that indicates an error

### RestClientResponseException > UnknownHttpStatusCodeException 
_(Spring says: I don't recognize this HTTP code)_

What is says on the tin; the service you're talking to sent a non-standard HTTP code.

### RestClientResponseException > HttpStatusCodeException > HttpClientErrorException 
_(Spring says: Something went wrong, and it's likely the fault of the client.)_

By default this is thrown when a 4xx HTTP status code is received.

### RestClientResponseException > HttpStatusCodeException > HttpServerErrorException 
_(Spring says: Something went wrong, and it's likely the fault of the server.)_

By default this is thrown when a 5xx HTTP status code is received.

## A note on default 4xx and 5xx response exception handling
Care should be taken to consider the behavior of generating an exception when a 4xx or 5xx status code is returned.  Just because a downstream service returns a 404, for example, does not necessarily mean you need to handle that with an exception.  Maybe a 404 is an acceptable response that you're and you're going to return a 204: No Content to your downstream client.  This isn't EXCEPTIONAL, so you shouldn't use an exception for it.  Using a custom ResponseErrorHandler on your RestTemplate, you can customize the behavior for throwing exceptions.  Exceptions are expensive from a performance standpoint.  In general it is better to explicitly handle expected response codes in the control flow of your rest client class than to allow an exception to be thrown.