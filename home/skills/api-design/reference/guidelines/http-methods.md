# Http methods
When designing and implementing a RESTful API, the choice of [HTTP verbs](https://www.rfc-editor.org/rfc/rfc9110.html#name-method-definitions) plays a critical role in defining the actions that clients can perform on the resources exposed by the API. 

Following is a high level overview of the meaning of the preferred HTTP verbs in CO:

## POST
POST requests conveys the meaning of sending data to a server. This might be creating a new resource, or performing some action. Keep in mind that 
for REST APIs the return status codes should usually be one of 200, 201 or 204 on success, potentially returning a response body containing the created ID for the resource, the URL for where to access the resource or the resource itself. POST requests generally have side effects, like creating default resources that are tied to the.

## PUT 
PUT requests also conveys the meaning of sending data to a server. This should however, always be specific to a given resource.
Status codes are contextual when using PUT. Dependending on the implementation and how resource oriented the API is, PUT _might_ not create the resource if missing so a 404 is OK to return.  

Consider this endpoint:

```java
/dealers/{dealerId}/cars/{makeId}/{modelId}
```

If a PUT request is made to update a specific model but neither the dealer, the make nor the model exists the API owners must decide wether to create all of those resources or simply return a 404. 
Prefer the latter, since creating a dealer, a make _and_ a model requires a lot more information than what the simple PUT request had in the beginning. 


## DELETE
DELETE requests removes a resource, performing a hard or soft delete. Delete endpoints might have side effects due to i.e. cascading deletes. When it comes to the status codes,
the API should return 202 (mostly used in async operations), 204 or 200 on success. Returning a 404 is a no-op, since the consumers intention is to delete the resources. Thus, if the resources _is_ deleted prior to the consumer making the call, it is in fact a success.

## GET 
One of the "safe" operations, it's a read operation. A GET request should have _no_ side effects. It should return a resource, or a list of resources depending on the endpoint.
Given an endpoint where a list is returned, no null values or 404 should be returned. 
Consider this endpoint:
```java
/dealers/{dealerId}/cars
```

If no cars exists, an empty list should be returned along with a 200 status code. However, if the dealer itself does not exist returning a 404 is allowed.

### Notes

Remember that using a combination of verbs, resources and status codes it might be able to deduce certain things about your API that you do not want to expose. A simple example would be to make brute force HTTP requests to an endpoint, iterating over an id.
```java
/dealers/{dealerId}
```

If the first 10 returns a 404 but suddenly one gets a 401 due to access rights, a potential attacker knows that a dealer with that given id exists. Always be careful when considering what data to return in any context.

## Appendix

### Semantic Clarity
Each HTTP verb carries a specific semantic meaning. 
Selecting the appropriate verb helps in conveying the intended action clearly. 
For instance, using GET for retrieving data and POST for creating new resources, 
adheres to the principles of RESTful architecture and enhances the understandability of your API.

Every developer should know that by issuing a POST request to any endpoint will end up with a new resource being created. 

### Idempotency and Safety
Understanding [idempotency](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent) and the safe nature of HTTP verbs is crucial. 
Read operations (GET, HEAD) are generally considered safe and idempotent, meaning they should not cause any side effects on the server and can be repeated without changing the server state. 
On the other hand, write operations (POST, PUT, and DELETE) may have side effects and should be used with caution, ensuring that the API behaves predictably under various conditions.

Consider a DELETE endpoint for a top level resource, a cascading delete may be performed causing side effects due to deleting the entire object graph.

### Efficiency and Performance
Choosing the appropriate HTTP verb can also impact the efficiency and performance of your API. For example, using GET for retrieving data is efficient for read-only operations and allows caching of responses, thus reducing the server load and improving performance. Conversely, using POST for operations that could be handled with PUT or PATCH might result in unnecessary resource creation or updates, leading to inefficiencies.

### Client-Server Interaction
The selection of HTTP verbs influences how clients interact with your API. By adhering to standard HTTP semantics, you make it easier for developers to understand and use your API, leading to improved developer experience and faster integration of your API into their applications.

### Scalability and Maintainability
 Consistently using the appropriate HTTP verbs promotes scalability and maintainability of your API. It ensures that the API remains predictable and easy to extend as the application evolves. Additionally, it facilitates interoperability with other systems and frameworks that follow RESTful principles.

In summary, selecting the proper HTTP verb is a fundamental aspect of designing a RESTful API. It not only defines the behavior of the API endpoints but also contributes to the clarity, efficiency, and overall quality of the API. By carefully considering the semantics and implications of each HTTP verb, you can create APIs that are intuitive, robust, and easy to use.
