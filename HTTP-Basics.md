#  HTTP, Hyper Text Transfer Protocol
  
HTTP is a two way protocol for communicating between devices across the web. It is Stateless and assumes very little about its environment. It does not keep state between different message exchanges. This makes it quick and reliable across a myriad of devices and environments.

At its heart is URL, or Uniform Resource Location, these declare the location of the host however HTTP conveys what information is being requested or what task needs to be performed. It does so with a variety of verbs.  
* GET: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.
* POST: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.
* PUT: update an existing resource. The payload may contain the updated data for the resource.
* DELETE: delete an existing resource.

After making a request a status code response declares the status of the request.
## 2## Success
* 202 Accepted: the request was accepted but may not include the resource in the response. This is useful for async processing on the server side. The server may choose to send information for monitoring.
* 204 No Content: there is no message body in the response.
* 205 Reset Content: indicates to the client to reset its document view.
* 206 Partial Content: indicates that the response only contains partial content. Additional headers indicate the exact range and content expiration information.

## 3## Redirects
* 301 Moved Permanently: the resource is now located at a new URL.
* 303 See Other: the resource is temporarily located at a new URL. The Location response header contains the temporary URL.
* 304 Not Modified: the server has determined that the resource has not changed and the client should use its cached copy. This relies on the fact that the client is sending ETag (Enttity Tag) information that is a hash of the content. The server compares this with its own computed ETag to check for modifications.

## 4## Client Error
* 00 Bad Request: the request was malformed.
* 401 Unauthorized: request requires authentication. The client can repeat the request with the Authorization header. If the client already included the Authorization header, then the credentials were wrong.
* 403 Forbidden: server has denied access to the resource.
* 405 Method Not Allowed: invalid HTTP verb used in the request line, or the server does not support that verb.
* 409 Conflict: the server could not complete the request because the client is trying to modify a resource that is newer than the client's timestamp. Conflicts arise mostly for PUT requests during collaborative edits on a resource.

## 5## Server Error
* 501 Not Implemented: the server does not yet support the requested functionality.
* 503 Service Unavailable: this could happen if an internal system on the server has failed or the server is overloaded. Typically, the server won't even respond and the request will timeout.