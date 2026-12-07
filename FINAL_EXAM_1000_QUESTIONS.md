# Final exam practice bank — 200 prompts in 1,000 numbered entries

Generated from the supplied final-exam study guide. Each question has one best answer and a short explanation.

## How to use this bank

Practice the 200 distinct prompts once by answering questions 1, 6, 11, and so on through 996. Each prompt appears five times with reordered choices. The bank covers material from sections 1–7 of the guide, plus mixed review. Bun, Tailwind utilities, and sections 8–13 (TypeScript, React, Next.js, TanStack Query, shadcn/ui, and Git/GitHub including Husky) are outside its coverage.

## References

- [REST constraints](https://roy.gbiv.com/pubs/dissertation/rest_arch_style.htm) · [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html) · [PATCH](https://www.rfc-editor.org/rfc/rfc5789) · [429](https://www.rfc-editor.org/rfc/rfc6585)
- [SQLite keys](https://sqlite.org/lang_createtable.html) · [SELECT](https://sqlite.org/lang_select.html) · [Aggregates](https://sqlite.org/lang_aggfunc.html) · [Foreign keys](https://sqlite.org/foreignkeys.html)
- [FastAPI query parameters](https://fastapi.tiangolo.com/tutorial/query-params/) · [Response models](https://fastapi.tiangolo.com/tutorial/response-model/) · [SQLModel updates](https://sqlmodel.tiangolo.com/tutorial/fastapi/update/)
- [uv command reference](https://docs.astral.sh/uv/reference/cli/) · [Locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/)
- [ECMAScript](https://tc39.es/ecma262/) · [DOM events](https://dom.spec.whatwg.org/) · [HTML](https://html.spec.whatwg.org/multipage/) · [WAI image guidance](https://www.w3.org/WAI/tutorials/images/)
- [CSS positioned layout](https://drafts.csswg.org/css-position-3/) · [Flexbox](https://www.w3.org/TR/css-flexbox-1/)

## REST and HTTP

### 1. Which answer is correct?

REST stands for what?

- A. Representational State Transfer
- B. Resource Encoding and Server Transport
- C. Reliable Endpoint Session Technology
- D. Remote Execution Service Transfer

**Answer:** A. Representational State Transfer

**Why:** REST is an architectural style called Representational State Transfer.

### 2. A student is reviewing this concept. Which choice should they select?

REST stands for what?

- A. Remote Execution Service Transfer
- B. Reliable Endpoint Session Technology
- C. Resource Encoding and Server Transport
- D. Representational State Transfer

**Answer:** D. Representational State Transfer

**Why:** REST is an architectural style called Representational State Transfer.

### 3. Which statement best completes the idea?

REST stands for what?

- A. Remote Execution Service Transfer
- B. Representational State Transfer
- C. Resource Encoding and Server Transport
- D. Reliable Endpoint Session Technology

**Answer:** B. Representational State Transfer

**Why:** REST is an architectural style called Representational State Transfer.

### 4. On the exam, which option is the best answer?

REST stands for what?

- A. Representational State Transfer
- B. Reliable Endpoint Session Technology
- C. Remote Execution Service Transfer
- D. Resource Encoding and Server Transport

**Answer:** A. Representational State Transfer

**Why:** REST is an architectural style called Representational State Transfer.

### 5. Which choice accurately describes the behavior?

REST stands for what?

- A. Reliable Endpoint Session Technology
- B. Resource Encoding and Server Transport
- C. Representational State Transfer
- D. Remote Execution Service Transfer

**Answer:** C. Representational State Transfer

**Why:** REST is an architectural style called Representational State Transfer.

### 6. Which answer is correct?

Which REST constraint separates user-interface concerns from data-storage concerns?

- A. Cacheability
- B. Code on demand
- C. Statelessness
- D. Client-server

**Answer:** D. Client-server

**Why:** Client-server separation keeps interface and server/data responsibilities distinct.

### 7. A student is reviewing this concept. Which choice should they select?

Which REST constraint separates user-interface concerns from data-storage concerns?

- A. Statelessness
- B. Client-server
- C. Cacheability
- D. Code on demand

**Answer:** B. Client-server

**Why:** Client-server separation keeps interface and server/data responsibilities distinct.

### 8. Which statement best completes the idea?

Which REST constraint separates user-interface concerns from data-storage concerns?

- A. Client-server
- B. Cacheability
- C. Code on demand
- D. Statelessness

**Answer:** A. Client-server

**Why:** Client-server separation keeps interface and server/data responsibilities distinct.

### 9. On the exam, which option is the best answer?

Which REST constraint separates user-interface concerns from data-storage concerns?

- A. Client-server
- B. Cacheability
- C. Code on demand
- D. Statelessness

**Answer:** A. Client-server

**Why:** Client-server separation keeps interface and server/data responsibilities distinct.

### 10. Which choice accurately describes the behavior?

Which REST constraint separates user-interface concerns from data-storage concerns?

- A. Code on demand
- B. Statelessness
- C. Client-server
- D. Cacheability

**Answer:** C. Client-server

**Why:** Client-server separation keeps interface and server/data responsibilities distinct.

### 11. Which answer is correct?

What does REST statelessness require?

- A. The server stores no resource data
- B. Each request contains the information needed to understand it
- C. The client must use JSON
- D. Every response must be cached

**Answer:** B. Each request contains the information needed to understand it

**Why:** The server does not depend on stored client-session context to interpret a request.

### 12. A student is reviewing this concept. Which choice should they select?

What does REST statelessness require?

- A. The client must use JSON
- B. The server stores no resource data
- C. Every response must be cached
- D. Each request contains the information needed to understand it

**Answer:** D. Each request contains the information needed to understand it

**Why:** The server does not depend on stored client-session context to interpret a request.

### 13. Which statement best completes the idea?

What does REST statelessness require?

- A. Every response must be cached
- B. The client must use JSON
- C. Each request contains the information needed to understand it
- D. The server stores no resource data

**Answer:** C. Each request contains the information needed to understand it

**Why:** The server does not depend on stored client-session context to interpret a request.

### 14. On the exam, which option is the best answer?

What does REST statelessness require?

- A. Every response must be cached
- B. Each request contains the information needed to understand it
- C. The client must use JSON
- D. The server stores no resource data

**Answer:** B. Each request contains the information needed to understand it

**Why:** The server does not depend on stored client-session context to interpret a request.

### 15. Which choice accurately describes the behavior?

What does REST statelessness require?

- A. The server stores no resource data
- B. The client must use JSON
- C. Each request contains the information needed to understand it
- D. Every response must be cached

**Answer:** C. Each request contains the information needed to understand it

**Why:** The server does not depend on stored client-session context to interpret a request.

### 16. Which answer is correct?

Which REST constraint allows responses to be reused when rules permit?

- A. Layered system
- B. Cacheability
- C. Client-server
- D. Uniform interface

**Answer:** B. Cacheability

**Why:** Cacheability permits reuse of eligible responses.

### 17. A student is reviewing this concept. Which choice should they select?

Which REST constraint allows responses to be reused when rules permit?

- A. Cacheability
- B. Layered system
- C. Client-server
- D. Uniform interface

**Answer:** A. Cacheability

**Why:** Cacheability permits reuse of eligible responses.

### 18. Which statement best completes the idea?

Which REST constraint allows responses to be reused when rules permit?

- A. Cacheability
- B. Client-server
- C. Uniform interface
- D. Layered system

**Answer:** A. Cacheability

**Why:** Cacheability permits reuse of eligible responses.

### 19. On the exam, which option is the best answer?

Which REST constraint allows responses to be reused when rules permit?

- A. Cacheability
- B. Uniform interface
- C. Layered system
- D. Client-server

**Answer:** A. Cacheability

**Why:** Cacheability permits reuse of eligible responses.

### 20. Which choice accurately describes the behavior?

Which REST constraint allows responses to be reused when rules permit?

- A. Client-server
- B. Layered system
- C. Uniform interface
- D. Cacheability

**Answer:** D. Cacheability

**Why:** Cacheability permits reuse of eligible responses.

### 21. Which answer is correct?

Does REST require JSON representations?

- A. Only HTML is allowed
- B. Only XML is allowed
- C. Yes, JSON is mandatory
- D. No; REST can use multiple media types

**Answer:** D. No; REST can use multiple media types

**Why:** JSON is common but not required by REST.

### 22. A student is reviewing this concept. Which choice should they select?

Does REST require JSON representations?

- A. No; REST can use multiple media types
- B. Only HTML is allowed
- C. Yes, JSON is mandatory
- D. Only XML is allowed

**Answer:** A. No; REST can use multiple media types

**Why:** JSON is common but not required by REST.

### 23. Which statement best completes the idea?

Does REST require JSON representations?

- A. Only HTML is allowed
- B. No; REST can use multiple media types
- C. Yes, JSON is mandatory
- D. Only XML is allowed

**Answer:** B. No; REST can use multiple media types

**Why:** JSON is common but not required by REST.

### 24. On the exam, which option is the best answer?

Does REST require JSON representations?

- A. No; REST can use multiple media types
- B. Only XML is allowed
- C. Only HTML is allowed
- D. Yes, JSON is mandatory

**Answer:** A. No; REST can use multiple media types

**Why:** JSON is common but not required by REST.

### 25. Which choice accurately describes the behavior?

Does REST require JSON representations?

- A. Only HTML is allowed
- B. Yes, JSON is mandatory
- C. No; REST can use multiple media types
- D. Only XML is allowed

**Answer:** C. No; REST can use multiple media types

**Why:** JSON is common but not required by REST.

### 26. Which answer is correct?

Which method is defined as safe and retrieves a representation?

- A. GET
- B. PUT
- C. DELETE
- D. POST

**Answer:** A. GET

**Why:** GET retrieves a representation and is safe by definition.

### 27. A student is reviewing this concept. Which choice should they select?

Which method is defined as safe and retrieves a representation?

- A. PUT
- B. POST
- C. DELETE
- D. GET

**Answer:** D. GET

**Why:** GET retrieves a representation and is safe by definition.

### 28. Which statement best completes the idea?

Which method is defined as safe and retrieves a representation?

- A. POST
- B. GET
- C. PUT
- D. DELETE

**Answer:** B. GET

**Why:** GET retrieves a representation and is safe by definition.

### 29. On the exam, which option is the best answer?

Which method is defined as safe and retrieves a representation?

- A. PUT
- B. POST
- C. DELETE
- D. GET

**Answer:** D. GET

**Why:** GET retrieves a representation and is safe by definition.

### 30. Which choice accurately describes the behavior?

Which method is defined as safe and retrieves a representation?

- A. PUT
- B. GET
- C. POST
- D. DELETE

**Answer:** B. GET

**Why:** GET retrieves a representation and is safe by definition.

### 31. Which answer is correct?

What is special about HEAD compared with GET?

- A. It cannot use headers
- B. It returns no response content body
- C. It always changes data
- D. It is only for deleting resources

**Answer:** B. It returns no response content body

**Why:** HEAD is like GET without the response body.

### 32. A student is reviewing this concept. Which choice should they select?

What is special about HEAD compared with GET?

- A. It always changes data
- B. It cannot use headers
- C. It returns no response content body
- D. It is only for deleting resources

**Answer:** C. It returns no response content body

**Why:** HEAD is like GET without the response body.

### 33. Which statement best completes the idea?

What is special about HEAD compared with GET?

- A. It returns no response content body
- B. It is only for deleting resources
- C. It always changes data
- D. It cannot use headers

**Answer:** A. It returns no response content body

**Why:** HEAD is like GET without the response body.

### 34. On the exam, which option is the best answer?

What is special about HEAD compared with GET?

- A. It cannot use headers
- B. It is only for deleting resources
- C. It always changes data
- D. It returns no response content body

**Answer:** D. It returns no response content body

**Why:** HEAD is like GET without the response body.

### 35. Which choice accurately describes the behavior?

What is special about HEAD compared with GET?

- A. It returns no response content body
- B. It always changes data
- C. It cannot use headers
- D. It is only for deleting resources

**Answer:** A. It returns no response content body

**Why:** HEAD is like GET without the response body.

### 36. Which answer is correct?

Which method commonly submits data to create a member of a collection?

- A. OPTIONS
- B. TRACE
- C. HEAD
- D. POST

**Answer:** D. POST

**Why:** POST commonly submits data for processing and is not inherently idempotent.

### 37. A student is reviewing this concept. Which choice should they select?

Which method commonly submits data to create a member of a collection?

- A. POST
- B. HEAD
- C. OPTIONS
- D. TRACE

**Answer:** A. POST

**Why:** POST commonly submits data for processing and is not inherently idempotent.

### 38. Which statement best completes the idea?

Which method commonly submits data to create a member of a collection?

- A. POST
- B. OPTIONS
- C. TRACE
- D. HEAD

**Answer:** A. POST

**Why:** POST commonly submits data for processing and is not inherently idempotent.

### 39. On the exam, which option is the best answer?

Which method commonly submits data to create a member of a collection?

- A. TRACE
- B. OPTIONS
- C. HEAD
- D. POST

**Answer:** D. POST

**Why:** POST commonly submits data for processing and is not inherently idempotent.

### 40. Which choice accurately describes the behavior?

Which method commonly submits data to create a member of a collection?

- A. TRACE
- B. POST
- C. HEAD
- D. OPTIONS

**Answer:** B. POST

**Why:** POST commonly submits data for processing and is not inherently idempotent.

### 41. Which answer is correct?

Which method replaces the target resource state with the supplied representation?

- A. HEAD
- B. PATCH
- C. POST
- D. PUT

**Answer:** D. PUT

**Why:** PUT is used for replacement and is idempotent by semantics.

### 42. A student is reviewing this concept. Which choice should they select?

Which method replaces the target resource state with the supplied representation?

- A. HEAD
- B. PUT
- C. POST
- D. PATCH

**Answer:** B. PUT

**Why:** PUT is used for replacement and is idempotent by semantics.

### 43. Which statement best completes the idea?

Which method replaces the target resource state with the supplied representation?

- A. PATCH
- B. PUT
- C. HEAD
- D. POST

**Answer:** B. PUT

**Why:** PUT is used for replacement and is idempotent by semantics.

### 44. On the exam, which option is the best answer?

Which method replaces the target resource state with the supplied representation?

- A. PUT
- B. PATCH
- C. HEAD
- D. POST

**Answer:** A. PUT

**Why:** PUT is used for replacement and is idempotent by semantics.

### 45. Which choice accurately describes the behavior?

Which method replaces the target resource state with the supplied representation?

- A. PATCH
- B. PUT
- C. HEAD
- D. POST

**Answer:** B. PUT

**Why:** PUT is used for replacement and is idempotent by semantics.

### 46. Which answer is correct?

Which method applies partial changes?

- A. PUT
- B. PATCH
- C. GET
- D. HEAD

**Answer:** B. PATCH

**Why:** PATCH applies partial modifications; idempotence depends on the operation.

### 47. A student is reviewing this concept. Which choice should they select?

Which method applies partial changes?

- A. HEAD
- B. PUT
- C. GET
- D. PATCH

**Answer:** D. PATCH

**Why:** PATCH applies partial modifications; idempotence depends on the operation.

### 48. Which statement best completes the idea?

Which method applies partial changes?

- A. HEAD
- B. PATCH
- C. PUT
- D. GET

**Answer:** B. PATCH

**Why:** PATCH applies partial modifications; idempotence depends on the operation.

### 49. On the exam, which option is the best answer?

Which method applies partial changes?

- A. PATCH
- B. PUT
- C. GET
- D. HEAD

**Answer:** A. PATCH

**Why:** PATCH applies partial modifications; idempotence depends on the operation.

### 50. Which choice accurately describes the behavior?

Which method applies partial changes?

- A. HEAD
- B. GET
- C. PUT
- D. PATCH

**Answer:** D. PATCH

**Why:** PATCH applies partial modifications; idempotence depends on the operation.

### 51. Which answer is correct?

What does idempotent mean for an HTTP request?

- A. It can never fail
- B. It always returns the same bytes
- C. Repeating it has the same intended server effect as doing it once
- D. It is always safe

**Answer:** C. Repeating it has the same intended server effect as doing it once

**Why:** Idempotence concerns intended server effect, not identical responses.

### 52. A student is reviewing this concept. Which choice should they select?

What does idempotent mean for an HTTP request?

- A. Repeating it has the same intended server effect as doing it once
- B. It is always safe
- C. It can never fail
- D. It always returns the same bytes

**Answer:** A. Repeating it has the same intended server effect as doing it once

**Why:** Idempotence concerns intended server effect, not identical responses.

### 53. Which statement best completes the idea?

What does idempotent mean for an HTTP request?

- A. It can never fail
- B. Repeating it has the same intended server effect as doing it once
- C. It always returns the same bytes
- D. It is always safe

**Answer:** B. Repeating it has the same intended server effect as doing it once

**Why:** Idempotence concerns intended server effect, not identical responses.

### 54. On the exam, which option is the best answer?

What does idempotent mean for an HTTP request?

- A. It can never fail
- B. It always returns the same bytes
- C. Repeating it has the same intended server effect as doing it once
- D. It is always safe

**Answer:** C. Repeating it has the same intended server effect as doing it once

**Why:** Idempotence concerns intended server effect, not identical responses.

### 55. Which choice accurately describes the behavior?

What does idempotent mean for an HTTP request?

- A. Repeating it has the same intended server effect as doing it once
- B. It always returns the same bytes
- C. It can never fail
- D. It is always safe

**Answer:** A. Repeating it has the same intended server effect as doing it once

**Why:** Idempotence concerns intended server effect, not identical responses.

### 56. Which answer is correct?

Which header describes the media type of content being sent?

- A. Accept
- B. Location
- C. Allow
- D. Content-Type

**Answer:** D. Content-Type

**Why:** Content-Type describes the request or message content format.

### 57. A student is reviewing this concept. Which choice should they select?

Which header describes the media type of content being sent?

- A. Accept
- B. Allow
- C. Content-Type
- D. Location

**Answer:** C. Content-Type

**Why:** Content-Type describes the request or message content format.

### 58. Which statement best completes the idea?

Which header describes the media type of content being sent?

- A. Location
- B. Allow
- C. Accept
- D. Content-Type

**Answer:** D. Content-Type

**Why:** Content-Type describes the request or message content format.

### 59. On the exam, which option is the best answer?

Which header describes the media type of content being sent?

- A. Content-Type
- B. Location
- C. Accept
- D. Allow

**Answer:** A. Content-Type

**Why:** Content-Type describes the request or message content format.

### 60. Which choice accurately describes the behavior?

Which header describes the media type of content being sent?

- A. Allow
- B. Accept
- C. Location
- D. Content-Type

**Answer:** D. Content-Type

**Why:** Content-Type describes the request or message content format.

### 61. Which answer is correct?

Which header lists response media types preferred by the requester?

- A. Authorization
- B. Content-Type
- C. Accept
- D. Allow

**Answer:** C. Accept

**Why:** Accept communicates preferred response representations.

### 62. A student is reviewing this concept. Which choice should they select?

Which header lists response media types preferred by the requester?

- A. Content-Type
- B. Authorization
- C. Accept
- D. Allow

**Answer:** C. Accept

**Why:** Accept communicates preferred response representations.

### 63. Which statement best completes the idea?

Which header lists response media types preferred by the requester?

- A. Authorization
- B. Content-Type
- C. Allow
- D. Accept

**Answer:** D. Accept

**Why:** Accept communicates preferred response representations.

### 64. On the exam, which option is the best answer?

Which header lists response media types preferred by the requester?

- A. Accept
- B. Authorization
- C. Allow
- D. Content-Type

**Answer:** A. Accept

**Why:** Accept communicates preferred response representations.

### 65. Which choice accurately describes the behavior?

Which header lists response media types preferred by the requester?

- A. Allow
- B. Authorization
- C. Content-Type
- D. Accept

**Answer:** D. Accept

**Why:** Accept communicates preferred response representations.

### 66. Which answer is correct?

Which header is required in an origin server response to 405?

- A. Content-Length
- B. Accept
- C. Allow
- D. Host

**Answer:** C. Allow

**Why:** Allow lists methods supported by the resource.

### 67. A student is reviewing this concept. Which choice should they select?

Which header is required in an origin server response to 405?

- A. Allow
- B. Content-Length
- C. Accept
- D. Host

**Answer:** A. Allow

**Why:** Allow lists methods supported by the resource.

### 68. Which statement best completes the idea?

Which header is required in an origin server response to 405?

- A. Host
- B. Content-Length
- C. Accept
- D. Allow

**Answer:** D. Allow

**Why:** Allow lists methods supported by the resource.

### 69. On the exam, which option is the best answer?

Which header is required in an origin server response to 405?

- A. Content-Length
- B. Allow
- C. Host
- D. Accept

**Answer:** B. Allow

**Why:** Allow lists methods supported by the resource.

### 70. Which choice accurately describes the behavior?

Which header is required in an origin server response to 405?

- A. Accept
- B. Content-Length
- C. Host
- D. Allow

**Answer:** D. Allow

**Why:** Allow lists methods supported by the resource.

### 71. Which answer is correct?

Which status code commonly indicates successful creation?

- A. 202 Accepted
- B. 201 Created
- C. 204 No Content
- D. 200 OK

**Answer:** B. 201 Created

**Why:** 201 indicates that the request created resource(s).

### 72. A student is reviewing this concept. Which choice should they select?

Which status code commonly indicates successful creation?

- A. 202 Accepted
- B. 200 OK
- C. 204 No Content
- D. 201 Created

**Answer:** D. 201 Created

**Why:** 201 indicates that the request created resource(s).

### 73. Which statement best completes the idea?

Which status code commonly indicates successful creation?

- A. 200 OK
- B. 202 Accepted
- C. 201 Created
- D. 204 No Content

**Answer:** C. 201 Created

**Why:** 201 indicates that the request created resource(s).

### 74. On the exam, which option is the best answer?

Which status code commonly indicates successful creation?

- A. 204 No Content
- B. 201 Created
- C. 202 Accepted
- D. 200 OK

**Answer:** B. 201 Created

**Why:** 201 indicates that the request created resource(s).

### 75. Which choice accurately describes the behavior?

Which status code commonly indicates successful creation?

- A. 201 Created
- B. 200 OK
- C. 204 No Content
- D. 202 Accepted

**Answer:** A. 201 Created

**Why:** 201 indicates that the request created resource(s).

### 76. Which answer is correct?

Which status code means accepted for processing that may not be finished?

- A. 304 Not Modified
- B. 202 Accepted
- C. 201 Created
- D. 503 Service Unavailable

**Answer:** B. 202 Accepted

**Why:** 202 indicates acceptance without guaranteeing completion.

### 77. A student is reviewing this concept. Which choice should they select?

Which status code means accepted for processing that may not be finished?

- A. 202 Accepted
- B. 304 Not Modified
- C. 503 Service Unavailable
- D. 201 Created

**Answer:** A. 202 Accepted

**Why:** 202 indicates acceptance without guaranteeing completion.

### 78. Which statement best completes the idea?

Which status code means accepted for processing that may not be finished?

- A. 304 Not Modified
- B. 202 Accepted
- C. 503 Service Unavailable
- D. 201 Created

**Answer:** B. 202 Accepted

**Why:** 202 indicates acceptance without guaranteeing completion.

### 79. On the exam, which option is the best answer?

Which status code means accepted for processing that may not be finished?

- A. 201 Created
- B. 202 Accepted
- C. 304 Not Modified
- D. 503 Service Unavailable

**Answer:** B. 202 Accepted

**Why:** 202 indicates acceptance without guaranteeing completion.

### 80. Which choice accurately describes the behavior?

Which status code means accepted for processing that may not be finished?

- A. 304 Not Modified
- B. 202 Accepted
- C. 201 Created
- D. 503 Service Unavailable

**Answer:** B. 202 Accepted

**Why:** 202 indicates acceptance without guaranteeing completion.

### 81. Which answer is correct?

Which listed success status explicitly forbids response content?

- A. 200 OK
- B. 201 Created
- C. 204 No Content
- D. 206 Partial Content

**Answer:** C. 204 No Content

**Why:** A 204 response ends after its headers.

### 82. A student is reviewing this concept. Which choice should they select?

Which listed success status explicitly forbids response content?

- A. 206 Partial Content
- B. 200 OK
- C. 204 No Content
- D. 201 Created

**Answer:** C. 204 No Content

**Why:** A 204 response ends after its headers.

### 83. Which statement best completes the idea?

Which listed success status explicitly forbids response content?

- A. 206 Partial Content
- B. 201 Created
- C. 204 No Content
- D. 200 OK

**Answer:** C. 204 No Content

**Why:** A 204 response ends after its headers.

### 84. On the exam, which option is the best answer?

Which listed success status explicitly forbids response content?

- A. 204 No Content
- B. 200 OK
- C. 206 Partial Content
- D. 201 Created

**Answer:** A. 204 No Content

**Why:** A 204 response ends after its headers.

### 85. Which choice accurately describes the behavior?

Which listed success status explicitly forbids response content?

- A. 200 OK
- B. 206 Partial Content
- C. 204 No Content
- D. 201 Created

**Answer:** C. 204 No Content

**Why:** A 204 response ends after its headers.

### 86. Which answer is correct?

What does 304 Not Modified allow a client to do?

- A. Treat the resource as permanently gone
- B. Use its stored representation
- C. Assume authentication succeeded
- D. Retry with POST

**Answer:** B. Use its stored representation

**Why:** 304 supports conditional caching.

### 87. A student is reviewing this concept. Which choice should they select?

What does 304 Not Modified allow a client to do?

- A. Use its stored representation
- B. Treat the resource as permanently gone
- C. Assume authentication succeeded
- D. Retry with POST

**Answer:** A. Use its stored representation

**Why:** 304 supports conditional caching.

### 88. Which statement best completes the idea?

What does 304 Not Modified allow a client to do?

- A. Retry with POST
- B. Treat the resource as permanently gone
- C. Use its stored representation
- D. Assume authentication succeeded

**Answer:** C. Use its stored representation

**Why:** 304 supports conditional caching.

### 89. On the exam, which option is the best answer?

What does 304 Not Modified allow a client to do?

- A. Treat the resource as permanently gone
- B. Use its stored representation
- C. Retry with POST
- D. Assume authentication succeeded

**Answer:** B. Use its stored representation

**Why:** 304 supports conditional caching.

### 90. Which choice accurately describes the behavior?

What does 304 Not Modified allow a client to do?

- A. Retry with POST
- B. Use its stored representation
- C. Treat the resource as permanently gone
- D. Assume authentication succeeded

**Answer:** B. Use its stored representation

**Why:** 304 supports conditional caching.

### 91. Which answer is correct?

Which temporary redirect requires the client to preserve the request method when it follows automatically?

- A. 301 Moved Permanently
- B. 304 Not Modified
- C. 302 Found
- D. 307 Temporary Redirect

**Answer:** D. 307 Temporary Redirect

**Why:** 307 requires method preservation when followed.

### 92. A student is reviewing this concept. Which choice should they select?

Which temporary redirect requires the client to preserve the request method when it follows automatically?

- A. 302 Found
- B. 301 Moved Permanently
- C. 307 Temporary Redirect
- D. 304 Not Modified

**Answer:** C. 307 Temporary Redirect

**Why:** 307 requires method preservation when followed.

### 93. Which statement best completes the idea?

Which temporary redirect requires the client to preserve the request method when it follows automatically?

- A. 307 Temporary Redirect
- B. 301 Moved Permanently
- C. 304 Not Modified
- D. 302 Found

**Answer:** A. 307 Temporary Redirect

**Why:** 307 requires method preservation when followed.

### 94. On the exam, which option is the best answer?

Which temporary redirect requires the client to preserve the request method when it follows automatically?

- A. 304 Not Modified
- B. 307 Temporary Redirect
- C. 302 Found
- D. 301 Moved Permanently

**Answer:** B. 307 Temporary Redirect

**Why:** 307 requires method preservation when followed.

### 95. Which choice accurately describes the behavior?

Which temporary redirect requires the client to preserve the request method when it follows automatically?

- A. 302 Found
- B. 307 Temporary Redirect
- C. 301 Moved Permanently
- D. 304 Not Modified

**Answer:** B. 307 Temporary Redirect

**Why:** 307 requires method preservation when followed.

### 96. Which answer is correct?

Which permanent redirect requires the client to preserve the request method when it follows automatically?

- A. 308 Permanent Redirect
- B. 301 Moved Permanently
- C. 303 See Other
- D. 307 Temporary Redirect

**Answer:** A. 308 Permanent Redirect

**Why:** 308 is the permanent method-preserving redirect.

### 97. A student is reviewing this concept. Which choice should they select?

Which permanent redirect requires the client to preserve the request method when it follows automatically?

- A. 301 Moved Permanently
- B. 308 Permanent Redirect
- C. 303 See Other
- D. 307 Temporary Redirect

**Answer:** B. 308 Permanent Redirect

**Why:** 308 is the permanent method-preserving redirect.

### 98. Which statement best completes the idea?

Which permanent redirect requires the client to preserve the request method when it follows automatically?

- A. 308 Permanent Redirect
- B. 307 Temporary Redirect
- C. 301 Moved Permanently
- D. 303 See Other

**Answer:** A. 308 Permanent Redirect

**Why:** 308 is the permanent method-preserving redirect.

### 99. On the exam, which option is the best answer?

Which permanent redirect requires the client to preserve the request method when it follows automatically?

- A. 303 See Other
- B. 301 Moved Permanently
- C. 308 Permanent Redirect
- D. 307 Temporary Redirect

**Answer:** C. 308 Permanent Redirect

**Why:** 308 is the permanent method-preserving redirect.

### 100. Which choice accurately describes the behavior?

Which permanent redirect requires the client to preserve the request method when it follows automatically?

- A. 307 Temporary Redirect
- B. 303 See Other
- C. 308 Permanent Redirect
- D. 301 Moved Permanently

**Answer:** C. 308 Permanent Redirect

**Why:** 308 is the permanent method-preserving redirect.

### 101. Which answer is correct?

Which status means authentication credentials are missing or invalid?

- A. 404 Not Found
- B. 400 Bad Request
- C. 403 Forbidden
- D. 401 Unauthorized

**Answer:** D. 401 Unauthorized

**Why:** 401 is an authentication challenge, not simply a permissions failure.

### 102. A student is reviewing this concept. Which choice should they select?

Which status means authentication credentials are missing or invalid?

- A. 400 Bad Request
- B. 401 Unauthorized
- C. 404 Not Found
- D. 403 Forbidden

**Answer:** B. 401 Unauthorized

**Why:** 401 is an authentication challenge, not simply a permissions failure.

### 103. Which statement best completes the idea?

Which status means authentication credentials are missing or invalid?

- A. 401 Unauthorized
- B. 400 Bad Request
- C. 404 Not Found
- D. 403 Forbidden

**Answer:** A. 401 Unauthorized

**Why:** 401 is an authentication challenge, not simply a permissions failure.

### 104. On the exam, which option is the best answer?

Which status means authentication credentials are missing or invalid?

- A. 403 Forbidden
- B. 401 Unauthorized
- C. 404 Not Found
- D. 400 Bad Request

**Answer:** B. 401 Unauthorized

**Why:** 401 is an authentication challenge, not simply a permissions failure.

### 105. Which choice accurately describes the behavior?

Which status means authentication credentials are missing or invalid?

- A. 404 Not Found
- B. 400 Bad Request
- C. 401 Unauthorized
- D. 403 Forbidden

**Answer:** C. 401 Unauthorized

**Why:** 401 is an authentication challenge, not simply a permissions failure.

### 106. Which answer is correct?

Which status means the server understood the request but refuses it?

- A. 401 Unauthorized
- B. 403 Forbidden
- C. 409 Conflict
- D. 404 Not Found

**Answer:** B. 403 Forbidden

**Why:** 403 commonly indicates insufficient permission.

### 107. A student is reviewing this concept. Which choice should they select?

Which status means the server understood the request but refuses it?

- A. 409 Conflict
- B. 404 Not Found
- C. 401 Unauthorized
- D. 403 Forbidden

**Answer:** D. 403 Forbidden

**Why:** 403 commonly indicates insufficient permission.

### 108. Which statement best completes the idea?

Which status means the server understood the request but refuses it?

- A. 404 Not Found
- B. 401 Unauthorized
- C. 403 Forbidden
- D. 409 Conflict

**Answer:** C. 403 Forbidden

**Why:** 403 commonly indicates insufficient permission.

### 109. On the exam, which option is the best answer?

Which status means the server understood the request but refuses it?

- A. 404 Not Found
- B. 409 Conflict
- C. 401 Unauthorized
- D. 403 Forbidden

**Answer:** D. 403 Forbidden

**Why:** 403 commonly indicates insufficient permission.

### 110. Which choice accurately describes the behavior?

Which status means the server understood the request but refuses it?

- A. 401 Unauthorized
- B. 403 Forbidden
- C. 409 Conflict
- D. 404 Not Found

**Answer:** B. 403 Forbidden

**Why:** 403 commonly indicates insufficient permission.

### 111. Which answer is correct?

Which status says access to the resource is gone and the origin server expects that condition to be permanent?

- A. 504 Gateway Timeout
- B. 503 Service Unavailable
- C. 404 Not Found
- D. 410 Gone

**Answer:** D. 410 Gone

**Why:** 410 communicates likely permanent loss of access. A 404 leaves the duration unspecified.

### 112. A student is reviewing this concept. Which choice should they select?

Which status says access to the resource is gone and the origin server expects that condition to be permanent?

- A. 410 Gone
- B. 503 Service Unavailable
- C. 404 Not Found
- D. 504 Gateway Timeout

**Answer:** A. 410 Gone

**Why:** 410 communicates likely permanent loss of access. A 404 leaves the duration unspecified.

### 113. Which statement best completes the idea?

Which status says access to the resource is gone and the origin server expects that condition to be permanent?

- A. 504 Gateway Timeout
- B. 410 Gone
- C. 503 Service Unavailable
- D. 404 Not Found

**Answer:** B. 410 Gone

**Why:** 410 communicates likely permanent loss of access. A 404 leaves the duration unspecified.

### 114. On the exam, which option is the best answer?

Which status says access to the resource is gone and the origin server expects that condition to be permanent?

- A. 410 Gone
- B. 404 Not Found
- C. 504 Gateway Timeout
- D. 503 Service Unavailable

**Answer:** A. 410 Gone

**Why:** 410 communicates likely permanent loss of access. A 404 leaves the duration unspecified.

### 115. Which choice accurately describes the behavior?

Which status says access to the resource is gone and the origin server expects that condition to be permanent?

- A. 503 Service Unavailable
- B. 410 Gone
- C. 404 Not Found
- D. 504 Gateway Timeout

**Answer:** B. 410 Gone

**Why:** 410 communicates likely permanent loss of access. A 404 leaves the duration unspecified.

### 116. Which answer is correct?

Which status indicates a known method is unsupported for a resource?

- A. 415 Unsupported Media Type
- B. 400 Bad Request
- C. 501 Not Implemented
- D. 405 Method Not Allowed

**Answer:** D. 405 Method Not Allowed

**Why:** 405 means the method is known but not supported there.

### 117. A student is reviewing this concept. Which choice should they select?

Which status indicates a known method is unsupported for a resource?

- A. 400 Bad Request
- B. 501 Not Implemented
- C. 405 Method Not Allowed
- D. 415 Unsupported Media Type

**Answer:** C. 405 Method Not Allowed

**Why:** 405 means the method is known but not supported there.

### 118. Which statement best completes the idea?

Which status indicates a known method is unsupported for a resource?

- A. 415 Unsupported Media Type
- B. 405 Method Not Allowed
- C. 501 Not Implemented
- D. 400 Bad Request

**Answer:** B. 405 Method Not Allowed

**Why:** 405 means the method is known but not supported there.

### 119. On the exam, which option is the best answer?

Which status indicates a known method is unsupported for a resource?

- A. 501 Not Implemented
- B. 405 Method Not Allowed
- C. 415 Unsupported Media Type
- D. 400 Bad Request

**Answer:** B. 405 Method Not Allowed

**Why:** 405 means the method is known but not supported there.

### 120. Which choice accurately describes the behavior?

Which status indicates a known method is unsupported for a resource?

- A. 501 Not Implemented
- B. 415 Unsupported Media Type
- C. 400 Bad Request
- D. 405 Method Not Allowed

**Answer:** D. 405 Method Not Allowed

**Why:** 405 means the method is known but not supported there.

### 121. Which answer is correct?

Which status indicates a rate limit was exceeded?

- A. 429 Too Many Requests
- B. 408 Request Timeout
- C. 409 Conflict
- D. 503 Service Unavailable

**Answer:** A. 429 Too Many Requests

**Why:** 429 communicates excessive request frequency.

### 122. A student is reviewing this concept. Which choice should they select?

Which status indicates a rate limit was exceeded?

- A. 408 Request Timeout
- B. 429 Too Many Requests
- C. 409 Conflict
- D. 503 Service Unavailable

**Answer:** B. 429 Too Many Requests

**Why:** 429 communicates excessive request frequency.

### 123. Which statement best completes the idea?

Which status indicates a rate limit was exceeded?

- A. 429 Too Many Requests
- B. 408 Request Timeout
- C. 409 Conflict
- D. 503 Service Unavailable

**Answer:** A. 429 Too Many Requests

**Why:** 429 communicates excessive request frequency.

### 124. On the exam, which option is the best answer?

Which status indicates a rate limit was exceeded?

- A. 408 Request Timeout
- B. 409 Conflict
- C. 503 Service Unavailable
- D. 429 Too Many Requests

**Answer:** D. 429 Too Many Requests

**Why:** 429 communicates excessive request frequency.

### 125. Which choice accurately describes the behavior?

Which status indicates a rate limit was exceeded?

- A. 503 Service Unavailable
- B. 429 Too Many Requests
- C. 409 Conflict
- D. 408 Request Timeout

**Answer:** B. 429 Too Many Requests

**Why:** 429 communicates excessive request frequency.

## SQL and relational databases

### 126. Which answer is correct?

In standard SQL, which declared constraint designates the unique identifier for each row?

- A. A view
- B. An index only
- C. A primary key
- D. A nullable column

**Answer:** C. A primary key

**Why:** Standard SQL requires each primary-key column to be non-NULL. SQLite has a legacy exception in ordinary rowid tables for primary-key columns without an explicit NOT NULL constraint. INTEGER PRIMARY KEY, STRICT tables, and WITHOUT ROWID tables enforce non-NULL stored keys.

### 127. A student is reviewing this concept. Which choice should they select?

In standard SQL, which declared constraint designates the unique identifier for each row?

- A. A view
- B. A primary key
- C. An index only
- D. A nullable column

**Answer:** B. A primary key

**Why:** Standard SQL requires each primary-key column to be non-NULL. SQLite has a legacy exception in ordinary rowid tables for primary-key columns without an explicit NOT NULL constraint. INTEGER PRIMARY KEY, STRICT tables, and WITHOUT ROWID tables enforce non-NULL stored keys.

### 128. Which statement best completes the idea?

In standard SQL, which declared constraint designates the unique identifier for each row?

- A. A view
- B. A nullable column
- C. An index only
- D. A primary key

**Answer:** D. A primary key

**Why:** Standard SQL requires each primary-key column to be non-NULL. SQLite has a legacy exception in ordinary rowid tables for primary-key columns without an explicit NOT NULL constraint. INTEGER PRIMARY KEY, STRICT tables, and WITHOUT ROWID tables enforce non-NULL stored keys.

### 129. On the exam, which option is the best answer?

In standard SQL, which declared constraint designates the unique identifier for each row?

- A. A nullable column
- B. An index only
- C. A view
- D. A primary key

**Answer:** D. A primary key

**Why:** Standard SQL requires each primary-key column to be non-NULL. SQLite has a legacy exception in ordinary rowid tables for primary-key columns without an explicit NOT NULL constraint. INTEGER PRIMARY KEY, STRICT tables, and WITHOUT ROWID tables enforce non-NULL stored keys.

### 130. Which choice accurately describes the behavior?

In standard SQL, which declared constraint designates the unique identifier for each row?

- A. A view
- B. A nullable column
- C. A primary key
- D. An index only

**Answer:** C. A primary key

**Why:** Standard SQL requires each primary-key column to be non-NULL. SQLite has a legacy exception in ordinary rowid tables for primary-key columns without an explicit NOT NULL constraint. INTEGER PRIMARY KEY, STRICT tables, and WITHOUT ROWID tables enforce non-NULL stored keys.

### 131. Which answer is correct?

Can a primary key span multiple columns?

- A. Only in SQLite
- B. Yes, it can be composite
- C. No, never
- D. Only if all columns are text

**Answer:** B. Yes, it can be composite

**Why:** A primary key may contain multiple columns.

### 132. A student is reviewing this concept. Which choice should they select?

Can a primary key span multiple columns?

- A. Only if all columns are text
- B. No, never
- C. Only in SQLite
- D. Yes, it can be composite

**Answer:** D. Yes, it can be composite

**Why:** A primary key may contain multiple columns.

### 133. Which statement best completes the idea?

Can a primary key span multiple columns?

- A. Only in SQLite
- B. No, never
- C. Yes, it can be composite
- D. Only if all columns are text

**Answer:** C. Yes, it can be composite

**Why:** A primary key may contain multiple columns.

### 134. On the exam, which option is the best answer?

Can a primary key span multiple columns?

- A. No, never
- B. Yes, it can be composite
- C. Only in SQLite
- D. Only if all columns are text

**Answer:** B. Yes, it can be composite

**Why:** A primary key may contain multiple columns.

### 135. Which choice accurately describes the behavior?

Can a primary key span multiple columns?

- A. No, never
- B. Yes, it can be composite
- C. Only in SQLite
- D. Only if all columns are text

**Answer:** B. Yes, it can be composite

**Why:** A primary key may contain multiple columns.

### 136. Which answer is correct?

What does a foreign key constrain?

- A. Every value to be non-null
- B. Values that reference an eligible key
- C. Column names to be unique
- D. Rows to be sorted

**Answer:** B. Values that reference an eligible key

**Why:** An enforced foreign key requires a matching parent key for a non-NULL child key. In SQLite, applications should enable foreign-key enforcement on each connection.

### 137. A student is reviewing this concept. Which choice should they select?

What does a foreign key constrain?

- A. Rows to be sorted
- B. Values that reference an eligible key
- C. Every value to be non-null
- D. Column names to be unique

**Answer:** B. Values that reference an eligible key

**Why:** An enforced foreign key requires a matching parent key for a non-NULL child key. In SQLite, applications should enable foreign-key enforcement on each connection.

### 138. Which statement best completes the idea?

What does a foreign key constrain?

- A. Every value to be non-null
- B. Rows to be sorted
- C. Column names to be unique
- D. Values that reference an eligible key

**Answer:** D. Values that reference an eligible key

**Why:** An enforced foreign key requires a matching parent key for a non-NULL child key. In SQLite, applications should enable foreign-key enforcement on each connection.

### 139. On the exam, which option is the best answer?

What does a foreign key constrain?

- A. Values that reference an eligible key
- B. Column names to be unique
- C. Every value to be non-null
- D. Rows to be sorted

**Answer:** A. Values that reference an eligible key

**Why:** An enforced foreign key requires a matching parent key for a non-NULL child key. In SQLite, applications should enable foreign-key enforcement on each connection.

### 140. Which choice accurately describes the behavior?

What does a foreign key constrain?

- A. Values that reference an eligible key
- B. Column names to be unique
- C. Every value to be non-null
- D. Rows to be sorted

**Answer:** A. Values that reference an eligible key

**Why:** An enforced foreign key requires a matching parent key for a non-NULL child key. In SQLite, applications should enable foreign-key enforcement on each connection.

### 141. Which answer is correct?

Which statement reads data?

- A. INSERT
- B. DELETE
- C. SELECT
- D. UPDATE

**Answer:** C. SELECT

**Why:** SELECT retrieves rows or expressions.

### 142. A student is reviewing this concept. Which choice should they select?

Which statement reads data?

- A. DELETE
- B. INSERT
- C. UPDATE
- D. SELECT

**Answer:** D. SELECT

**Why:** SELECT retrieves rows or expressions.

### 143. Which statement best completes the idea?

Which statement reads data?

- A. INSERT
- B. DELETE
- C. UPDATE
- D. SELECT

**Answer:** D. SELECT

**Why:** SELECT retrieves rows or expressions.

### 144. On the exam, which option is the best answer?

Which statement reads data?

- A. INSERT
- B. UPDATE
- C. DELETE
- D. SELECT

**Answer:** D. SELECT

**Why:** SELECT retrieves rows or expressions.

### 145. Which choice accurately describes the behavior?

Which statement reads data?

- A. SELECT
- B. UPDATE
- C. DELETE
- D. INSERT

**Answer:** A. SELECT

**Why:** SELECT retrieves rows or expressions.

### 146. Which answer is correct?

Which statement adds rows?

- A. DROP
- B. SELECT
- C. INSERT
- D. ALTER

**Answer:** C. INSERT

**Why:** INSERT adds rows to a table.

### 147. A student is reviewing this concept. Which choice should they select?

Which statement adds rows?

- A. INSERT
- B. SELECT
- C. ALTER
- D. DROP

**Answer:** A. INSERT

**Why:** INSERT adds rows to a table.

### 148. Which statement best completes the idea?

Which statement adds rows?

- A. INSERT
- B. SELECT
- C. DROP
- D. ALTER

**Answer:** A. INSERT

**Why:** INSERT adds rows to a table.

### 149. On the exam, which option is the best answer?

Which statement adds rows?

- A. INSERT
- B. SELECT
- C. DROP
- D. ALTER

**Answer:** A. INSERT

**Why:** INSERT adds rows to a table.

### 150. Which choice accurately describes the behavior?

Which statement adds rows?

- A. SELECT
- B. INSERT
- C. DROP
- D. ALTER

**Answer:** B. INSERT

**Why:** INSERT adds rows to a table.

### 151. Which answer is correct?

Which statement changes existing rows?

- A. CREATE
- B. UPDATE
- C. INSERT
- D. GRANT

**Answer:** B. UPDATE

**Why:** UPDATE modifies rows matching its conditions.

### 152. A student is reviewing this concept. Which choice should they select?

Which statement changes existing rows?

- A. CREATE
- B. GRANT
- C. UPDATE
- D. INSERT

**Answer:** C. UPDATE

**Why:** UPDATE modifies rows matching its conditions.

### 153. Which statement best completes the idea?

Which statement changes existing rows?

- A. INSERT
- B. GRANT
- C. CREATE
- D. UPDATE

**Answer:** D. UPDATE

**Why:** UPDATE modifies rows matching its conditions.

### 154. On the exam, which option is the best answer?

Which statement changes existing rows?

- A. INSERT
- B. GRANT
- C. UPDATE
- D. CREATE

**Answer:** C. UPDATE

**Why:** UPDATE modifies rows matching its conditions.

### 155. Which choice accurately describes the behavior?

Which statement changes existing rows?

- A. CREATE
- B. UPDATE
- C. INSERT
- D. GRANT

**Answer:** B. UPDATE

**Why:** UPDATE modifies rows matching its conditions.

### 156. Which answer is correct?

What happens to a table definition after DELETE?

- A. The database is committed automatically
- B. The table remains
- C. The table is dropped
- D. The columns are removed

**Answer:** B. The table remains

**Why:** DELETE removes rows, not the table definition.

### 157. A student is reviewing this concept. Which choice should they select?

What happens to a table definition after DELETE?

- A. The database is committed automatically
- B. The columns are removed
- C. The table remains
- D. The table is dropped

**Answer:** C. The table remains

**Why:** DELETE removes rows, not the table definition.

### 158. Which statement best completes the idea?

What happens to a table definition after DELETE?

- A. The columns are removed
- B. The database is committed automatically
- C. The table is dropped
- D. The table remains

**Answer:** D. The table remains

**Why:** DELETE removes rows, not the table definition.

### 159. On the exam, which option is the best answer?

What happens to a table definition after DELETE?

- A. The columns are removed
- B. The table remains
- C. The table is dropped
- D. The database is committed automatically

**Answer:** B. The table remains

**Why:** DELETE removes rows, not the table definition.

### 160. Which choice accurately describes the behavior?

What happens to a table definition after DELETE?

- A. The table remains
- B. The columns are removed
- C. The database is committed automatically
- D. The table is dropped

**Answer:** A. The table remains

**Why:** DELETE removes rows, not the table definition.

### 161. Which answer is correct?

Which command changes table structure?

- A. UPDATE TABLE
- B. ALTER TABLE
- C. CHANGE ROW
- D. MODIFY DATABASE

**Answer:** B. ALTER TABLE

**Why:** ALTER TABLE changes a table definition.

### 162. A student is reviewing this concept. Which choice should they select?

Which command changes table structure?

- A. CHANGE ROW
- B. UPDATE TABLE
- C. MODIFY DATABASE
- D. ALTER TABLE

**Answer:** D. ALTER TABLE

**Why:** ALTER TABLE changes a table definition.

### 163. Which statement best completes the idea?

Which command changes table structure?

- A. MODIFY DATABASE
- B. CHANGE ROW
- C. ALTER TABLE
- D. UPDATE TABLE

**Answer:** C. ALTER TABLE

**Why:** ALTER TABLE changes a table definition.

### 164. On the exam, which option is the best answer?

Which command changes table structure?

- A. CHANGE ROW
- B. UPDATE TABLE
- C. MODIFY DATABASE
- D. ALTER TABLE

**Answer:** D. ALTER TABLE

**Why:** ALTER TABLE changes a table definition.

### 165. Which choice accurately describes the behavior?

Which command changes table structure?

- A. MODIFY DATABASE
- B. CHANGE ROW
- C. UPDATE TABLE
- D. ALTER TABLE

**Answer:** D. ALTER TABLE

**Why:** ALTER TABLE changes a table definition.

### 166. Which answer is correct?

What is the danger of UPDATE without WHERE?

- A. It only updates the first row
- B. It drops the table
- C. It always fails
- D. It can affect every row

**Answer:** D. It can affect every row

**Why:** Without a filter, all rows are candidates.

### 167. A student is reviewing this concept. Which choice should they select?

What is the danger of UPDATE without WHERE?

- A. It can affect every row
- B. It always fails
- C. It drops the table
- D. It only updates the first row

**Answer:** A. It can affect every row

**Why:** Without a filter, all rows are candidates.

### 168. Which statement best completes the idea?

What is the danger of UPDATE without WHERE?

- A. It always fails
- B. It drops the table
- C. It only updates the first row
- D. It can affect every row

**Answer:** D. It can affect every row

**Why:** Without a filter, all rows are candidates.

### 169. On the exam, which option is the best answer?

What is the danger of UPDATE without WHERE?

- A. It only updates the first row
- B. It always fails
- C. It can affect every row
- D. It drops the table

**Answer:** C. It can affect every row

**Why:** Without a filter, all rows are candidates.

### 170. Which choice accurately describes the behavior?

What is the danger of UPDATE without WHERE?

- A. It only updates the first row
- B. It always fails
- C. It can affect every row
- D. It drops the table

**Answer:** C. It can affect every row

**Why:** Without a filter, all rows are candidates.

### 171. Which answer is correct?

What is the danger of DELETE without WHERE?

- A. It can remove every row
- B. It affects no rows
- C. It removes only the schema
- D. It changes only indexes

**Answer:** A. It can remove every row

**Why:** DELETE without WHERE targets all rows.

### 172. A student is reviewing this concept. Which choice should they select?

What is the danger of DELETE without WHERE?

- A. It can remove every row
- B. It changes only indexes
- C. It affects no rows
- D. It removes only the schema

**Answer:** A. It can remove every row

**Why:** DELETE without WHERE targets all rows.

### 173. Which statement best completes the idea?

What is the danger of DELETE without WHERE?

- A. It changes only indexes
- B. It can remove every row
- C. It removes only the schema
- D. It affects no rows

**Answer:** B. It can remove every row

**Why:** DELETE without WHERE targets all rows.

### 174. On the exam, which option is the best answer?

What is the danger of DELETE without WHERE?

- A. It removes only the schema
- B. It can remove every row
- C. It affects no rows
- D. It changes only indexes

**Answer:** B. It can remove every row

**Why:** DELETE without WHERE targets all rows.

### 175. Which choice accurately describes the behavior?

What is the danger of DELETE without WHERE?

- A. It changes only indexes
- B. It can remove every row
- C. It affects no rows
- D. It removes only the schema

**Answer:** B. It can remove every row

**Why:** DELETE without WHERE targets all rows.

### 176. Which answer is correct?

Which clause filters input rows before grouping?

- A. DISTINCT
- B. HAVING
- C. ORDER BY
- D. WHERE

**Answer:** D. WHERE

**Why:** WHERE filters rows before grouping and aggregation.

### 177. A student is reviewing this concept. Which choice should they select?

Which clause filters input rows before grouping?

- A. ORDER BY
- B. HAVING
- C. WHERE
- D. DISTINCT

**Answer:** C. WHERE

**Why:** WHERE filters rows before grouping and aggregation.

### 178. Which statement best completes the idea?

Which clause filters input rows before grouping?

- A. ORDER BY
- B. WHERE
- C. DISTINCT
- D. HAVING

**Answer:** B. WHERE

**Why:** WHERE filters rows before grouping and aggregation.

### 179. On the exam, which option is the best answer?

Which clause filters input rows before grouping?

- A. HAVING
- B. WHERE
- C. DISTINCT
- D. ORDER BY

**Answer:** B. WHERE

**Why:** WHERE filters rows before grouping and aggregation.

### 180. Which choice accurately describes the behavior?

Which clause filters input rows before grouping?

- A. ORDER BY
- B. HAVING
- C. DISTINCT
- D. WHERE

**Answer:** D. WHERE

**Why:** WHERE filters rows before grouping and aggregation.

### 181. Which answer is correct?

Which clause filters groups after aggregation?

- A. HAVING
- B. ORDER BY
- C. WHERE
- D. LIMIT

**Answer:** A. HAVING

**Why:** HAVING applies conditions to groups.

### 182. A student is reviewing this concept. Which choice should they select?

Which clause filters groups after aggregation?

- A. ORDER BY
- B. HAVING
- C. WHERE
- D. LIMIT

**Answer:** B. HAVING

**Why:** HAVING applies conditions to groups.

### 183. Which statement best completes the idea?

Which clause filters groups after aggregation?

- A. ORDER BY
- B. HAVING
- C. WHERE
- D. LIMIT

**Answer:** B. HAVING

**Why:** HAVING applies conditions to groups.

### 184. On the exam, which option is the best answer?

Which clause filters groups after aggregation?

- A. HAVING
- B. ORDER BY
- C. WHERE
- D. LIMIT

**Answer:** A. HAVING

**Why:** HAVING applies conditions to groups.

### 185. Which choice accurately describes the behavior?

Which clause filters groups after aggregation?

- A. HAVING
- B. LIMIT
- C. ORDER BY
- D. WHERE

**Answer:** A. HAVING

**Why:** HAVING applies conditions to groups.

### 186. Which answer is correct?

Which clause sorts final results?

- A. ORDER BY
- B. JOIN
- C. GROUP BY
- D. WHERE

**Answer:** A. ORDER BY

**Why:** ORDER BY controls result ordering.

### 187. A student is reviewing this concept. Which choice should they select?

Which clause sorts final results?

- A. GROUP BY
- B. ORDER BY
- C. JOIN
- D. WHERE

**Answer:** B. ORDER BY

**Why:** ORDER BY controls result ordering.

### 188. Which statement best completes the idea?

Which clause sorts final results?

- A. WHERE
- B. JOIN
- C. ORDER BY
- D. GROUP BY

**Answer:** C. ORDER BY

**Why:** ORDER BY controls result ordering.

### 189. On the exam, which option is the best answer?

Which clause sorts final results?

- A. ORDER BY
- B. GROUP BY
- C. JOIN
- D. WHERE

**Answer:** A. ORDER BY

**Why:** ORDER BY controls result ordering.

### 190. Which choice accurately describes the behavior?

Which clause sorts final results?

- A. GROUP BY
- B. ORDER BY
- C. JOIN
- D. WHERE

**Answer:** B. ORDER BY

**Why:** ORDER BY controls result ordering.

### 191. Which answer is correct?

Is row order guaranteed without ORDER BY?

- A. Only in SQLite
- B. Yes, always
- C. No
- D. Only for primary keys

**Answer:** C. No

**Why:** A query without ORDER BY has no guaranteed order.

### 192. A student is reviewing this concept. Which choice should they select?

Is row order guaranteed without ORDER BY?

- A. No
- B. Yes, always
- C. Only for primary keys
- D. Only in SQLite

**Answer:** A. No

**Why:** A query without ORDER BY has no guaranteed order.

### 193. Which statement best completes the idea?

Is row order guaranteed without ORDER BY?

- A. Only for primary keys
- B. Only in SQLite
- C. Yes, always
- D. No

**Answer:** D. No

**Why:** A query without ORDER BY has no guaranteed order.

### 194. On the exam, which option is the best answer?

Is row order guaranteed without ORDER BY?

- A. Yes, always
- B. Only for primary keys
- C. Only in SQLite
- D. No

**Answer:** D. No

**Why:** A query without ORDER BY has no guaranteed order.

### 195. Which choice accurately describes the behavior?

Is row order guaranteed without ORDER BY?

- A. Yes, always
- B. Only in SQLite
- C. Only for primary keys
- D. No

**Answer:** D. No

**Why:** A query without ORDER BY has no guaranteed order.

### 196. Which answer is correct?

What does INNER JOIN return?

- A. Every left row
- B. A Cartesian product only
- C. Matching row combinations
- D. Only unmatched rows

**Answer:** C. Matching row combinations

**Why:** INNER JOIN keeps rows with matching join conditions.

### 197. A student is reviewing this concept. Which choice should they select?

What does INNER JOIN return?

- A. Every left row
- B. A Cartesian product only
- C. Matching row combinations
- D. Only unmatched rows

**Answer:** C. Matching row combinations

**Why:** INNER JOIN keeps rows with matching join conditions.

### 198. Which statement best completes the idea?

What does INNER JOIN return?

- A. Only unmatched rows
- B. A Cartesian product only
- C. Every left row
- D. Matching row combinations

**Answer:** D. Matching row combinations

**Why:** INNER JOIN keeps rows with matching join conditions.

### 199. On the exam, which option is the best answer?

What does INNER JOIN return?

- A. Every left row
- B. Matching row combinations
- C. Only unmatched rows
- D. A Cartesian product only

**Answer:** B. Matching row combinations

**Why:** INNER JOIN keeps rows with matching join conditions.

### 200. Which choice accurately describes the behavior?

What does INNER JOIN return?

- A. A Cartesian product only
- B. Matching row combinations
- C. Every left row
- D. Only unmatched rows

**Answer:** B. Matching row combinations

**Why:** INNER JOIN keeps rows with matching join conditions.

### 201. Which answer is correct?

What does LEFT JOIN preserve?

- A. Every row from the right table only
- B. Only matched rows
- C. No NULL values
- D. Every row from the left table

**Answer:** D. Every row from the left table

**Why:** Unmatched right-side columns become NULL.

### 202. A student is reviewing this concept. Which choice should they select?

What does LEFT JOIN preserve?

- A. Only matched rows
- B. No NULL values
- C. Every row from the right table only
- D. Every row from the left table

**Answer:** D. Every row from the left table

**Why:** Unmatched right-side columns become NULL.

### 203. Which statement best completes the idea?

What does LEFT JOIN preserve?

- A. Every row from the left table
- B. No NULL values
- C. Only matched rows
- D. Every row from the right table only

**Answer:** A. Every row from the left table

**Why:** Unmatched right-side columns become NULL.

### 204. On the exam, which option is the best answer?

What does LEFT JOIN preserve?

- A. Every row from the left table
- B. Every row from the right table only
- C. Only matched rows
- D. No NULL values

**Answer:** A. Every row from the left table

**Why:** Unmatched right-side columns become NULL.

### 205. Which choice accurately describes the behavior?

What does LEFT JOIN preserve?

- A. Every row from the left table
- B. Every row from the right table only
- C. Only matched rows
- D. No NULL values

**Answer:** A. Every row from the left table

**Why:** Unmatched right-side columns become NULL.

### 206. Which answer is correct?

What does COUNT(*) count?

- A. Only non-null values of one column
- B. Input rows, including rows with NULL column values
- C. Only distinct rows
- D. Only primary keys

**Answer:** B. Input rows, including rows with NULL column values

**Why:** COUNT(*) counts rows.

### 207. A student is reviewing this concept. Which choice should they select?

What does COUNT(*) count?

- A. Only non-null values of one column
- B. Only distinct rows
- C. Input rows, including rows with NULL column values
- D. Only primary keys

**Answer:** C. Input rows, including rows with NULL column values

**Why:** COUNT(*) counts rows.

### 208. Which statement best completes the idea?

What does COUNT(*) count?

- A. Only primary keys
- B. Input rows, including rows with NULL column values
- C. Only distinct rows
- D. Only non-null values of one column

**Answer:** B. Input rows, including rows with NULL column values

**Why:** COUNT(*) counts rows.

### 209. On the exam, which option is the best answer?

What does COUNT(*) count?

- A. Input rows, including rows with NULL column values
- B. Only distinct rows
- C. Only non-null values of one column
- D. Only primary keys

**Answer:** A. Input rows, including rows with NULL column values

**Why:** COUNT(*) counts rows.

### 210. Which choice accurately describes the behavior?

What does COUNT(*) count?

- A. Only non-null values of one column
- B. Only primary keys
- C. Only distinct rows
- D. Input rows, including rows with NULL column values

**Answer:** D. Input rows, including rows with NULL column values

**Why:** COUNT(*) counts rows.

### 211. Which answer is correct?

What does COUNT(column) ignore?

- A. Rows with false
- B. Rows where that column is NULL
- C. All duplicate rows
- D. Rows with zero

**Answer:** B. Rows where that column is NULL

**Why:** COUNT(column) counts non-NULL values.

### 212. A student is reviewing this concept. Which choice should they select?

What does COUNT(column) ignore?

- A. Rows where that column is NULL
- B. All duplicate rows
- C. Rows with false
- D. Rows with zero

**Answer:** A. Rows where that column is NULL

**Why:** COUNT(column) counts non-NULL values.

### 213. Which statement best completes the idea?

What does COUNT(column) ignore?

- A. Rows with false
- B. Rows with zero
- C. Rows where that column is NULL
- D. All duplicate rows

**Answer:** C. Rows where that column is NULL

**Why:** COUNT(column) counts non-NULL values.

### 214. On the exam, which option is the best answer?

What does COUNT(column) ignore?

- A. Rows where that column is NULL
- B. Rows with false
- C. Rows with zero
- D. All duplicate rows

**Answer:** A. Rows where that column is NULL

**Why:** COUNT(column) counts non-NULL values.

### 215. Which choice accurately describes the behavior?

What does COUNT(column) ignore?

- A. Rows where that column is NULL
- B. Rows with zero
- C. All duplicate rows
- D. Rows with false

**Answer:** A. Rows where that column is NULL

**Why:** COUNT(column) counts non-NULL values.

### 216. Which answer is correct?

How should SQL NULL be tested?

- A. IS NULL or IS NOT NULL
- B. = NULL
- C. NULL()
- D. == NULL

**Answer:** A. IS NULL or IS NOT NULL

**Why:** NULL uses three-valued logic; equality is not the test.

### 217. A student is reviewing this concept. Which choice should they select?

How should SQL NULL be tested?

- A. IS NULL or IS NOT NULL
- B. NULL()
- C. == NULL
- D. = NULL

**Answer:** A. IS NULL or IS NOT NULL

**Why:** NULL uses three-valued logic; equality is not the test.

### 218. Which statement best completes the idea?

How should SQL NULL be tested?

- A. NULL()
- B. == NULL
- C. = NULL
- D. IS NULL or IS NOT NULL

**Answer:** D. IS NULL or IS NOT NULL

**Why:** NULL uses three-valued logic; equality is not the test.

### 219. On the exam, which option is the best answer?

How should SQL NULL be tested?

- A. == NULL
- B. = NULL
- C. IS NULL or IS NOT NULL
- D. NULL()

**Answer:** C. IS NULL or IS NOT NULL

**Why:** NULL uses three-valued logic; equality is not the test.

### 220. Which choice accurately describes the behavior?

How should SQL NULL be tested?

- A. NULL()
- B. = NULL
- C. == NULL
- D. IS NULL or IS NOT NULL

**Answer:** D. IS NULL or IS NOT NULL

**Why:** NULL uses three-valued logic; equality is not the test.

### 221. Which answer is correct?

What does % mean in a LIKE pattern?

- A. Exactly one character
- B. A numeric wildcard only
- C. A literal percent always
- D. Zero or more characters

**Answer:** D. Zero or more characters

**Why:** % is the multi-character wildcard.

### 222. A student is reviewing this concept. Which choice should they select?

What does % mean in a LIKE pattern?

- A. A literal percent always
- B. Exactly one character
- C. Zero or more characters
- D. A numeric wildcard only

**Answer:** C. Zero or more characters

**Why:** % is the multi-character wildcard.

### 223. Which statement best completes the idea?

What does % mean in a LIKE pattern?

- A. A literal percent always
- B. A numeric wildcard only
- C. Zero or more characters
- D. Exactly one character

**Answer:** C. Zero or more characters

**Why:** % is the multi-character wildcard.

### 224. On the exam, which option is the best answer?

What does % mean in a LIKE pattern?

- A. A literal percent always
- B. Zero or more characters
- C. Exactly one character
- D. A numeric wildcard only

**Answer:** B. Zero or more characters

**Why:** % is the multi-character wildcard.

### 225. Which choice accurately describes the behavior?

What does % mean in a LIKE pattern?

- A. Exactly one character
- B. A literal percent always
- C. Zero or more characters
- D. A numeric wildcard only

**Answer:** C. Zero or more characters

**Why:** % is the multi-character wildcard.

### 226. Which answer is correct?

What does _ mean in a LIKE pattern?

- A. Exactly one character
- B. Zero or more characters
- C. A digit only
- D. A space only

**Answer:** A. Exactly one character

**Why:** _ matches one character.

### 227. A student is reviewing this concept. Which choice should they select?

What does _ mean in a LIKE pattern?

- A. A digit only
- B. Exactly one character
- C. Zero or more characters
- D. A space only

**Answer:** B. Exactly one character

**Why:** _ matches one character.

### 228. Which statement best completes the idea?

What does _ mean in a LIKE pattern?

- A. A space only
- B. A digit only
- C. Zero or more characters
- D. Exactly one character

**Answer:** D. Exactly one character

**Why:** _ matches one character.

### 229. On the exam, which option is the best answer?

What does _ mean in a LIKE pattern?

- A. A digit only
- B. Zero or more characters
- C. Exactly one character
- D. A space only

**Answer:** C. Exactly one character

**Why:** _ matches one character.

### 230. Which choice accurately describes the behavior?

What does _ mean in a LIKE pattern?

- A. A digit only
- B. Exactly one character
- C. Zero or more characters
- D. A space only

**Answer:** B. Exactly one character

**Why:** _ matches one character.

### 231. Which answer is correct?

Are BETWEEN endpoints included?

- A. Only the lower endpoint
- B. Only the upper endpoint
- C. Yes, both endpoints are included
- D. No endpoints

**Answer:** C. Yes, both endpoints are included

**Why:** BETWEEN is inclusive.

### 232. A student is reviewing this concept. Which choice should they select?

Are BETWEEN endpoints included?

- A. Only the lower endpoint
- B. Yes, both endpoints are included
- C. No endpoints
- D. Only the upper endpoint

**Answer:** B. Yes, both endpoints are included

**Why:** BETWEEN is inclusive.

### 233. Which statement best completes the idea?

Are BETWEEN endpoints included?

- A. Only the lower endpoint
- B. No endpoints
- C. Yes, both endpoints are included
- D. Only the upper endpoint

**Answer:** C. Yes, both endpoints are included

**Why:** BETWEEN is inclusive.

### 234. On the exam, which option is the best answer?

Are BETWEEN endpoints included?

- A. Only the upper endpoint
- B. Yes, both endpoints are included
- C. No endpoints
- D. Only the lower endpoint

**Answer:** B. Yes, both endpoints are included

**Why:** BETWEEN is inclusive.

### 235. Which choice accurately describes the behavior?

Are BETWEEN endpoints included?

- A. Only the lower endpoint
- B. Yes, both endpoints are included
- C. Only the upper endpoint
- D. No endpoints

**Answer:** B. Yes, both endpoints are included

**Why:** BETWEEN is inclusive.

### 236. Which answer is correct?

What does UNION do by default?

- A. Sorts every column
- B. Combines compatible results and removes duplicates
- C. Keeps all duplicates
- D. Joins unrelated tables

**Answer:** B. Combines compatible results and removes duplicates

**Why:** UNION removes duplicate result rows.

### 237. A student is reviewing this concept. Which choice should they select?

What does UNION do by default?

- A. Combines compatible results and removes duplicates
- B. Joins unrelated tables
- C. Keeps all duplicates
- D. Sorts every column

**Answer:** A. Combines compatible results and removes duplicates

**Why:** UNION removes duplicate result rows.

### 238. Which statement best completes the idea?

What does UNION do by default?

- A. Keeps all duplicates
- B. Combines compatible results and removes duplicates
- C. Joins unrelated tables
- D. Sorts every column

**Answer:** B. Combines compatible results and removes duplicates

**Why:** UNION removes duplicate result rows.

### 239. On the exam, which option is the best answer?

What does UNION do by default?

- A. Sorts every column
- B. Joins unrelated tables
- C. Combines compatible results and removes duplicates
- D. Keeps all duplicates

**Answer:** C. Combines compatible results and removes duplicates

**Why:** UNION removes duplicate result rows.

### 240. Which choice accurately describes the behavior?

What does UNION do by default?

- A. Combines compatible results and removes duplicates
- B. Joins unrelated tables
- C. Sorts every column
- D. Keeps all duplicates

**Answer:** A. Combines compatible results and removes duplicates

**Why:** UNION removes duplicate result rows.

### 241. Which answer is correct?

What does UNION ALL do?

- A. Removes duplicates
- B. Creates a table
- C. Requires one column only
- D. Combines compatible results while retaining duplicates

**Answer:** D. Combines compatible results while retaining duplicates

**Why:** UNION ALL preserves duplicates.

### 242. A student is reviewing this concept. Which choice should they select?

What does UNION ALL do?

- A. Combines compatible results while retaining duplicates
- B. Requires one column only
- C. Removes duplicates
- D. Creates a table

**Answer:** A. Combines compatible results while retaining duplicates

**Why:** UNION ALL preserves duplicates.

### 243. Which statement best completes the idea?

What does UNION ALL do?

- A. Combines compatible results while retaining duplicates
- B. Removes duplicates
- C. Requires one column only
- D. Creates a table

**Answer:** A. Combines compatible results while retaining duplicates

**Why:** UNION ALL preserves duplicates.

### 244. On the exam, which option is the best answer?

What does UNION ALL do?

- A. Removes duplicates
- B. Combines compatible results while retaining duplicates
- C. Requires one column only
- D. Creates a table

**Answer:** B. Combines compatible results while retaining duplicates

**Why:** UNION ALL preserves duplicates.

### 245. Which choice accurately describes the behavior?

What does UNION ALL do?

- A. Requires one column only
- B. Combines compatible results while retaining duplicates
- C. Removes duplicates
- D. Creates a table

**Answer:** B. Combines compatible results while retaining duplicates

**Why:** UNION ALL preserves duplicates.

### 246. Which answer is correct?

What does ROLLBACK do?

- A. Cancels uncommitted changes
- B. Drops indexes
- C. Creates a savepoint automatically
- D. Undoes committed history forever

**Answer:** A. Cancels uncommitted changes

**Why:** ROLLBACK cannot undo already committed changes.

### 247. A student is reviewing this concept. Which choice should they select?

What does ROLLBACK do?

- A. Creates a savepoint automatically
- B. Drops indexes
- C. Undoes committed history forever
- D. Cancels uncommitted changes

**Answer:** D. Cancels uncommitted changes

**Why:** ROLLBACK cannot undo already committed changes.

### 248. Which statement best completes the idea?

What does ROLLBACK do?

- A. Undoes committed history forever
- B. Creates a savepoint automatically
- C. Drops indexes
- D. Cancels uncommitted changes

**Answer:** D. Cancels uncommitted changes

**Why:** ROLLBACK cannot undo already committed changes.

### 249. On the exam, which option is the best answer?

What does ROLLBACK do?

- A. Cancels uncommitted changes
- B. Undoes committed history forever
- C. Drops indexes
- D. Creates a savepoint automatically

**Answer:** A. Cancels uncommitted changes

**Why:** ROLLBACK cannot undo already committed changes.

### 250. Which choice accurately describes the behavior?

What does ROLLBACK do?

- A. Cancels uncommitted changes
- B. Drops indexes
- C. Undoes committed history forever
- D. Creates a savepoint automatically

**Answer:** A. Cancels uncommitted changes

**Why:** ROLLBACK cannot undo already committed changes.

## FastAPI, SQLModel, and SQLite

### 251. Which answer is correct?

How is a FastAPI application commonly created?

- A. create_fastapi(app)
- B. app = FastAPI()
- C. FastAPI.start(app)
- D. app = API()

**Answer:** B. app = FastAPI()

**Why:** FastAPI() creates the application object.

### 252. A student is reviewing this concept. Which choice should they select?

How is a FastAPI application commonly created?

- A. app = FastAPI()
- B. FastAPI.start(app)
- C. create_fastapi(app)
- D. app = API()

**Answer:** A. app = FastAPI()

**Why:** FastAPI() creates the application object.

### 253. Which statement best completes the idea?

How is a FastAPI application commonly created?

- A. app = API()
- B. FastAPI.start(app)
- C. create_fastapi(app)
- D. app = FastAPI()

**Answer:** D. app = FastAPI()

**Why:** FastAPI() creates the application object.

### 254. On the exam, which option is the best answer?

How is a FastAPI application commonly created?

- A. app = FastAPI()
- B. create_fastapi(app)
- C. app = API()
- D. FastAPI.start(app)

**Answer:** A. app = FastAPI()

**Why:** FastAPI() creates the application object.

### 255. Which choice accurately describes the behavior?

How is a FastAPI application commonly created?

- A. app = FastAPI()
- B. create_fastapi(app)
- C. FastAPI.start(app)
- D. app = API()

**Answer:** A. app = FastAPI()

**Why:** FastAPI() creates the application object.

### 256. Which answer is correct?

Which decorator registers a GET route?

- A. @app.route_get
- B. @app.get("/items/")
- C. @app.fetch
- D. @get.app

**Answer:** B. @app.get("/items/")

**Why:** Path-operation decorators register handlers.

### 257. A student is reviewing this concept. Which choice should they select?

Which decorator registers a GET route?

- A. @get.app
- B. @app.route_get
- C. @app.fetch
- D. @app.get("/items/")

**Answer:** D. @app.get("/items/")

**Why:** Path-operation decorators register handlers.

### 258. Which statement best completes the idea?

Which decorator registers a GET route?

- A. @app.fetch
- B. @app.get("/items/")
- C. @app.route_get
- D. @get.app

**Answer:** B. @app.get("/items/")

**Why:** Path-operation decorators register handlers.

### 259. On the exam, which option is the best answer?

Which decorator registers a GET route?

- A. @app.fetch
- B. @app.route_get
- C. @get.app
- D. @app.get("/items/")

**Answer:** D. @app.get("/items/")

**Why:** Path-operation decorators register handlers.

### 260. Which choice accurately describes the behavior?

Which decorator registers a GET route?

- A. @get.app
- B. @app.get("/items/")
- C. @app.fetch
- D. @app.route_get

**Answer:** B. @app.get("/items/")

**Why:** Path-operation decorators register handlers.

### 261. Which answer is correct?

What is FastAPI's default interactive documentation URL?

- A. /docs
- B. /openapi
- C. /swagger
- D. /api/docs-only

**Answer:** A. /docs

**Why:** Swagger UI is served at /docs by default.

### 262. A student is reviewing this concept. Which choice should they select?

What is FastAPI's default interactive documentation URL?

- A. /docs
- B. /swagger
- C. /openapi
- D. /api/docs-only

**Answer:** A. /docs

**Why:** Swagger UI is served at /docs by default.

### 263. Which statement best completes the idea?

What is FastAPI's default interactive documentation URL?

- A. /docs
- B. /swagger
- C. /api/docs-only
- D. /openapi

**Answer:** A. /docs

**Why:** Swagger UI is served at /docs by default.

### 264. On the exam, which option is the best answer?

What is FastAPI's default interactive documentation URL?

- A. /openapi
- B. /api/docs-only
- C. /swagger
- D. /docs

**Answer:** D. /docs

**Why:** Swagger UI is served at /docs by default.

### 265. Which choice accurately describes the behavior?

What is FastAPI's default interactive documentation URL?

- A. /swagger
- B. /openapi
- C. /api/docs-only
- D. /docs

**Answer:** D. /docs

**Why:** Swagger UI is served at /docs by default.

### 266. Which answer is correct?

What is the default ReDoc URL?

- A. /docs/redoc
- B. /api/redoc-only
- C. /redoc
- D. /reference

**Answer:** C. /redoc

**Why:** ReDoc is served at /redoc.

### 267. A student is reviewing this concept. Which choice should they select?

What is the default ReDoc URL?

- A. /api/redoc-only
- B. /redoc
- C. /reference
- D. /docs/redoc

**Answer:** B. /redoc

**Why:** ReDoc is served at /redoc.

### 268. Which statement best completes the idea?

What is the default ReDoc URL?

- A. /redoc
- B. /reference
- C. /docs/redoc
- D. /api/redoc-only

**Answer:** A. /redoc

**Why:** ReDoc is served at /redoc.

### 269. On the exam, which option is the best answer?

What is the default ReDoc URL?

- A. /api/redoc-only
- B. /redoc
- C. /reference
- D. /docs/redoc

**Answer:** B. /redoc

**Why:** ReDoc is served at /redoc.

### 270. Which choice accurately describes the behavior?

What is the default ReDoc URL?

- A. /reference
- B. /docs/redoc
- C. /redoc
- D. /api/redoc-only

**Answer:** C. /redoc

**Why:** ReDoc is served at /redoc.

### 271. Which answer is correct?

Where does a value in /items/{item_id} come from?

- A. A response header
- B. A cookie only
- C. A path parameter
- D. The database schema automatically

**Answer:** C. A path parameter

**Why:** Braced route segments are path parameters.

### 272. A student is reviewing this concept. Which choice should they select?

Where does a value in /items/{item_id} come from?

- A. A response header
- B. The database schema automatically
- C. A path parameter
- D. A cookie only

**Answer:** C. A path parameter

**Why:** Braced route segments are path parameters.

### 273. Which statement best completes the idea?

Where does a value in /items/{item_id} come from?

- A. A cookie only
- B. A path parameter
- C. The database schema automatically
- D. A response header

**Answer:** B. A path parameter

**Why:** Braced route segments are path parameters.

### 274. On the exam, which option is the best answer?

Where does a value in /items/{item_id} come from?

- A. A response header
- B. A path parameter
- C. A cookie only
- D. The database schema automatically

**Answer:** B. A path parameter

**Why:** Braced route segments are path parameters.

### 275. Which choice accurately describes the behavior?

Where does a value in /items/{item_id} come from?

- A. A cookie only
- B. The database schema automatically
- C. A path parameter
- D. A response header

**Answer:** C. A path parameter

**Why:** Braced route segments are path parameters.

### 276. Which answer is correct?

Where do values after ? in a URL normally belong?

- A. Query parameters
- B. Path parameters
- C. Headers only
- D. Response content

**Answer:** A. Query parameters

**Why:** For example, ?skip=10 contains query parameters.

### 277. A student is reviewing this concept. Which choice should they select?

Where do values after ? in a URL normally belong?

- A. Path parameters
- B. Response content
- C. Query parameters
- D. Headers only

**Answer:** C. Query parameters

**Why:** For example, ?skip=10 contains query parameters.

### 278. Which statement best completes the idea?

Where do values after ? in a URL normally belong?

- A. Headers only
- B. Path parameters
- C. Query parameters
- D. Response content

**Answer:** C. Query parameters

**Why:** For example, ?skip=10 contains query parameters.

### 279. On the exam, which option is the best answer?

Where do values after ? in a URL normally belong?

- A. Headers only
- B. Query parameters
- C. Response content
- D. Path parameters

**Answer:** B. Query parameters

**Why:** For example, ?skip=10 contains query parameters.

### 280. Which choice accurately describes the behavior?

Where do values after ? in a URL normally belong?

- A. Query parameters
- B. Headers only
- C. Path parameters
- D. Response content

**Answer:** A. Query parameters

**Why:** For example, ?skip=10 contains query parameters.

### 281. Which answer is correct?

Where is a Pydantic model parameter normally read from?

- A. The request body
- B. The response body
- C. The server log
- D. The URL fragment

**Answer:** A. The request body

**Why:** Model parameters commonly describe JSON request bodies.

### 282. A student is reviewing this concept. Which choice should they select?

Where is a Pydantic model parameter normally read from?

- A. The response body
- B. The request body
- C. The server log
- D. The URL fragment

**Answer:** B. The request body

**Why:** Model parameters commonly describe JSON request bodies.

### 283. Which statement best completes the idea?

Where is a Pydantic model parameter normally read from?

- A. The server log
- B. The response body
- C. The request body
- D. The URL fragment

**Answer:** C. The request body

**Why:** Model parameters commonly describe JSON request bodies.

### 284. On the exam, which option is the best answer?

Where is a Pydantic model parameter normally read from?

- A. The response body
- B. The URL fragment
- C. The server log
- D. The request body

**Answer:** D. The request body

**Why:** Model parameters commonly describe JSON request bodies.

### 285. Which choice accurately describes the behavior?

Where is a Pydantic model parameter normally read from?

- A. The server log
- B. The request body
- C. The URL fragment
- D. The response body

**Answer:** B. The request body

**Why:** Model parameters commonly describe JSON request bodies.

### 286. Which answer is correct?

What helps FastAPI convert and validate request data?

- A. SQL indexes
- B. Type annotations
- C. HTTP redirects
- D. CSS selectors

**Answer:** B. Type annotations

**Why:** Annotations drive parsing and validation.

### 287. A student is reviewing this concept. Which choice should they select?

What helps FastAPI convert and validate request data?

- A. Type annotations
- B. HTTP redirects
- C. CSS selectors
- D. SQL indexes

**Answer:** A. Type annotations

**Why:** Annotations drive parsing and validation.

### 288. Which statement best completes the idea?

What helps FastAPI convert and validate request data?

- A. SQL indexes
- B. Type annotations
- C. HTTP redirects
- D. CSS selectors

**Answer:** B. Type annotations

**Why:** Annotations drive parsing and validation.

### 289. On the exam, which option is the best answer?

What helps FastAPI convert and validate request data?

- A. CSS selectors
- B. HTTP redirects
- C. SQL indexes
- D. Type annotations

**Answer:** D. Type annotations

**Why:** Annotations drive parsing and validation.

### 290. Which choice accurately describes the behavior?

What helps FastAPI convert and validate request data?

- A. SQL indexes
- B. Type annotations
- C. HTTP redirects
- D. CSS selectors

**Answer:** B. Type annotations

**Why:** Annotations drive parsing and validation.

### 291. Which answer is correct?

What happens when a constrained Query(le=100) receives 500?

- A. It is rounded
- B. Validation rejects it
- C. It becomes NULL
- D. It is silently capped at 100

**Answer:** B. Validation rejects it

**Why:** Constraints validate; they do not silently change input.

### 292. A student is reviewing this concept. Which choice should they select?

What happens when a constrained Query(le=100) receives 500?

- A. It is rounded
- B. It becomes NULL
- C. It is silently capped at 100
- D. Validation rejects it

**Answer:** D. Validation rejects it

**Why:** Constraints validate; they do not silently change input.

### 293. Which statement best completes the idea?

What happens when a constrained Query(le=100) receives 500?

- A. It is rounded
- B. It becomes NULL
- C. It is silently capped at 100
- D. Validation rejects it

**Answer:** D. Validation rejects it

**Why:** Constraints validate; they do not silently change input.

### 294. On the exam, which option is the best answer?

What happens when a constrained Query(le=100) receives 500?

- A. Validation rejects it
- B. It is silently capped at 100
- C. It becomes NULL
- D. It is rounded

**Answer:** A. Validation rejects it

**Why:** Constraints validate; they do not silently change input.

### 295. Which choice accurately describes the behavior?

What happens when a constrained Query(le=100) receives 500?

- A. Validation rejects it
- B. It is silently capped at 100
- C. It becomes NULL
- D. It is rounded

**Answer:** A. Validation rejects it

**Why:** Constraints validate; they do not silently change input.

### 296. Which answer is correct?

May a client omit a FastAPI query parameter declared as `limit: int = 10`?

- A. Only when nullable
- B. Yes
- C. No
- D. Only in POST requests

**Answer:** B. Yes

**Why:** A default makes the query parameter optional.

### 297. A student is reviewing this concept. Which choice should they select?

May a client omit a FastAPI query parameter declared as `limit: int = 10`?

- A. No
- B. Only when nullable
- C. Yes
- D. Only in POST requests

**Answer:** C. Yes

**Why:** A default makes the query parameter optional.

### 298. Which statement best completes the idea?

May a client omit a FastAPI query parameter declared as `limit: int = 10`?

- A. No
- B. Only in POST requests
- C. Yes
- D. Only when nullable

**Answer:** C. Yes

**Why:** A default makes the query parameter optional.

### 299. On the exam, which option is the best answer?

May a client omit a FastAPI query parameter declared as `limit: int = 10`?

- A. Only when nullable
- B. Yes
- C. No
- D. Only in POST requests

**Answer:** B. Yes

**Why:** A default makes the query parameter optional.

### 300. Which choice accurately describes the behavior?

May a client omit a FastAPI query parameter declared as `limit: int = 10`?

- A. Only when nullable
- B. Yes
- C. Only in POST requests
- D. No

**Answer:** B. Yes

**Why:** A default makes the query parameter optional.

### 301. Which answer is correct?

May a client omit a FastAPI query parameter declared as `q: str | None = None`?

- A. No, nullable always means required
- B. Only for path values
- C. Only for headers
- D. Yes

**Answer:** D. Yes

**Why:** It has both a nullable type and a default.

### 302. A student is reviewing this concept. Which choice should they select?

May a client omit a FastAPI query parameter declared as `q: str | None = None`?

- A. Only for headers
- B. No, nullable always means required
- C. Only for path values
- D. Yes

**Answer:** D. Yes

**Why:** It has both a nullable type and a default.

### 303. Which statement best completes the idea?

May a client omit a FastAPI query parameter declared as `q: str | None = None`?

- A. No, nullable always means required
- B. Yes
- C. Only for headers
- D. Only for path values

**Answer:** B. Yes

**Why:** It has both a nullable type and a default.

### 304. On the exam, which option is the best answer?

May a client omit a FastAPI query parameter declared as `q: str | None = None`?

- A. Only for headers
- B. No, nullable always means required
- C. Only for path values
- D. Yes

**Answer:** D. Yes

**Why:** It has both a nullable type and a default.

### 305. Which choice accurately describes the behavior?

May a client omit a FastAPI query parameter declared as `q: str | None = None`?

- A. No, nullable always means required
- B. Yes
- C. Only for headers
- D. Only for path values

**Answer:** B. Yes

**Why:** It has both a nullable type and a default.

### 306. Which answer is correct?

Is a FastAPI query parameter declared as `q: str | None` with no default optional to omit?

- A. Only in Python 3.8
- B. No
- C. Yes, always
- D. Only for response models

**Answer:** B. No

**Why:** FastAPI requires this query parameter because the declaration supplies no default. The type annotation allows None.

### 307. A student is reviewing this concept. Which choice should they select?

Is a FastAPI query parameter declared as `q: str | None` with no default optional to omit?

- A. Only in Python 3.8
- B. No
- C. Only for response models
- D. Yes, always

**Answer:** B. No

**Why:** FastAPI requires this query parameter because the declaration supplies no default. The type annotation allows None.

### 308. Which statement best completes the idea?

Is a FastAPI query parameter declared as `q: str | None` with no default optional to omit?

- A. Yes, always
- B. Only for response models
- C. Only in Python 3.8
- D. No

**Answer:** D. No

**Why:** FastAPI requires this query parameter because the declaration supplies no default. The type annotation allows None.

### 309. On the exam, which option is the best answer?

Is a FastAPI query parameter declared as `q: str | None` with no default optional to omit?

- A. Only in Python 3.8
- B. No
- C. Only for response models
- D. Yes, always

**Answer:** B. No

**Why:** FastAPI requires this query parameter because the declaration supplies no default. The type annotation allows None.

### 310. Which choice accurately describes the behavior?

Is a FastAPI query parameter declared as `q: str | None` with no default optional to omit?

- A. No
- B. Only in Python 3.8
- C. Only for response models
- D. Yes, always

**Answer:** A. No

**Why:** FastAPI requires this query parameter because the declaration supplies no default. The type annotation allows None.

### 311. Which answer is correct?

Which route should be declared first?

- A. /users/{user_id} before /users/me
- B. /users/me before /users/{user_id}
- C. Only the variable route
- D. Order never matters

**Answer:** B. /users/me before /users/{user_id}

**Why:** The fixed route should not be captured by the variable route.

### 312. A student is reviewing this concept. Which choice should they select?

Which route should be declared first?

- A. /users/me before /users/{user_id}
- B. /users/{user_id} before /users/me
- C. Only the variable route
- D. Order never matters

**Answer:** A. /users/me before /users/{user_id}

**Why:** The fixed route should not be captured by the variable route.

### 313. Which statement best completes the idea?

Which route should be declared first?

- A. Order never matters
- B. /users/{user_id} before /users/me
- C. Only the variable route
- D. /users/me before /users/{user_id}

**Answer:** D. /users/me before /users/{user_id}

**Why:** The fixed route should not be captured by the variable route.

### 314. On the exam, which option is the best answer?

Which route should be declared first?

- A. /users/{user_id} before /users/me
- B. /users/me before /users/{user_id}
- C. Order never matters
- D. Only the variable route

**Answer:** B. /users/me before /users/{user_id}

**Why:** The fixed route should not be captured by the variable route.

### 315. Which choice accurately describes the behavior?

Which route should be declared first?

- A. Order never matters
- B. /users/me before /users/{user_id}
- C. /users/{user_id} before /users/me
- D. Only the variable route

**Answer:** B. /users/me before /users/{user_id}

**Why:** The fixed route should not be captured by the variable route.

### 316. Which answer is correct?

How should a missing resource be signaled?

- A. Raise HTTPException(status_code=404, detail="...")
- B. Return HTTPException
- C. Raise a 200 response
- D. Return None only

**Answer:** A. Raise HTTPException(status_code=404, detail="...")

**Why:** HTTPException should be raised.

### 317. A student is reviewing this concept. Which choice should they select?

How should a missing resource be signaled?

- A. Raise HTTPException(status_code=404, detail="...")
- B. Raise a 200 response
- C. Return None only
- D. Return HTTPException

**Answer:** A. Raise HTTPException(status_code=404, detail="...")

**Why:** HTTPException should be raised.

### 318. Which statement best completes the idea?

How should a missing resource be signaled?

- A. Return None only
- B. Return HTTPException
- C. Raise HTTPException(status_code=404, detail="...")
- D. Raise a 200 response

**Answer:** C. Raise HTTPException(status_code=404, detail="...")

**Why:** HTTPException should be raised.

### 319. On the exam, which option is the best answer?

How should a missing resource be signaled?

- A. Return None only
- B. Raise HTTPException(status_code=404, detail="...")
- C. Raise a 200 response
- D. Return HTTPException

**Answer:** B. Raise HTTPException(status_code=404, detail="...")

**Why:** HTTPException should be raised.

### 320. Which choice accurately describes the behavior?

How should a missing resource be signaled?

- A. Raise HTTPException(status_code=404, detail="...")
- B. Return None only
- C. Raise a 200 response
- D. Return HTTPException

**Answer:** A. Raise HTTPException(status_code=404, detail="...")

**Why:** HTTPException should be raised.

### 321. Which answer is correct?

What does response_model do?

- A. Only changes request parsing
- B. Disables OpenAPI
- C. Validates, documents, and filters output
- D. Creates database tables

**Answer:** C. Validates, documents, and filters output

**Why:** It defines the public response shape.

### 322. A student is reviewing this concept. Which choice should they select?

What does response_model do?

- A. Only changes request parsing
- B. Validates, documents, and filters output
- C. Creates database tables
- D. Disables OpenAPI

**Answer:** B. Validates, documents, and filters output

**Why:** It defines the public response shape.

### 323. Which statement best completes the idea?

What does response_model do?

- A. Disables OpenAPI
- B. Validates, documents, and filters output
- C. Creates database tables
- D. Only changes request parsing

**Answer:** B. Validates, documents, and filters output

**Why:** It defines the public response shape.

### 324. On the exam, which option is the best answer?

What does response_model do?

- A. Validates, documents, and filters output
- B. Disables OpenAPI
- C. Creates database tables
- D. Only changes request parsing

**Answer:** A. Validates, documents, and filters output

**Why:** It defines the public response shape.

### 325. Which choice accurately describes the behavior?

What does response_model do?

- A. Creates database tables
- B. Disables OpenAPI
- C. Only changes request parsing
- D. Validates, documents, and filters output

**Answer:** D. Validates, documents, and filters output

**Why:** It defines the public response shape.

### 326. Which answer is correct?

Why use separate input and output models?

- A. To disable validation
- B. To make SQL faster
- C. To avoid exposing secrets such as passwords
- D. To force DELETE

**Answer:** C. To avoid exposing secrets such as passwords

**Why:** Public models can omit sensitive fields.

### 327. A student is reviewing this concept. Which choice should they select?

Why use separate input and output models?

- A. To make SQL faster
- B. To disable validation
- C. To force DELETE
- D. To avoid exposing secrets such as passwords

**Answer:** D. To avoid exposing secrets such as passwords

**Why:** Public models can omit sensitive fields.

### 328. Which statement best completes the idea?

Why use separate input and output models?

- A. To make SQL faster
- B. To avoid exposing secrets such as passwords
- C. To force DELETE
- D. To disable validation

**Answer:** B. To avoid exposing secrets such as passwords

**Why:** Public models can omit sensitive fields.

### 329. On the exam, which option is the best answer?

Why use separate input and output models?

- A. To avoid exposing secrets such as passwords
- B. To force DELETE
- C. To make SQL faster
- D. To disable validation

**Answer:** A. To avoid exposing secrets such as passwords

**Why:** Public models can omit sensitive fields.

### 330. Which choice accurately describes the behavior?

Why use separate input and output models?

- A. To make SQL faster
- B. To avoid exposing secrets such as passwords
- C. To disable validation
- D. To force DELETE

**Answer:** B. To avoid exposing secrets such as passwords

**Why:** Public models can omit sensitive fields.

### 331. Which answer is correct?

What does Depends declare?

- A. A redirect
- B. A database index
- C. A CSS rule
- D. A dependency

**Answer:** D. A dependency

**Why:** Dependencies are reusable across handlers.

### 332. A student is reviewing this concept. Which choice should they select?

What does Depends declare?

- A. A database index
- B. A redirect
- C. A dependency
- D. A CSS rule

**Answer:** C. A dependency

**Why:** Dependencies are reusable across handlers.

### 333. Which statement best completes the idea?

What does Depends declare?

- A. A database index
- B. A dependency
- C. A CSS rule
- D. A redirect

**Answer:** B. A dependency

**Why:** Dependencies are reusable across handlers.

### 334. On the exam, which option is the best answer?

What does Depends declare?

- A. A redirect
- B. A database index
- C. A dependency
- D. A CSS rule

**Answer:** C. A dependency

**Why:** Dependencies are reusable across handlers.

### 335. Which choice accurately describes the behavior?

What does Depends declare?

- A. A CSS rule
- B. A dependency
- C. A redirect
- D. A database index

**Answer:** B. A dependency

**Why:** Dependencies are reusable across handlers.

### 336. Which answer is correct?

What does APIRouter provide?

- A. A database transaction
- B. A JSON parser
- C. A browser session
- D. A way to group related routes

**Answer:** D. A way to group related routes

**Why:** Routers organize route modules and must be included.

### 337. A student is reviewing this concept. Which choice should they select?

What does APIRouter provide?

- A. A way to group related routes
- B. A browser session
- C. A database transaction
- D. A JSON parser

**Answer:** A. A way to group related routes

**Why:** Routers organize route modules and must be included.

### 338. Which statement best completes the idea?

What does APIRouter provide?

- A. A way to group related routes
- B. A browser session
- C. A JSON parser
- D. A database transaction

**Answer:** A. A way to group related routes

**Why:** Routers organize route modules and must be included.

### 339. On the exam, which option is the best answer?

What does APIRouter provide?

- A. A way to group related routes
- B. A JSON parser
- C. A browser session
- D. A database transaction

**Answer:** A. A way to group related routes

**Why:** Routers organize route modules and must be included.

### 340. Which choice accurately describes the behavior?

What does APIRouter provide?

- A. A JSON parser
- B. A browser session
- C. A way to group related routes
- D. A database transaction

**Answer:** C. A way to group related routes

**Why:** Routers organize route modules and must be included.

### 341. Which answer is correct?

What is UploadFile useful for?

- A. CSS uploads only
- B. Uploaded-file metadata and a spooled file interface
- C. Database migrations
- D. Only plain text responses

**Answer:** B. Uploaded-file metadata and a spooled file interface

**Why:** UploadFile handles uploaded files efficiently.

### 342. A student is reviewing this concept. Which choice should they select?

What is UploadFile useful for?

- A. Database migrations
- B. Only plain text responses
- C. Uploaded-file metadata and a spooled file interface
- D. CSS uploads only

**Answer:** C. Uploaded-file metadata and a spooled file interface

**Why:** UploadFile handles uploaded files efficiently.

### 343. Which statement best completes the idea?

What is UploadFile useful for?

- A. Uploaded-file metadata and a spooled file interface
- B. Database migrations
- C. Only plain text responses
- D. CSS uploads only

**Answer:** A. Uploaded-file metadata and a spooled file interface

**Why:** UploadFile handles uploaded files efficiently.

### 344. On the exam, which option is the best answer?

What is UploadFile useful for?

- A. Uploaded-file metadata and a spooled file interface
- B. Only plain text responses
- C. Database migrations
- D. CSS uploads only

**Answer:** A. Uploaded-file metadata and a spooled file interface

**Why:** UploadFile handles uploaded files efficiently.

### 345. Which choice accurately describes the behavior?

What is UploadFile useful for?

- A. Database migrations
- B. Uploaded-file metadata and a spooled file interface
- C. Only plain text responses
- D. CSS uploads only

**Answer:** B. Uploaded-file metadata and a spooled file interface

**Why:** UploadFile handles uploaded files efficiently.

### 346. Which answer is correct?

When do BackgroundTasks run?

- A. Only after a server restart
- B. Before routing
- C. After the response is sent
- D. Before request validation

**Answer:** C. After the response is sent

**Why:** They do not make the response wait for completion.

### 347. A student is reviewing this concept. Which choice should they select?

When do BackgroundTasks run?

- A. Only after a server restart
- B. Before routing
- C. Before request validation
- D. After the response is sent

**Answer:** D. After the response is sent

**Why:** They do not make the response wait for completion.

### 348. Which statement best completes the idea?

When do BackgroundTasks run?

- A. Only after a server restart
- B. After the response is sent
- C. Before request validation
- D. Before routing

**Answer:** B. After the response is sent

**Why:** They do not make the response wait for completion.

### 349. On the exam, which option is the best answer?

When do BackgroundTasks run?

- A. Before routing
- B. Before request validation
- C. Only after a server restart
- D. After the response is sent

**Answer:** D. After the response is sent

**Why:** They do not make the response wait for completion.

### 350. Which choice accurately describes the behavior?

When do BackgroundTasks run?

- A. Only after a server restart
- B. Before routing
- C. Before request validation
- D. After the response is sent

**Answer:** D. After the response is sent

**Why:** They do not make the response wait for completion.

### 351. Which answer is correct?

What does await call_next(request) do in middleware?

- A. Stops all handlers
- B. Passes the request along the middleware/app chain
- C. Creates a table
- D. Deletes the request

**Answer:** B. Passes the request along the middleware/app chain

**Why:** Middleware can then inspect or modify the response.

### 352. A student is reviewing this concept. Which choice should they select?

What does await call_next(request) do in middleware?

- A. Creates a table
- B. Stops all handlers
- C. Deletes the request
- D. Passes the request along the middleware/app chain

**Answer:** D. Passes the request along the middleware/app chain

**Why:** Middleware can then inspect or modify the response.

### 353. Which statement best completes the idea?

What does await call_next(request) do in middleware?

- A. Deletes the request
- B. Passes the request along the middleware/app chain
- C. Creates a table
- D. Stops all handlers

**Answer:** B. Passes the request along the middleware/app chain

**Why:** Middleware can then inspect or modify the response.

### 354. On the exam, which option is the best answer?

What does await call_next(request) do in middleware?

- A. Creates a table
- B. Stops all handlers
- C. Passes the request along the middleware/app chain
- D. Deletes the request

**Answer:** C. Passes the request along the middleware/app chain

**Why:** Middleware can then inspect or modify the response.

### 355. Which choice accurately describes the behavior?

What does await call_next(request) do in middleware?

- A. Creates a table
- B. Stops all handlers
- C. Passes the request along the middleware/app chain
- D. Deletes the request

**Answer:** C. Passes the request along the middleware/app chain

**Why:** Middleware can then inspect or modify the response.

### 356. Which answer is correct?

What makes two browser origins different?

- A. A difference in URL path only
- B. A different query string only
- C. A different HTML title
- D. A difference in protocol, hostname, or port

**Answer:** D. A difference in protocol, hostname, or port

**Why:** Origin is scheme/protocol + host + port.

### 357. A student is reviewing this concept. Which choice should they select?

What makes two browser origins different?

- A. A difference in URL path only
- B. A different HTML title
- C. A difference in protocol, hostname, or port
- D. A different query string only

**Answer:** C. A difference in protocol, hostname, or port

**Why:** Origin is scheme/protocol + host + port.

### 358. Which statement best completes the idea?

What makes two browser origins different?

- A. A different query string only
- B. A different HTML title
- C. A difference in URL path only
- D. A difference in protocol, hostname, or port

**Answer:** D. A difference in protocol, hostname, or port

**Why:** Origin is scheme/protocol + host + port.

### 359. On the exam, which option is the best answer?

What makes two browser origins different?

- A. A difference in protocol, hostname, or port
- B. A different HTML title
- C. A difference in URL path only
- D. A different query string only

**Answer:** A. A difference in protocol, hostname, or port

**Why:** Origin is scheme/protocol + host + port.

### 360. Which choice accurately describes the behavior?

What makes two browser origins different?

- A. A difference in protocol, hostname, or port
- B. A different HTML title
- C. A different query string only
- D. A difference in URL path only

**Answer:** A. A difference in protocol, hostname, or port

**Why:** Origin is scheme/protocol + host + port.

### 361. Which answer is correct?

What does class Hero(SQLModel, table=True) indicate?

- A. Hero cannot be queried
- B. Hero is only a response schema
- C. Hero is a database table model
- D. Hero is a router

**Answer:** C. Hero is a database table model

**Why:** table=True marks a table model.

### 362. A student is reviewing this concept. Which choice should they select?

What does class Hero(SQLModel, table=True) indicate?

- A. Hero cannot be queried
- B. Hero is a router
- C. Hero is a database table model
- D. Hero is only a response schema

**Answer:** C. Hero is a database table model

**Why:** table=True marks a table model.

### 363. Which statement best completes the idea?

What does class Hero(SQLModel, table=True) indicate?

- A. Hero is only a response schema
- B. Hero is a database table model
- C. Hero cannot be queried
- D. Hero is a router

**Answer:** B. Hero is a database table model

**Why:** table=True marks a table model.

### 364. On the exam, which option is the best answer?

What does class Hero(SQLModel, table=True) indicate?

- A. Hero cannot be queried
- B. Hero is only a response schema
- C. Hero is a database table model
- D. Hero is a router

**Answer:** C. Hero is a database table model

**Why:** table=True marks a table model.

### 365. Which choice accurately describes the behavior?

What does class Hero(SQLModel, table=True) indicate?

- A. Hero is a database table model
- B. Hero is a router
- C. Hero is only a response schema
- D. Hero cannot be queried

**Answer:** A. Hero is a database table model

**Why:** table=True marks a table model.

### 366. Which answer is correct?

What does create_all create?

- A. Deleted rows
- B. Indexes for every field
- C. Migrations for changed columns
- D. Missing tables

**Answer:** D. Missing tables

**Why:** It is not a migration system.

### 367. A student is reviewing this concept. Which choice should they select?

What does create_all create?

- A. Missing tables
- B. Deleted rows
- C. Migrations for changed columns
- D. Indexes for every field

**Answer:** A. Missing tables

**Why:** It is not a migration system.

### 368. Which statement best completes the idea?

What does create_all create?

- A. Migrations for changed columns
- B. Deleted rows
- C. Indexes for every field
- D. Missing tables

**Answer:** D. Missing tables

**Why:** It is not a migration system.

### 369. On the exam, which option is the best answer?

What does create_all create?

- A. Missing tables
- B. Indexes for every field
- C. Migrations for changed columns
- D. Deleted rows

**Answer:** A. Missing tables

**Why:** It is not a migration system.

### 370. Which choice accurately describes the behavior?

What does create_all create?

- A. Migrations for changed columns
- B. Deleted rows
- C. Missing tables
- D. Indexes for every field

**Answer:** C. Missing tables

**Why:** It is not a migration system.

### 371. Which answer is correct?

What does session.get(Hero, hero_id) return if absent?

- A. None
- B. An empty table
- C. HTTP 404 automatically
- D. A new Hero

**Answer:** A. None

**Why:** The session lookup returns None.

### 372. A student is reviewing this concept. Which choice should they select?

What does session.get(Hero, hero_id) return if absent?

- A. None
- B. A new Hero
- C. An empty table
- D. HTTP 404 automatically

**Answer:** A. None

**Why:** The session lookup returns None.

### 373. Which statement best completes the idea?

What does session.get(Hero, hero_id) return if absent?

- A. None
- B. A new Hero
- C. HTTP 404 automatically
- D. An empty table

**Answer:** A. None

**Why:** The session lookup returns None.

### 374. On the exam, which option is the best answer?

What does session.get(Hero, hero_id) return if absent?

- A. HTTP 404 automatically
- B. An empty table
- C. A new Hero
- D. None

**Answer:** D. None

**Why:** The session lookup returns None.

### 375. Which choice accurately describes the behavior?

What does session.get(Hero, hero_id) return if absent?

- A. HTTP 404 automatically
- B. An empty table
- C. A new Hero
- D. None

**Answer:** D. None

**Why:** The session lookup returns None.

## Python project management with uv

### 376. Which answer is correct?

What does uv init create?

- A. A Docker image
- B. A database table
- C. A project
- D. A browser bundle

**Answer:** C. A project

**Why:** uv init starts project metadata.

### 377. A student is reviewing this concept. Which choice should they select?

What does uv init create?

- A. A project
- B. A database table
- C. A Docker image
- D. A browser bundle

**Answer:** A. A project

**Why:** uv init starts project metadata.

### 378. Which statement best completes the idea?

What does uv init create?

- A. A browser bundle
- B. A project
- C. A database table
- D. A Docker image

**Answer:** B. A project

**Why:** uv init starts project metadata.

### 379. On the exam, which option is the best answer?

What does uv init create?

- A. A database table
- B. A Docker image
- C. A project
- D. A browser bundle

**Answer:** C. A project

**Why:** uv init starts project metadata.

### 380. Which choice accurately describes the behavior?

What does uv init create?

- A. A Docker image
- B. A database table
- C. A project
- D. A browser bundle

**Answer:** C. A project

**Why:** uv init starts project metadata.

### 381. Which answer is correct?

Where are project metadata and dependencies declared?

- A. pyproject.toml
- B. requirements.lock only
- C. uv.lock only
- D. .venv/config

**Answer:** A. pyproject.toml

**Why:** pyproject.toml holds project configuration.

### 382. A student is reviewing this concept. Which choice should they select?

Where are project metadata and dependencies declared?

- A. pyproject.toml
- B. requirements.lock only
- C. uv.lock only
- D. .venv/config

**Answer:** A. pyproject.toml

**Why:** pyproject.toml holds project configuration.

### 383. Which statement best completes the idea?

Where are project metadata and dependencies declared?

- A. requirements.lock only
- B. pyproject.toml
- C. .venv/config
- D. uv.lock only

**Answer:** B. pyproject.toml

**Why:** pyproject.toml holds project configuration.

### 384. On the exam, which option is the best answer?

Where are project metadata and dependencies declared?

- A. requirements.lock only
- B. uv.lock only
- C. pyproject.toml
- D. .venv/config

**Answer:** C. pyproject.toml

**Why:** pyproject.toml holds project configuration.

### 385. Which choice accurately describes the behavior?

Where are project metadata and dependencies declared?

- A. .venv/config
- B. uv.lock only
- C. requirements.lock only
- D. pyproject.toml

**Answer:** D. pyproject.toml

**Why:** pyproject.toml holds project configuration.

### 386. Which answer is correct?

What does uv add requests do?

- A. Builds a wheel only
- B. Runs only a temporary script
- C. Removes requests
- D. Adds requests as a project dependency

**Answer:** D. Adds requests as a project dependency

**Why:** uv add updates project metadata and the lockfile as needed.

### 387. A student is reviewing this concept. Which choice should they select?

What does uv add requests do?

- A. Adds requests as a project dependency
- B. Removes requests
- C. Builds a wheel only
- D. Runs only a temporary script

**Answer:** A. Adds requests as a project dependency

**Why:** uv add updates project metadata and the lockfile as needed.

### 388. Which statement best completes the idea?

What does uv add requests do?

- A. Removes requests
- B. Adds requests as a project dependency
- C. Builds a wheel only
- D. Runs only a temporary script

**Answer:** B. Adds requests as a project dependency

**Why:** uv add updates project metadata and the lockfile as needed.

### 389. On the exam, which option is the best answer?

What does uv add requests do?

- A. Builds a wheel only
- B. Runs only a temporary script
- C. Removes requests
- D. Adds requests as a project dependency

**Answer:** D. Adds requests as a project dependency

**Why:** uv add updates project metadata and the lockfile as needed.

### 390. Which choice accurately describes the behavior?

What does uv add requests do?

- A. Builds a wheel only
- B. Runs only a temporary script
- C. Removes requests
- D. Adds requests as a project dependency

**Answer:** D. Adds requests as a project dependency

**Why:** uv add updates project metadata and the lockfile as needed.

### 391. Which answer is correct?

How is pytest added as a development dependency?

- A. uv dev pytest
- B. uv add pytest --runtime
- C. uv test add pytest
- D. uv add --dev pytest

**Answer:** D. uv add --dev pytest

**Why:** The --dev option selects the development group.

### 392. A student is reviewing this concept. Which choice should they select?

How is pytest added as a development dependency?

- A. uv dev pytest
- B. uv add --dev pytest
- C. uv add pytest --runtime
- D. uv test add pytest

**Answer:** B. uv add --dev pytest

**Why:** The --dev option selects the development group.

### 393. Which statement best completes the idea?

How is pytest added as a development dependency?

- A. uv add --dev pytest
- B. uv test add pytest
- C. uv dev pytest
- D. uv add pytest --runtime

**Answer:** A. uv add --dev pytest

**Why:** The --dev option selects the development group.

### 394. On the exam, which option is the best answer?

How is pytest added as a development dependency?

- A. uv dev pytest
- B. uv add --dev pytest
- C. uv test add pytest
- D. uv add pytest --runtime

**Answer:** B. uv add --dev pytest

**Why:** The --dev option selects the development group.

### 395. Which choice accurately describes the behavior?

How is pytest added as a development dependency?

- A. uv dev pytest
- B. uv test add pytest
- C. uv add pytest --runtime
- D. uv add --dev pytest

**Answer:** D. uv add --dev pytest

**Why:** The --dev option selects the development group.

### 396. Which answer is correct?

What does uv.lock record?

- A. Resolved versions for reproducible installs
- B. Browser cookies
- C. Database rows
- D. Only source code

**Answer:** A. Resolved versions for reproducible installs

**Why:** The lockfile captures resolution.

### 397. A student is reviewing this concept. Which choice should they select?

What does uv.lock record?

- A. Browser cookies
- B. Resolved versions for reproducible installs
- C. Database rows
- D. Only source code

**Answer:** B. Resolved versions for reproducible installs

**Why:** The lockfile captures resolution.

### 398. Which statement best completes the idea?

What does uv.lock record?

- A. Resolved versions for reproducible installs
- B. Browser cookies
- C. Only source code
- D. Database rows

**Answer:** A. Resolved versions for reproducible installs

**Why:** The lockfile captures resolution.

### 399. On the exam, which option is the best answer?

What does uv.lock record?

- A. Browser cookies
- B. Only source code
- C. Database rows
- D. Resolved versions for reproducible installs

**Answer:** D. Resolved versions for reproducible installs

**Why:** The lockfile captures resolution.

### 400. Which choice accurately describes the behavior?

What does uv.lock record?

- A. Browser cookies
- B. Database rows
- C. Resolved versions for reproducible installs
- D. Only source code

**Answer:** C. Resolved versions for reproducible installs

**Why:** The lockfile captures resolution.

### 401. Which answer is correct?

Should uv.lock normally be committed?

- A. Yes
- B. Only for libraries
- C. No, never
- D. Only on Windows

**Answer:** A. Yes

**Why:** It supports reproducible environments.

### 402. A student is reviewing this concept. Which choice should they select?

Should uv.lock normally be committed?

- A. Only on Windows
- B. Yes
- C. Only for libraries
- D. No, never

**Answer:** B. Yes

**Why:** It supports reproducible environments.

### 403. Which statement best completes the idea?

Should uv.lock normally be committed?

- A. Only for libraries
- B. Yes
- C. Only on Windows
- D. No, never

**Answer:** B. Yes

**Why:** It supports reproducible environments.

### 404. On the exam, which option is the best answer?

Should uv.lock normally be committed?

- A. Only for libraries
- B. Yes
- C. Only on Windows
- D. No, never

**Answer:** B. Yes

**Why:** It supports reproducible environments.

### 405. Which choice accurately describes the behavior?

Should uv.lock normally be committed?

- A. Yes
- B. Only for libraries
- C. No, never
- D. Only on Windows

**Answer:** A. Yes

**Why:** It supports reproducible environments.

### 406. Which answer is correct?

In a managed project, what does a default `uv sync` do?

- A. Publishes to PyPI
- B. Only lists packages
- C. Deletes pyproject.toml
- D. Updates the lockfile if needed and synchronizes the project environment

**Answer:** D. Updates the lockfile if needed and synchronizes the project environment

**Why:** uv installs the selected dependencies and normally removes extraneous packages during an exact sync.

### 407. A student is reviewing this concept. Which choice should they select?

In a managed project, what does a default `uv sync` do?

- A. Only lists packages
- B. Publishes to PyPI
- C. Updates the lockfile if needed and synchronizes the project environment
- D. Deletes pyproject.toml

**Answer:** C. Updates the lockfile if needed and synchronizes the project environment

**Why:** uv installs the selected dependencies and normally removes extraneous packages during an exact sync.

### 408. Which statement best completes the idea?

In a managed project, what does a default `uv sync` do?

- A. Deletes pyproject.toml
- B. Updates the lockfile if needed and synchronizes the project environment
- C. Only lists packages
- D. Publishes to PyPI

**Answer:** B. Updates the lockfile if needed and synchronizes the project environment

**Why:** uv installs the selected dependencies and normally removes extraneous packages during an exact sync.

### 409. On the exam, which option is the best answer?

In a managed project, what does a default `uv sync` do?

- A. Updates the lockfile if needed and synchronizes the project environment
- B. Publishes to PyPI
- C. Only lists packages
- D. Deletes pyproject.toml

**Answer:** A. Updates the lockfile if needed and synchronizes the project environment

**Why:** uv installs the selected dependencies and normally removes extraneous packages during an exact sync.

### 410. Which choice accurately describes the behavior?

In a managed project, what does a default `uv sync` do?

- A. Publishes to PyPI
- B. Deletes pyproject.toml
- C. Only lists packages
- D. Updates the lockfile if needed and synchronizes the project environment

**Answer:** D. Updates the lockfile if needed and synchronizes the project environment

**Why:** uv installs the selected dependencies and normally removes extraneous packages during an exact sync.

### 411. Which answer is correct?

Inside a uv project, what does `uv run script.py` do for a script without inline dependency metadata?

- A. Runs the script in the project environment
- B. Requires manual activation always
- C. Builds a web page
- D. Only formats the script

**Answer:** A. Runs the script in the project environment

**Why:** uv run can create or synchronize the environment automatically.

### 412. A student is reviewing this concept. Which choice should they select?

Inside a uv project, what does `uv run script.py` do for a script without inline dependency metadata?

- A. Requires manual activation always
- B. Only formats the script
- C. Runs the script in the project environment
- D. Builds a web page

**Answer:** C. Runs the script in the project environment

**Why:** uv run can create or synchronize the environment automatically.

### 413. Which statement best completes the idea?

Inside a uv project, what does `uv run script.py` do for a script without inline dependency metadata?

- A. Only formats the script
- B. Builds a web page
- C. Requires manual activation always
- D. Runs the script in the project environment

**Answer:** D. Runs the script in the project environment

**Why:** uv run can create or synchronize the environment automatically.

### 414. On the exam, which option is the best answer?

Inside a uv project, what does `uv run script.py` do for a script without inline dependency metadata?

- A. Runs the script in the project environment
- B. Requires manual activation always
- C. Builds a web page
- D. Only formats the script

**Answer:** A. Runs the script in the project environment

**Why:** uv run can create or synchronize the environment automatically.

### 415. Which choice accurately describes the behavior?

Inside a uv project, what does `uv run script.py` do for a script without inline dependency metadata?

- A. Runs the script in the project environment
- B. Builds a web page
- C. Requires manual activation always
- D. Only formats the script

**Answer:** A. Runs the script in the project environment

**Why:** uv run can create or synchronize the environment automatically.

### 416. Which answer is correct?

What is the default project environment directory?

- A. .venv
- B. venv.lock
- C. environment.toml
- D. uv-env

**Answer:** A. .venv

**Why:** The standard environment is .venv.

### 417. A student is reviewing this concept. Which choice should they select?

What is the default project environment directory?

- A. venv.lock
- B. .venv
- C. uv-env
- D. environment.toml

**Answer:** B. .venv

**Why:** The standard environment is .venv.

### 418. Which statement best completes the idea?

What is the default project environment directory?

- A. .venv
- B. environment.toml
- C. uv-env
- D. venv.lock

**Answer:** A. .venv

**Why:** The standard environment is .venv.

### 419. On the exam, which option is the best answer?

What is the default project environment directory?

- A. uv-env
- B. .venv
- C. environment.toml
- D. venv.lock

**Answer:** B. .venv

**Why:** The standard environment is .venv.

### 420. Which choice accurately describes the behavior?

What is the default project environment directory?

- A. environment.toml
- B. venv.lock
- C. uv-env
- D. .venv

**Answer:** D. .venv

**Why:** The standard environment is .venv.

### 421. Which answer is correct?

What does uv venv --python 3.12 request?

- A. A lockfile upgrade
- B. A package named python
- C. A virtual environment using Python 3.12
- D. A Docker runtime

**Answer:** C. A virtual environment using Python 3.12

**Why:** The flag chooses the requested interpreter version.

### 422. A student is reviewing this concept. Which choice should they select?

What does uv venv --python 3.12 request?

- A. A package named python
- B. A lockfile upgrade
- C. A virtual environment using Python 3.12
- D. A Docker runtime

**Answer:** C. A virtual environment using Python 3.12

**Why:** The flag chooses the requested interpreter version.

### 423. Which statement best completes the idea?

What does uv venv --python 3.12 request?

- A. A virtual environment using Python 3.12
- B. A package named python
- C. A Docker runtime
- D. A lockfile upgrade

**Answer:** A. A virtual environment using Python 3.12

**Why:** The flag chooses the requested interpreter version.

### 424. On the exam, which option is the best answer?

What does uv venv --python 3.12 request?

- A. A virtual environment using Python 3.12
- B. A package named python
- C. A lockfile upgrade
- D. A Docker runtime

**Answer:** A. A virtual environment using Python 3.12

**Why:** The flag chooses the requested interpreter version.

### 425. Which choice accurately describes the behavior?

What does uv venv --python 3.12 request?

- A. A package named python
- B. A virtual environment using Python 3.12
- C. A lockfile upgrade
- D. A Docker runtime

**Answer:** B. A virtual environment using Python 3.12

**Why:** The flag chooses the requested interpreter version.

### 426. Which answer is correct?

What does uv python install 3.12 do?

- A. Adds a project dependency
- B. Installs a managed Python interpreter
- C. Runs tests
- D. Creates a database

**Answer:** B. Installs a managed Python interpreter

**Why:** uv can manage Python installations.

### 427. A student is reviewing this concept. Which choice should they select?

What does uv python install 3.12 do?

- A. Adds a project dependency
- B. Runs tests
- C. Installs a managed Python interpreter
- D. Creates a database

**Answer:** C. Installs a managed Python interpreter

**Why:** uv can manage Python installations.

### 428. Which statement best completes the idea?

What does uv python install 3.12 do?

- A. Installs a managed Python interpreter
- B. Creates a database
- C. Adds a project dependency
- D. Runs tests

**Answer:** A. Installs a managed Python interpreter

**Why:** uv can manage Python installations.

### 429. On the exam, which option is the best answer?

What does uv python install 3.12 do?

- A. Runs tests
- B. Installs a managed Python interpreter
- C. Creates a database
- D. Adds a project dependency

**Answer:** B. Installs a managed Python interpreter

**Why:** uv can manage Python installations.

### 430. Which choice accurately describes the behavior?

What does uv python install 3.12 do?

- A. Runs tests
- B. Adds a project dependency
- C. Creates a database
- D. Installs a managed Python interpreter

**Answer:** D. Installs a managed Python interpreter

**Why:** uv can manage Python installations.

### 431. Which answer is correct?

What does uv python pin 3.12 record?

- A. A browser version
- B. A package hash
- C. A SQL schema
- D. The project Python version in .python-version

**Answer:** D. The project Python version in .python-version

**Why:** Pinning records the project interpreter choice.

### 432. A student is reviewing this concept. Which choice should they select?

What does uv python pin 3.12 record?

- A. The project Python version in .python-version
- B. A SQL schema
- C. A package hash
- D. A browser version

**Answer:** A. The project Python version in .python-version

**Why:** Pinning records the project interpreter choice.

### 433. Which statement best completes the idea?

What does uv python pin 3.12 record?

- A. A SQL schema
- B. A browser version
- C. The project Python version in .python-version
- D. A package hash

**Answer:** C. The project Python version in .python-version

**Why:** Pinning records the project interpreter choice.

### 434. On the exam, which option is the best answer?

What does uv python pin 3.12 record?

- A. A package hash
- B. A browser version
- C. A SQL schema
- D. The project Python version in .python-version

**Answer:** D. The project Python version in .python-version

**Why:** Pinning records the project interpreter choice.

### 435. Which choice accurately describes the behavior?

What does uv python pin 3.12 record?

- A. A SQL schema
- B. A package hash
- C. The project Python version in .python-version
- D. A browser version

**Answer:** C. The project Python version in .python-version

**Why:** Pinning records the project interpreter choice.

### 436. Which answer is correct?

What does uv tree show?

- A. The locked dependency tree
- B. HTTP routes
- C. Only source files
- D. HTML headings

**Answer:** A. The locked dependency tree

**Why:** It displays dependency relationships.

### 437. A student is reviewing this concept. Which choice should they select?

What does uv tree show?

- A. The locked dependency tree
- B. Only source files
- C. HTTP routes
- D. HTML headings

**Answer:** A. The locked dependency tree

**Why:** It displays dependency relationships.

### 438. Which statement best completes the idea?

What does uv tree show?

- A. The locked dependency tree
- B. HTML headings
- C. HTTP routes
- D. Only source files

**Answer:** A. The locked dependency tree

**Why:** It displays dependency relationships.

### 439. On the exam, which option is the best answer?

What does uv tree show?

- A. Only source files
- B. HTTP routes
- C. The locked dependency tree
- D. HTML headings

**Answer:** C. The locked dependency tree

**Why:** It displays dependency relationships.

### 440. Which choice accurately describes the behavior?

What does uv tree show?

- A. HTTP routes
- B. The locked dependency tree
- C. Only source files
- D. HTML headings

**Answer:** B. The locked dependency tree

**Why:** It displays dependency relationships.

### 441. Which answer is correct?

What does uv lock --check do?

- A. Upgrades every package
- B. Checks lockfile freshness without writing
- C. Deletes the lockfile
- D. Installs Python

**Answer:** B. Checks lockfile freshness without writing

**Why:** It verifies rather than updates.

### 442. A student is reviewing this concept. Which choice should they select?

What does uv lock --check do?

- A. Checks lockfile freshness without writing
- B. Upgrades every package
- C. Installs Python
- D. Deletes the lockfile

**Answer:** A. Checks lockfile freshness without writing

**Why:** It verifies rather than updates.

### 443. Which statement best completes the idea?

What does uv lock --check do?

- A. Checks lockfile freshness without writing
- B. Deletes the lockfile
- C. Upgrades every package
- D. Installs Python

**Answer:** A. Checks lockfile freshness without writing

**Why:** It verifies rather than updates.

### 444. On the exam, which option is the best answer?

What does uv lock --check do?

- A. Deletes the lockfile
- B. Checks lockfile freshness without writing
- C. Installs Python
- D. Upgrades every package

**Answer:** B. Checks lockfile freshness without writing

**Why:** It verifies rather than updates.

### 445. Which choice accurately describes the behavior?

What does uv lock --check do?

- A. Checks lockfile freshness without writing
- B. Upgrades every package
- C. Deletes the lockfile
- D. Installs Python

**Answer:** A. Checks lockfile freshness without writing

**Why:** It verifies rather than updates.

### 446. Which answer is correct?

What does uv lock --upgrade-package requests target?

- A. Upgrading Python only
- B. Upgrading requests in the lockfile
- C. Building all projects
- D. Removing requests

**Answer:** B. Upgrading requests in the lockfile

**Why:** The option targets one package.

### 447. A student is reviewing this concept. Which choice should they select?

What does uv lock --upgrade-package requests target?

- A. Removing requests
- B. Building all projects
- C. Upgrading requests in the lockfile
- D. Upgrading Python only

**Answer:** C. Upgrading requests in the lockfile

**Why:** The option targets one package.

### 448. Which statement best completes the idea?

What does uv lock --upgrade-package requests target?

- A. Building all projects
- B. Upgrading requests in the lockfile
- C. Removing requests
- D. Upgrading Python only

**Answer:** B. Upgrading requests in the lockfile

**Why:** The option targets one package.

### 449. On the exam, which option is the best answer?

What does uv lock --upgrade-package requests target?

- A. Building all projects
- B. Upgrading Python only
- C. Removing requests
- D. Upgrading requests in the lockfile

**Answer:** D. Upgrading requests in the lockfile

**Why:** The option targets one package.

### 450. Which choice accurately describes the behavior?

What does uv lock --upgrade-package requests target?

- A. Removing requests
- B. Upgrading requests in the lockfile
- C. Building all projects
- D. Upgrading Python only

**Answer:** B. Upgrading requests in the lockfile

**Why:** The option targets one package.

### 451. Which answer is correct?

Which dependency group does `uv sync --no-dev` exclude?

- A. Runtime dependencies
- B. The group named `dev`
- C. The project itself
- D. The lockfile

**Answer:** B. The group named `dev`

**Why:** The flag excludes the dev group. A package can still be installed through another included dependency.

### 452. A student is reviewing this concept. Which choice should they select?

Which dependency group does `uv sync --no-dev` exclude?

- A. The project itself
- B. Runtime dependencies
- C. The lockfile
- D. The group named `dev`

**Answer:** D. The group named `dev`

**Why:** The flag excludes the dev group. A package can still be installed through another included dependency.

### 453. Which statement best completes the idea?

Which dependency group does `uv sync --no-dev` exclude?

- A. The group named `dev`
- B. The project itself
- C. Runtime dependencies
- D. The lockfile

**Answer:** A. The group named `dev`

**Why:** The flag excludes the dev group. A package can still be installed through another included dependency.

### 454. On the exam, which option is the best answer?

Which dependency group does `uv sync --no-dev` exclude?

- A. Runtime dependencies
- B. The project itself
- C. The group named `dev`
- D. The lockfile

**Answer:** C. The group named `dev`

**Why:** The flag excludes the dev group. A package can still be installed through another included dependency.

### 455. Which choice accurately describes the behavior?

Which dependency group does `uv sync --no-dev` exclude?

- A. The group named `dev`
- B. Runtime dependencies
- C. The lockfile
- D. The project itself

**Answer:** A. The group named `dev`

**Why:** The flag excludes the dev group. A package can still be installed through another included dependency.

### 456. Which answer is correct?

What does --locked do with uv sync?

- A. Deletes .venv
- B. Skips all packages
- C. Fails if the lockfile needs an update
- D. Always rewrites the lockfile

**Answer:** C. Fails if the lockfile needs an update

**Why:** It requires the lockfile to already be current.

### 457. A student is reviewing this concept. Which choice should they select?

What does --locked do with uv sync?

- A. Deletes .venv
- B. Fails if the lockfile needs an update
- C. Skips all packages
- D. Always rewrites the lockfile

**Answer:** B. Fails if the lockfile needs an update

**Why:** It requires the lockfile to already be current.

### 458. Which statement best completes the idea?

What does --locked do with uv sync?

- A. Skips all packages
- B. Fails if the lockfile needs an update
- C. Deletes .venv
- D. Always rewrites the lockfile

**Answer:** B. Fails if the lockfile needs an update

**Why:** It requires the lockfile to already be current.

### 459. On the exam, which option is the best answer?

What does --locked do with uv sync?

- A. Always rewrites the lockfile
- B. Skips all packages
- C. Fails if the lockfile needs an update
- D. Deletes .venv

**Answer:** C. Fails if the lockfile needs an update

**Why:** It requires the lockfile to already be current.

### 460. Which choice accurately describes the behavior?

What does --locked do with uv sync?

- A. Deletes .venv
- B. Always rewrites the lockfile
- C. Skips all packages
- D. Fails if the lockfile needs an update

**Answer:** D. Fails if the lockfile needs an update

**Why:** It requires the lockfile to already be current.

### 461. Which answer is correct?

What does --frozen do?

- A. Pins Python
- B. Runs tests only
- C. Rebuilds every package
- D. Uses the lockfile without checking freshness

**Answer:** D. Uses the lockfile without checking freshness

**Why:** Frozen mode avoids lockfile resolution checks.

### 462. A student is reviewing this concept. Which choice should they select?

What does --frozen do?

- A. Pins Python
- B. Runs tests only
- C. Uses the lockfile without checking freshness
- D. Rebuilds every package

**Answer:** C. Uses the lockfile without checking freshness

**Why:** Frozen mode avoids lockfile resolution checks.

### 463. Which statement best completes the idea?

What does --frozen do?

- A. Runs tests only
- B. Pins Python
- C. Rebuilds every package
- D. Uses the lockfile without checking freshness

**Answer:** D. Uses the lockfile without checking freshness

**Why:** Frozen mode avoids lockfile resolution checks.

### 464. On the exam, which option is the best answer?

What does --frozen do?

- A. Uses the lockfile without checking freshness
- B. Rebuilds every package
- C. Runs tests only
- D. Pins Python

**Answer:** A. Uses the lockfile without checking freshness

**Why:** Frozen mode avoids lockfile resolution checks.

### 465. Which choice accurately describes the behavior?

What does --frozen do?

- A. Rebuilds every package
- B. Uses the lockfile without checking freshness
- C. Runs tests only
- D. Pins Python

**Answer:** B. Uses the lockfile without checking freshness

**Why:** Frozen mode avoids lockfile resolution checks.

### 466. Which answer is correct?

What does uv pip install provide?

- A. A browser API
- B. A pip-compatible workflow
- C. A FastAPI route
- D. A SQL transaction

**Answer:** B. A pip-compatible workflow

**Why:** uv includes pip-style commands.

### 467. A student is reviewing this concept. Which choice should they select?

What does uv pip install provide?

- A. A pip-compatible workflow
- B. A SQL transaction
- C. A FastAPI route
- D. A browser API

**Answer:** A. A pip-compatible workflow

**Why:** uv includes pip-style commands.

### 468. Which statement best completes the idea?

What does uv pip install provide?

- A. A pip-compatible workflow
- B. A browser API
- C. A FastAPI route
- D. A SQL transaction

**Answer:** A. A pip-compatible workflow

**Why:** uv includes pip-style commands.

### 469. On the exam, which option is the best answer?

What does uv pip install provide?

- A. A SQL transaction
- B. A browser API
- C. A FastAPI route
- D. A pip-compatible workflow

**Answer:** D. A pip-compatible workflow

**Why:** uv includes pip-style commands.

### 470. Which choice accurately describes the behavior?

What does uv pip install provide?

- A. A browser API
- B. A FastAPI route
- C. A SQL transaction
- D. A pip-compatible workflow

**Answer:** D. A pip-compatible workflow

**Why:** uv includes pip-style commands.

### 471. Which answer is correct?

What does uv pip freeze list?

- A. HTML elements
- B. Installed packages and versions
- C. Only outdated packages
- D. Git commits

**Answer:** B. Installed packages and versions

**Why:** It reports the environment.

### 472. A student is reviewing this concept. Which choice should they select?

What does uv pip freeze list?

- A. HTML elements
- B. Installed packages and versions
- C. Only outdated packages
- D. Git commits

**Answer:** B. Installed packages and versions

**Why:** It reports the environment.

### 473. Which statement best completes the idea?

What does uv pip freeze list?

- A. Git commits
- B. Installed packages and versions
- C. HTML elements
- D. Only outdated packages

**Answer:** B. Installed packages and versions

**Why:** It reports the environment.

### 474. On the exam, which option is the best answer?

What does uv pip freeze list?

- A. Git commits
- B. HTML elements
- C. Installed packages and versions
- D. Only outdated packages

**Answer:** C. Installed packages and versions

**Why:** It reports the environment.

### 475. Which choice accurately describes the behavior?

What does uv pip freeze list?

- A. Installed packages and versions
- B. Only outdated packages
- C. Git commits
- D. HTML elements

**Answer:** A. Installed packages and versions

**Why:** It reports the environment.

### 476. Which answer is correct?

What does uv pip check inspect?

- A. CSS specificity
- B. Dependency consistency
- C. HTTP status codes
- D. SQL NULLs

**Answer:** B. Dependency consistency

**Why:** It checks installed dependency requirements.

### 477. A student is reviewing this concept. Which choice should they select?

What does uv pip check inspect?

- A. SQL NULLs
- B. CSS specificity
- C. HTTP status codes
- D. Dependency consistency

**Answer:** D. Dependency consistency

**Why:** It checks installed dependency requirements.

### 478. Which statement best completes the idea?

What does uv pip check inspect?

- A. CSS specificity
- B. SQL NULLs
- C. HTTP status codes
- D. Dependency consistency

**Answer:** D. Dependency consistency

**Why:** It checks installed dependency requirements.

### 479. On the exam, which option is the best answer?

What does uv pip check inspect?

- A. HTTP status codes
- B. CSS specificity
- C. SQL NULLs
- D. Dependency consistency

**Answer:** D. Dependency consistency

**Why:** It checks installed dependency requirements.

### 480. Which choice accurately describes the behavior?

What does uv pip check inspect?

- A. SQL NULLs
- B. Dependency consistency
- C. CSS specificity
- D. HTTP status codes

**Answer:** B. Dependency consistency

**Why:** It checks installed dependency requirements.

### 481. Which answer is correct?

What does uvx mean?

- A. uv execute permanently
- B. uv extra
- C. uv tool run
- D. uv XML

**Answer:** C. uv tool run

**Why:** uvx runs a tool in an isolated environment.

### 482. A student is reviewing this concept. Which choice should they select?

What does uvx mean?

- A. uv extra
- B. uv tool run
- C. uv XML
- D. uv execute permanently

**Answer:** B. uv tool run

**Why:** uvx runs a tool in an isolated environment.

### 483. Which statement best completes the idea?

What does uvx mean?

- A. uv tool run
- B. uv XML
- C. uv execute permanently
- D. uv extra

**Answer:** A. uv tool run

**Why:** uvx runs a tool in an isolated environment.

### 484. On the exam, which option is the best answer?

What does uvx mean?

- A. uv execute permanently
- B. uv tool run
- C. uv XML
- D. uv extra

**Answer:** B. uv tool run

**Why:** uvx runs a tool in an isolated environment.

### 485. Which choice accurately describes the behavior?

What does uvx mean?

- A. uv XML
- B. uv tool run
- C. uv execute permanently
- D. uv extra

**Answer:** B. uv tool run

**Why:** uvx runs a tool in an isolated environment.

### 486. Which answer is correct?

What does uv tool install ruff do?

- A. Deletes ruff
- B. Builds a wheel
- C. Adds ruff to runtime dependencies
- D. Installs ruff as an isolated CLI tool

**Answer:** D. Installs ruff as an isolated CLI tool

**Why:** Tool installation is separate from project dependencies.

### 487. A student is reviewing this concept. Which choice should they select?

What does uv tool install ruff do?

- A. Installs ruff as an isolated CLI tool
- B. Adds ruff to runtime dependencies
- C. Deletes ruff
- D. Builds a wheel

**Answer:** A. Installs ruff as an isolated CLI tool

**Why:** Tool installation is separate from project dependencies.

### 488. Which statement best completes the idea?

What does uv tool install ruff do?

- A. Installs ruff as an isolated CLI tool
- B. Adds ruff to runtime dependencies
- C. Builds a wheel
- D. Deletes ruff

**Answer:** A. Installs ruff as an isolated CLI tool

**Why:** Tool installation is separate from project dependencies.

### 489. On the exam, which option is the best answer?

What does uv tool install ruff do?

- A. Builds a wheel
- B. Adds ruff to runtime dependencies
- C. Installs ruff as an isolated CLI tool
- D. Deletes ruff

**Answer:** C. Installs ruff as an isolated CLI tool

**Why:** Tool installation is separate from project dependencies.

### 490. Which choice accurately describes the behavior?

What does uv tool install ruff do?

- A. Builds a wheel
- B. Installs ruff as an isolated CLI tool
- C. Adds ruff to runtime dependencies
- D. Deletes ruff

**Answer:** B. Installs ruff as an isolated CLI tool

**Why:** Tool installation is separate from project dependencies.

### 491. Which answer is correct?

What does uv build create?

- A. A running server
- B. Source and wheel distributions in dist/
- C. A database
- D. A lockfile only

**Answer:** B. Source and wheel distributions in dist/

**Why:** Build does not upload to PyPI.

### 492. A student is reviewing this concept. Which choice should they select?

What does uv build create?

- A. A database
- B. Source and wheel distributions in dist/
- C. A running server
- D. A lockfile only

**Answer:** B. Source and wheel distributions in dist/

**Why:** Build does not upload to PyPI.

### 493. Which statement best completes the idea?

What does uv build create?

- A. A lockfile only
- B. Source and wheel distributions in dist/
- C. A running server
- D. A database

**Answer:** B. Source and wheel distributions in dist/

**Why:** Build does not upload to PyPI.

### 494. On the exam, which option is the best answer?

What does uv build create?

- A. A database
- B. A lockfile only
- C. Source and wheel distributions in dist/
- D. A running server

**Answer:** C. Source and wheel distributions in dist/

**Why:** Build does not upload to PyPI.

### 495. Which choice accurately describes the behavior?

What does uv build create?

- A. A lockfile only
- B. A running server
- C. Source and wheel distributions in dist/
- D. A database

**Answer:** C. Source and wheel distributions in dist/

**Why:** Build does not upload to PyPI.

### 496. Which answer is correct?

What does uv pip install -e . mean?

- A. Erase the package
- B. Compile Python
- C. Install only documentation
- D. Install the current package in editable mode

**Answer:** D. Install the current package in editable mode

**Why:** Editable installs reflect local source changes.

### 497. A student is reviewing this concept. Which choice should they select?

What does uv pip install -e . mean?

- A. Install only documentation
- B. Compile Python
- C. Erase the package
- D. Install the current package in editable mode

**Answer:** D. Install the current package in editable mode

**Why:** Editable installs reflect local source changes.

### 498. Which statement best completes the idea?

What does uv pip install -e . mean?

- A. Install the current package in editable mode
- B. Erase the package
- C. Install only documentation
- D. Compile Python

**Answer:** A. Install the current package in editable mode

**Why:** Editable installs reflect local source changes.

### 499. On the exam, which option is the best answer?

What does uv pip install -e . mean?

- A. Install the current package in editable mode
- B. Erase the package
- C. Install only documentation
- D. Compile Python

**Answer:** A. Install the current package in editable mode

**Why:** Editable installs reflect local source changes.

### 500. Which choice accurately describes the behavior?

What does uv pip install -e . mean?

- A. Compile Python
- B. Install only documentation
- C. Erase the package
- D. Install the current package in editable mode

**Answer:** D. Install the current package in editable mode

**Why:** Editable installs reflect local source changes.

## JavaScript and browser APIs

### 501. Which answer is correct?

What kind of binding does let declare?

- A. A function-scoped immutable value
- B. A CSS variable
- C. A reassignable block-scoped binding
- D. A global constant only

**Answer:** C. A reassignable block-scoped binding

**Why:** let is block scoped and can be reassigned.

### 502. A student is reviewing this concept. Which choice should they select?

What kind of binding does let declare?

- A. A function-scoped immutable value
- B. A CSS variable
- C. A reassignable block-scoped binding
- D. A global constant only

**Answer:** C. A reassignable block-scoped binding

**Why:** let is block scoped and can be reassigned.

### 503. Which statement best completes the idea?

What kind of binding does let declare?

- A. A CSS variable
- B. A function-scoped immutable value
- C. A reassignable block-scoped binding
- D. A global constant only

**Answer:** C. A reassignable block-scoped binding

**Why:** let is block scoped and can be reassigned.

### 504. On the exam, which option is the best answer?

What kind of binding does let declare?

- A. A reassignable block-scoped binding
- B. A function-scoped immutable value
- C. A global constant only
- D. A CSS variable

**Answer:** A. A reassignable block-scoped binding

**Why:** let is block scoped and can be reassigned.

### 505. Which choice accurately describes the behavior?

What kind of binding does let declare?

- A. A reassignable block-scoped binding
- B. A global constant only
- C. A CSS variable
- D. A function-scoped immutable value

**Answer:** A. A reassignable block-scoped binding

**Why:** let is block scoped and can be reassigned.

### 506. Which answer is correct?

What does const prevent?

- A. Reassignment of the binding
- B. All function calls
- C. Reading the value
- D. Mutation of every nested object

**Answer:** A. Reassignment of the binding

**Why:** const does not deeply freeze objects.

### 507. A student is reviewing this concept. Which choice should they select?

What does const prevent?

- A. Reading the value
- B. All function calls
- C. Reassignment of the binding
- D. Mutation of every nested object

**Answer:** C. Reassignment of the binding

**Why:** const does not deeply freeze objects.

### 508. Which statement best completes the idea?

What does const prevent?

- A. All function calls
- B. Reassignment of the binding
- C. Mutation of every nested object
- D. Reading the value

**Answer:** B. Reassignment of the binding

**Why:** const does not deeply freeze objects.

### 509. On the exam, which option is the best answer?

What does const prevent?

- A. Mutation of every nested object
- B. All function calls
- C. Reading the value
- D. Reassignment of the binding

**Answer:** D. Reassignment of the binding

**Why:** const does not deeply freeze objects.

### 510. Which choice accurately describes the behavior?

What does const prevent?

- A. Reassignment of the binding
- B. Mutation of every nested object
- C. All function calls
- D. Reading the value

**Answer:** A. Reassignment of the binding

**Why:** const does not deeply freeze objects.

### 511. Which answer is correct?

What does === avoid?

- A. All comparisons
- B. Type coercion during comparison
- C. Boolean values
- D. Null values

**Answer:** B. Type coercion during comparison

**Why:** Strict equality compares without coercion.

### 512. A student is reviewing this concept. Which choice should they select?

What does === avoid?

- A. Type coercion during comparison
- B. All comparisons
- C. Boolean values
- D. Null values

**Answer:** A. Type coercion during comparison

**Why:** Strict equality compares without coercion.

### 513. Which statement best completes the idea?

What does === avoid?

- A. Boolean values
- B. Null values
- C. All comparisons
- D. Type coercion during comparison

**Answer:** D. Type coercion during comparison

**Why:** Strict equality compares without coercion.

### 514. On the exam, which option is the best answer?

What does === avoid?

- A. All comparisons
- B. Type coercion during comparison
- C. Null values
- D. Boolean values

**Answer:** B. Type coercion during comparison

**Why:** Strict equality compares without coercion.

### 515. Which choice accurately describes the behavior?

What does === avoid?

- A. All comparisons
- B. Type coercion during comparison
- C. Boolean values
- D. Null values

**Answer:** B. Type coercion during comparison

**Why:** Strict equality compares without coercion.

### 516. Which answer is correct?

What is typeof null?

- A. "null"
- B. "empty"
- C. "undefined"
- D. "object"

**Answer:** D. "object"

**Why:** This is a historical JavaScript behavior.

### 517. A student is reviewing this concept. Which choice should they select?

What is typeof null?

- A. "empty"
- B. "undefined"
- C. "null"
- D. "object"

**Answer:** D. "object"

**Why:** This is a historical JavaScript behavior.

### 518. Which statement best completes the idea?

What is typeof null?

- A. "object"
- B. "empty"
- C. "undefined"
- D. "null"

**Answer:** A. "object"

**Why:** This is a historical JavaScript behavior.

### 519. On the exam, which option is the best answer?

What is typeof null?

- A. "undefined"
- B. "empty"
- C. "null"
- D. "object"

**Answer:** D. "object"

**Why:** This is a historical JavaScript behavior.

### 520. Which choice accurately describes the behavior?

What is typeof null?

- A. "empty"
- B. "null"
- C. "undefined"
- D. "object"

**Answer:** D. "object"

**Why:** This is a historical JavaScript behavior.

### 521. Which answer is correct?

How should an array be identified?

- A. value.isArray
- B. Array.type(value)
- C. Array.isArray(value)
- D. typeof value === "array"

**Answer:** C. Array.isArray(value)

**Why:** Array.isArray is the reliable test.

### 522. A student is reviewing this concept. Which choice should they select?

How should an array be identified?

- A. value.isArray
- B. typeof value === "array"
- C. Array.type(value)
- D. Array.isArray(value)

**Answer:** D. Array.isArray(value)

**Why:** Array.isArray is the reliable test.

### 523. Which statement best completes the idea?

How should an array be identified?

- A. value.isArray
- B. Array.isArray(value)
- C. typeof value === "array"
- D. Array.type(value)

**Answer:** B. Array.isArray(value)

**Why:** Array.isArray is the reliable test.

### 524. On the exam, which option is the best answer?

How should an array be identified?

- A. Array.isArray(value)
- B. value.isArray
- C. Array.type(value)
- D. typeof value === "array"

**Answer:** A. Array.isArray(value)

**Why:** Array.isArray is the reliable test.

### 525. Which choice accurately describes the behavior?

How should an array be identified?

- A. typeof value === "array"
- B. value.isArray
- C. Array.isArray(value)
- D. Array.type(value)

**Answer:** C. Array.isArray(value)

**Why:** Array.isArray is the reliable test.

### 526. Which answer is correct?

When does ?? use its right side?

- A. When the left side is null or undefined
- B. Whenever the left side is false
- C. Whenever the left side is an empty string
- D. Whenever the left side is 0

**Answer:** A. When the left side is null or undefined

**Why:** Nullish coalescing is narrower than ||.

### 527. A student is reviewing this concept. Which choice should they select?

When does ?? use its right side?

- A. When the left side is null or undefined
- B. Whenever the left side is an empty string
- C. Whenever the left side is 0
- D. Whenever the left side is false

**Answer:** A. When the left side is null or undefined

**Why:** Nullish coalescing is narrower than ||.

### 528. Which statement best completes the idea?

When does ?? use its right side?

- A. Whenever the left side is an empty string
- B. When the left side is null or undefined
- C. Whenever the left side is 0
- D. Whenever the left side is false

**Answer:** B. When the left side is null or undefined

**Why:** Nullish coalescing is narrower than ||.

### 529. On the exam, which option is the best answer?

When does ?? use its right side?

- A. Whenever the left side is false
- B. When the left side is null or undefined
- C. Whenever the left side is 0
- D. Whenever the left side is an empty string

**Answer:** B. When the left side is null or undefined

**Why:** Nullish coalescing is narrower than ||.

### 530. Which choice accurately describes the behavior?

When does ?? use its right side?

- A. Whenever the left side is 0
- B. Whenever the left side is an empty string
- C. Whenever the left side is false
- D. When the left side is null or undefined

**Answer:** D. When the left side is null or undefined

**Why:** Nullish coalescing is narrower than ||.

### 531. Which answer is correct?

When does || use its right side?

- A. Only for null
- B. Only for arrays
- C. When the left side is falsy
- D. Only for undefined

**Answer:** C. When the left side is falsy

**Why:** Falsy includes 0, false, and empty string.

### 532. A student is reviewing this concept. Which choice should they select?

When does || use its right side?

- A. Only for arrays
- B. When the left side is falsy
- C. Only for null
- D. Only for undefined

**Answer:** B. When the left side is falsy

**Why:** Falsy includes 0, false, and empty string.

### 533. Which statement best completes the idea?

When does || use its right side?

- A. Only for arrays
- B. Only for undefined
- C. Only for null
- D. When the left side is falsy

**Answer:** D. When the left side is falsy

**Why:** Falsy includes 0, false, and empty string.

### 534. On the exam, which option is the best answer?

When does || use its right side?

- A. Only for null
- B. When the left side is falsy
- C. Only for arrays
- D. Only for undefined

**Answer:** B. When the left side is falsy

**Why:** Falsy includes 0, false, and empty string.

### 535. Which choice accurately describes the behavior?

When does || use its right side?

- A. Only for undefined
- B. When the left side is falsy
- C. Only for null
- D. Only for arrays

**Answer:** B. When the left side is falsy

**Why:** Falsy includes 0, false, and empty string.

### 536. Which answer is correct?

What syntax creates a template literal?

- A. Single quotes only
- B. Backticks
- C. Double brackets
- D. Parentheses

**Answer:** B. Backticks

**Why:** Template literals use backtick delimiters.

### 537. A student is reviewing this concept. Which choice should they select?

What syntax creates a template literal?

- A. Single quotes only
- B. Double brackets
- C. Parentheses
- D. Backticks

**Answer:** D. Backticks

**Why:** Template literals use backtick delimiters.

### 538. Which statement best completes the idea?

What syntax creates a template literal?

- A. Double brackets
- B. Parentheses
- C. Single quotes only
- D. Backticks

**Answer:** D. Backticks

**Why:** Template literals use backtick delimiters.

### 539. On the exam, which option is the best answer?

What syntax creates a template literal?

- A. Backticks
- B. Parentheses
- C. Double brackets
- D. Single quotes only

**Answer:** A. Backticks

**Why:** Template literals use backtick delimiters.

### 540. Which choice accurately describes the behavior?

What syntax creates a template literal?

- A. Backticks
- B. Parentheses
- C. Double brackets
- D. Single quotes only

**Answer:** A. Backticks

**Why:** Template literals use backtick delimiters.

### 541. Which answer is correct?

What does destructuring do?

- A. Deep clones all objects
- B. Sorts arrays
- C. Serializes JSON
- D. Extracts properties or elements into bindings

**Answer:** D. Extracts properties or elements into bindings

**Why:** Destructuring unpacks values.

### 542. A student is reviewing this concept. Which choice should they select?

What does destructuring do?

- A. Deep clones all objects
- B. Sorts arrays
- C. Serializes JSON
- D. Extracts properties or elements into bindings

**Answer:** D. Extracts properties or elements into bindings

**Why:** Destructuring unpacks values.

### 543. Which statement best completes the idea?

What does destructuring do?

- A. Sorts arrays
- B. Deep clones all objects
- C. Serializes JSON
- D. Extracts properties or elements into bindings

**Answer:** D. Extracts properties or elements into bindings

**Why:** Destructuring unpacks values.

### 544. On the exam, which option is the best answer?

What does destructuring do?

- A. Deep clones all objects
- B. Sorts arrays
- C. Serializes JSON
- D. Extracts properties or elements into bindings

**Answer:** D. Extracts properties or elements into bindings

**Why:** Destructuring unpacks values.

### 545. Which choice accurately describes the behavior?

What does destructuring do?

- A. Sorts arrays
- B. Serializes JSON
- C. Extracts properties or elements into bindings
- D. Deep clones all objects

**Answer:** C. Extracts properties or elements into bindings

**Why:** Destructuring unpacks values.

### 546. Which answer is correct?

What kind of copy does spread syntax create for arrays/objects?

- A. No copy ever
- B. A database copy
- C. A guaranteed deep copy
- D. A shallow copy

**Answer:** D. A shallow copy

**Why:** Nested references remain shared.

### 547. A student is reviewing this concept. Which choice should they select?

What kind of copy does spread syntax create for arrays/objects?

- A. No copy ever
- B. A guaranteed deep copy
- C. A shallow copy
- D. A database copy

**Answer:** C. A shallow copy

**Why:** Nested references remain shared.

### 548. Which statement best completes the idea?

What kind of copy does spread syntax create for arrays/objects?

- A. A database copy
- B. A guaranteed deep copy
- C. A shallow copy
- D. No copy ever

**Answer:** C. A shallow copy

**Why:** Nested references remain shared.

### 549. On the exam, which option is the best answer?

What kind of copy does spread syntax create for arrays/objects?

- A. A database copy
- B. A shallow copy
- C. No copy ever
- D. A guaranteed deep copy

**Answer:** B. A shallow copy

**Why:** Nested references remain shared.

### 550. Which choice accurately describes the behavior?

What kind of copy does spread syntax create for arrays/objects?

- A. A guaranteed deep copy
- B. A shallow copy
- C. A database copy
- D. No copy ever

**Answer:** B. A shallow copy

**Why:** Nested references remain shared.

### 551. Which answer is correct?

What does for...of iterate?

- A. Function parameters
- B. Enumerable property names
- C. Only object keys
- D. Iterable values

**Answer:** D. Iterable values

**Why:** for...of gives values from iterables.

### 552. A student is reviewing this concept. Which choice should they select?

What does for...of iterate?

- A. Only object keys
- B. Function parameters
- C. Iterable values
- D. Enumerable property names

**Answer:** C. Iterable values

**Why:** for...of gives values from iterables.

### 553. Which statement best completes the idea?

What does for...of iterate?

- A. Function parameters
- B. Only object keys
- C. Enumerable property names
- D. Iterable values

**Answer:** D. Iterable values

**Why:** for...of gives values from iterables.

### 554. On the exam, which option is the best answer?

What does for...of iterate?

- A. Enumerable property names
- B. Function parameters
- C. Only object keys
- D. Iterable values

**Answer:** D. Iterable values

**Why:** for...of gives values from iterables.

### 555. Which choice accurately describes the behavior?

What does for...of iterate?

- A. Enumerable property names
- B. Function parameters
- C. Only object keys
- D. Iterable values

**Answer:** D. Iterable values

**Why:** for...of gives values from iterables.

### 556. Which answer is correct?

What does for...in iterate?

- A. Promise results
- B. Enumerable string-keyed property names
- C. Array values only
- D. DOM nodes only

**Answer:** B. Enumerable string-keyed property names

**Why:** The loop includes enumerable string keys inherited from prototypes.

### 557. A student is reviewing this concept. Which choice should they select?

What does for...in iterate?

- A. Promise results
- B. Enumerable string-keyed property names
- C. DOM nodes only
- D. Array values only

**Answer:** B. Enumerable string-keyed property names

**Why:** The loop includes enumerable string keys inherited from prototypes.

### 558. Which statement best completes the idea?

What does for...in iterate?

- A. Array values only
- B. Promise results
- C. Enumerable string-keyed property names
- D. DOM nodes only

**Answer:** C. Enumerable string-keyed property names

**Why:** The loop includes enumerable string keys inherited from prototypes.

### 559. On the exam, which option is the best answer?

What does for...in iterate?

- A. DOM nodes only
- B. Promise results
- C. Array values only
- D. Enumerable string-keyed property names

**Answer:** D. Enumerable string-keyed property names

**Why:** The loop includes enumerable string keys inherited from prototypes.

### 560. Which choice accurately describes the behavior?

What does for...in iterate?

- A. DOM nodes only
- B. Array values only
- C. Promise results
- D. Enumerable string-keyed property names

**Answer:** D. Enumerable string-keyed property names

**Why:** The loop includes enumerable string keys inherited from prototypes.

### 561. Which answer is correct?

What does push do?

- A. Adds to the end of an array
- B. Removes the first item
- C. Finds a value
- D. Transforms every item

**Answer:** A. Adds to the end of an array

**Why:** push appends elements.

### 562. A student is reviewing this concept. Which choice should they select?

What does push do?

- A. Adds to the end of an array
- B. Removes the first item
- C. Transforms every item
- D. Finds a value

**Answer:** A. Adds to the end of an array

**Why:** push appends elements.

### 563. Which statement best completes the idea?

What does push do?

- A. Transforms every item
- B. Finds a value
- C. Adds to the end of an array
- D. Removes the first item

**Answer:** C. Adds to the end of an array

**Why:** push appends elements.

### 564. On the exam, which option is the best answer?

What does push do?

- A. Transforms every item
- B. Adds to the end of an array
- C. Removes the first item
- D. Finds a value

**Answer:** B. Adds to the end of an array

**Why:** push appends elements.

### 565. Which choice accurately describes the behavior?

What does push do?

- A. Removes the first item
- B. Adds to the end of an array
- C. Finds a value
- D. Transforms every item

**Answer:** B. Adds to the end of an array

**Why:** push appends elements.

### 566. Which answer is correct?

What does filter return?

- A. The first match only
- B. The original array always
- C. A new array of matching elements
- D. A boolean only

**Answer:** C. A new array of matching elements

**Why:** filter selects elements.

### 567. A student is reviewing this concept. Which choice should they select?

What does filter return?

- A. The original array always
- B. A new array of matching elements
- C. A boolean only
- D. The first match only

**Answer:** B. A new array of matching elements

**Why:** filter selects elements.

### 568. Which statement best completes the idea?

What does filter return?

- A. A new array of matching elements
- B. A boolean only
- C. The original array always
- D. The first match only

**Answer:** A. A new array of matching elements

**Why:** filter selects elements.

### 569. On the exam, which option is the best answer?

What does filter return?

- A. The first match only
- B. A boolean only
- C. A new array of matching elements
- D. The original array always

**Answer:** C. A new array of matching elements

**Why:** filter selects elements.

### 570. Which choice accurately describes the behavior?

What does filter return?

- A. A new array of matching elements
- B. The original array always
- C. A boolean only
- D. The first match only

**Answer:** A. A new array of matching elements

**Why:** filter selects elements.

### 571. Which answer is correct?

What does map return?

- A. A promise always
- B. No result
- C. A new array of transformed values
- D. The first match

**Answer:** C. A new array of transformed values

**Why:** map transforms each element.

### 572. A student is reviewing this concept. Which choice should they select?

What does map return?

- A. A new array of transformed values
- B. The first match
- C. A promise always
- D. No result

**Answer:** A. A new array of transformed values

**Why:** map transforms each element.

### 573. Which statement best completes the idea?

What does map return?

- A. A promise always
- B. The first match
- C. A new array of transformed values
- D. No result

**Answer:** C. A new array of transformed values

**Why:** map transforms each element.

### 574. On the exam, which option is the best answer?

What does map return?

- A. The first match
- B. No result
- C. A promise always
- D. A new array of transformed values

**Answer:** D. A new array of transformed values

**Why:** map transforms each element.

### 575. Which choice accurately describes the behavior?

What does map return?

- A. No result
- B. A promise always
- C. A new array of transformed values
- D. The first match

**Answer:** C. A new array of transformed values

**Why:** map transforms each element.

### 576. Which answer is correct?

What does find return?

- A. A count
- B. The first matching element
- C. All matching elements
- D. A sorted array

**Answer:** B. The first matching element

**Why:** find returns one element or undefined.

### 577. A student is reviewing this concept. Which choice should they select?

What does find return?

- A. A count
- B. All matching elements
- C. A sorted array
- D. The first matching element

**Answer:** D. The first matching element

**Why:** find returns one element or undefined.

### 578. Which statement best completes the idea?

What does find return?

- A. All matching elements
- B. A count
- C. The first matching element
- D. A sorted array

**Answer:** C. The first matching element

**Why:** find returns one element or undefined.

### 579. On the exam, which option is the best answer?

What does find return?

- A. A sorted array
- B. A count
- C. All matching elements
- D. The first matching element

**Answer:** D. The first matching element

**Why:** find returns one element or undefined.

### 580. Which choice accurately describes the behavior?

What does find return?

- A. A sorted array
- B. A count
- C. The first matching element
- D. All matching elements

**Answer:** C. The first matching element

**Why:** find returns one element or undefined.

### 581. Which answer is correct?

What does some check?

- A. The array length only
- B. Whether none match
- C. Whether any element matches
- D. Whether every element matches

**Answer:** C. Whether any element matches

**Why:** some returns a boolean.

### 582. A student is reviewing this concept. Which choice should they select?

What does some check?

- A. Whether every element matches
- B. Whether none match
- C. Whether any element matches
- D. The array length only

**Answer:** C. Whether any element matches

**Why:** some returns a boolean.

### 583. Which statement best completes the idea?

What does some check?

- A. Whether every element matches
- B. The array length only
- C. Whether none match
- D. Whether any element matches

**Answer:** D. Whether any element matches

**Why:** some returns a boolean.

### 584. On the exam, which option is the best answer?

What does some check?

- A. Whether none match
- B. The array length only
- C. Whether every element matches
- D. Whether any element matches

**Answer:** D. Whether any element matches

**Why:** some returns a boolean.

### 585. Which choice accurately describes the behavior?

What does some check?

- A. Whether every element matches
- B. Whether none match
- C. The array length only
- D. Whether any element matches

**Answer:** D. Whether any element matches

**Why:** some returns a boolean.

### 586. Which answer is correct?

What does `Array.prototype.forEach()` return?

- A. The first element
- B. `undefined`
- C. A new array
- D. A Promise

**Answer:** B. `undefined`

**Why:** The method calls the callback for each visited element and discards its return value.

### 587. A student is reviewing this concept. Which choice should they select?

What does `Array.prototype.forEach()` return?

- A. `undefined`
- B. The first element
- C. A Promise
- D. A new array

**Answer:** A. `undefined`

**Why:** The method calls the callback for each visited element and discards its return value.

### 588. Which statement best completes the idea?

What does `Array.prototype.forEach()` return?

- A. `undefined`
- B. The first element
- C. A new array
- D. A Promise

**Answer:** A. `undefined`

**Why:** The method calls the callback for each visited element and discards its return value.

### 589. On the exam, which option is the best answer?

What does `Array.prototype.forEach()` return?

- A. A new array
- B. A Promise
- C. `undefined`
- D. The first element

**Answer:** C. `undefined`

**Why:** The method calls the callback for each visited element and discards its return value.

### 590. Which choice accurately describes the behavior?

What does `Array.prototype.forEach()` return?

- A. `undefined`
- B. A new array
- C. The first element
- D. A Promise

**Answer:** A. `undefined`

**Why:** The method calls the callback for each visited element and discards its return value.

### 591. Which answer is correct?

When does a default parameter apply?

- A. When the argument is undefined
- B. Whenever the argument is false
- C. Only when omitted from source
- D. Whenever the argument is null

**Answer:** A. When the argument is undefined

**Why:** Explicit null does not trigger a default.

### 592. A student is reviewing this concept. Which choice should they select?

When does a default parameter apply?

- A. Whenever the argument is null
- B. Only when omitted from source
- C. Whenever the argument is false
- D. When the argument is undefined

**Answer:** D. When the argument is undefined

**Why:** Explicit null does not trigger a default.

### 593. Which statement best completes the idea?

When does a default parameter apply?

- A. Whenever the argument is null
- B. When the argument is undefined
- C. Whenever the argument is false
- D. Only when omitted from source

**Answer:** B. When the argument is undefined

**Why:** Explicit null does not trigger a default.

### 594. On the exam, which option is the best answer?

When does a default parameter apply?

- A. Only when omitted from source
- B. Whenever the argument is null
- C. Whenever the argument is false
- D. When the argument is undefined

**Answer:** D. When the argument is undefined

**Why:** Explicit null does not trigger a default.

### 595. Which choice accurately describes the behavior?

When does a default parameter apply?

- A. When the argument is undefined
- B. Whenever the argument is null
- C. Whenever the argument is false
- D. Only when omitted from source

**Answer:** A. When the argument is undefined

**Why:** Explicit null does not trigger a default.

### 596. Which answer is correct?

What does calling an `async function` declared without a generator star return?

- A. A generator only
- B. A plain string
- C. A callback
- D. A Promise

**Answer:** D. A Promise

**Why:** The call returns a promise. A returned value determines its fulfillment, and an uncaught exception rejects it.

### 597. A student is reviewing this concept. Which choice should they select?

What does calling an `async function` declared without a generator star return?

- A. A Promise
- B. A generator only
- C. A plain string
- D. A callback

**Answer:** A. A Promise

**Why:** The call returns a promise. A returned value determines its fulfillment, and an uncaught exception rejects it.

### 598. Which statement best completes the idea?

What does calling an `async function` declared without a generator star return?

- A. A Promise
- B. A plain string
- C. A generator only
- D. A callback

**Answer:** A. A Promise

**Why:** The call returns a promise. A returned value determines its fulfillment, and an uncaught exception rejects it.

### 599. On the exam, which option is the best answer?

What does calling an `async function` declared without a generator star return?

- A. A callback
- B. A generator only
- C. A Promise
- D. A plain string

**Answer:** C. A Promise

**Why:** The call returns a promise. A returned value determines its fulfillment, and an uncaught exception rejects it.

### 600. Which choice accurately describes the behavior?

What does calling an `async function` declared without a generator star return?

- A. A Promise
- B. A callback
- C. A plain string
- D. A generator only

**Answer:** A. A Promise

**Why:** The call returns a promise. A returned value determines its fulfillment, and an uncaught exception rejects it.

### 601. Which answer is correct?

What does Promise.all do if one promise rejects?

- A. It always fulfills
- B. It retries automatically
- C. The combined promise rejects
- D. It ignores the rejection

**Answer:** C. The combined promise rejects

**Why:** All inputs must fulfill.

### 602. A student is reviewing this concept. Which choice should they select?

What does Promise.all do if one promise rejects?

- A. The combined promise rejects
- B. It always fulfills
- C. It retries automatically
- D. It ignores the rejection

**Answer:** A. The combined promise rejects

**Why:** All inputs must fulfill.

### 603. Which statement best completes the idea?

What does Promise.all do if one promise rejects?

- A. It retries automatically
- B. It ignores the rejection
- C. It always fulfills
- D. The combined promise rejects

**Answer:** D. The combined promise rejects

**Why:** All inputs must fulfill.

### 604. On the exam, which option is the best answer?

What does Promise.all do if one promise rejects?

- A. The combined promise rejects
- B. It always fulfills
- C. It ignores the rejection
- D. It retries automatically

**Answer:** A. The combined promise rejects

**Why:** All inputs must fulfill.

### 605. Which choice accurately describes the behavior?

What does Promise.all do if one promise rejects?

- A. It always fulfills
- B. It retries automatically
- C. The combined promise rejects
- D. It ignores the rejection

**Answer:** C. The combined promise rejects

**Why:** All inputs must fulfill.

### 606. Which answer is correct?

What does JSON.parse do?

- A. Formats HTML
- B. Serializes a value
- C. Parses JSON text into a JavaScript value
- D. Runs JavaScript code

**Answer:** C. Parses JSON text into a JavaScript value

**Why:** parse reads JSON text.

### 607. A student is reviewing this concept. Which choice should they select?

What does JSON.parse do?

- A. Serializes a value
- B. Parses JSON text into a JavaScript value
- C. Runs JavaScript code
- D. Formats HTML

**Answer:** B. Parses JSON text into a JavaScript value

**Why:** parse reads JSON text.

### 608. Which statement best completes the idea?

What does JSON.parse do?

- A. Parses JSON text into a JavaScript value
- B. Runs JavaScript code
- C. Formats HTML
- D. Serializes a value

**Answer:** A. Parses JSON text into a JavaScript value

**Why:** parse reads JSON text.

### 609. On the exam, which option is the best answer?

What does JSON.parse do?

- A. Serializes a value
- B. Formats HTML
- C. Runs JavaScript code
- D. Parses JSON text into a JavaScript value

**Answer:** D. Parses JSON text into a JavaScript value

**Why:** parse reads JSON text.

### 610. Which choice accurately describes the behavior?

What does JSON.parse do?

- A. Runs JavaScript code
- B. Formats HTML
- C. Parses JSON text into a JavaScript value
- D. Serializes a value

**Answer:** C. Parses JSON text into a JavaScript value

**Why:** parse reads JSON text.

### 611. Which answer is correct?

For a plain object containing only JSON-compatible data, what does `JSON.stringify` return?

- A. Parses a response
- B. Serializes a JavaScript value to JSON text
- C. Clones deeply
- D. Executes functions

**Answer:** B. Serializes a JavaScript value to JSON text

**Why:** It produces JSON text for this input. At the top level, undefined produces undefined, and an ordinary circular reference causes an exception.

### 612. A student is reviewing this concept. Which choice should they select?

For a plain object containing only JSON-compatible data, what does `JSON.stringify` return?

- A. Parses a response
- B. Serializes a JavaScript value to JSON text
- C. Executes functions
- D. Clones deeply

**Answer:** B. Serializes a JavaScript value to JSON text

**Why:** It produces JSON text for this input. At the top level, undefined produces undefined, and an ordinary circular reference causes an exception.

### 613. Which statement best completes the idea?

For a plain object containing only JSON-compatible data, what does `JSON.stringify` return?

- A. Executes functions
- B. Parses a response
- C. Serializes a JavaScript value to JSON text
- D. Clones deeply

**Answer:** C. Serializes a JavaScript value to JSON text

**Why:** It produces JSON text for this input. At the top level, undefined produces undefined, and an ordinary circular reference causes an exception.

### 614. On the exam, which option is the best answer?

For a plain object containing only JSON-compatible data, what does `JSON.stringify` return?

- A. Serializes a JavaScript value to JSON text
- B. Clones deeply
- C. Parses a response
- D. Executes functions

**Answer:** A. Serializes a JavaScript value to JSON text

**Why:** It produces JSON text for this input. At the top level, undefined produces undefined, and an ordinary circular reference causes an exception.

### 615. Which choice accurately describes the behavior?

For a plain object containing only JSON-compatible data, what does `JSON.stringify` return?

- A. Serializes a JavaScript value to JSON text
- B. Executes functions
- C. Clones deeply
- D. Parses a response

**Answer:** A. Serializes a JavaScript value to JSON text

**Why:** It produces JSON text for this input. At the top level, undefined produces undefined, and an ordinary circular reference causes an exception.

### 616. Which answer is correct?

When several elements match a valid selector, what does `querySelector` return?

- A. Only IDs
- B. A Promise
- C. The first matching element
- D. All matches in an array

**Answer:** C. The first matching element

**Why:** querySelector returns one match or null.

### 617. A student is reviewing this concept. Which choice should they select?

When several elements match a valid selector, what does `querySelector` return?

- A. All matches in an array
- B. A Promise
- C. The first matching element
- D. Only IDs

**Answer:** C. The first matching element

**Why:** querySelector returns one match or null.

### 618. Which statement best completes the idea?

When several elements match a valid selector, what does `querySelector` return?

- A. The first matching element
- B. All matches in an array
- C. Only IDs
- D. A Promise

**Answer:** A. The first matching element

**Why:** querySelector returns one match or null.

### 619. On the exam, which option is the best answer?

When several elements match a valid selector, what does `querySelector` return?

- A. All matches in an array
- B. Only IDs
- C. The first matching element
- D. A Promise

**Answer:** C. The first matching element

**Why:** querySelector returns one match or null.

### 620. Which choice accurately describes the behavior?

When several elements match a valid selector, what does `querySelector` return?

- A. Only IDs
- B. A Promise
- C. All matches in an array
- D. The first matching element

**Answer:** D. The first matching element

**Why:** querySelector returns one match or null.

### 621. Which answer is correct?

In a non-passive listener for a cancelable event, what does `event.preventDefault()` do?

- A. Deletes the event
- B. Stops propagation only
- C. Cancels the browser default action
- D. Stops all event listeners

**Answer:** C. Cancels the browser default action

**Why:** It cancels the default action associated with the event. The event can still bubble.

### 622. A student is reviewing this concept. Which choice should they select?

In a non-passive listener for a cancelable event, what does `event.preventDefault()` do?

- A. Stops all event listeners
- B. Stops propagation only
- C. Cancels the browser default action
- D. Deletes the event

**Answer:** C. Cancels the browser default action

**Why:** It cancels the default action associated with the event. The event can still bubble.

### 623. Which statement best completes the idea?

In a non-passive listener for a cancelable event, what does `event.preventDefault()` do?

- A. Deletes the event
- B. Cancels the browser default action
- C. Stops propagation only
- D. Stops all event listeners

**Answer:** B. Cancels the browser default action

**Why:** It cancels the default action associated with the event. The event can still bubble.

### 624. On the exam, which option is the best answer?

In a non-passive listener for a cancelable event, what does `event.preventDefault()` do?

- A. Stops all event listeners
- B. Stops propagation only
- C. Deletes the event
- D. Cancels the browser default action

**Answer:** D. Cancels the browser default action

**Why:** It cancels the default action associated with the event. The event can still bubble.

### 625. Which choice accurately describes the behavior?

In a non-passive listener for a cancelable event, what does `event.preventDefault()` do?

- A. Deletes the event
- B. Stops all event listeners
- C. Stops propagation only
- D. Cancels the browser default action

**Answer:** D. Cancels the browser default action

**Why:** It cancels the default action associated with the event. The event can still bubble.

## HTML and accessibility

### 626. Which answer is correct?

Where should metadata, stylesheet links, and title go?

- A. The head element
- B. The footer
- C. A figure
- D. The body only

**Answer:** A. The head element

**Why:** Document metadata belongs in head.

### 627. A student is reviewing this concept. Which choice should they select?

Where should metadata, stylesheet links, and title go?

- A. The footer
- B. The head element
- C. A figure
- D. The body only

**Answer:** B. The head element

**Why:** Document metadata belongs in head.

### 628. Which statement best completes the idea?

Where should metadata, stylesheet links, and title go?

- A. A figure
- B. The body only
- C. The footer
- D. The head element

**Answer:** D. The head element

**Why:** Document metadata belongs in head.

### 629. On the exam, which option is the best answer?

Where should metadata, stylesheet links, and title go?

- A. The footer
- B. The body only
- C. The head element
- D. A figure

**Answer:** C. The head element

**Why:** Document metadata belongs in head.

### 630. Which choice accurately describes the behavior?

Where should metadata, stylesheet links, and title go?

- A. The head element
- B. The body only
- C. The footer
- D. A figure

**Answer:** A. The head element

**Why:** Document metadata belongs in head.

### 631. Which answer is correct?

Which element represents the main page content?

- A. main
- B. span
- C. aside only
- D. title

**Answer:** A. main

**Why:** main is semantic page content.

### 632. A student is reviewing this concept. Which choice should they select?

Which element represents the main page content?

- A. title
- B. span
- C. main
- D. aside only

**Answer:** C. main

**Why:** main is semantic page content.

### 633. Which statement best completes the idea?

Which element represents the main page content?

- A. span
- B. title
- C. aside only
- D. main

**Answer:** D. main

**Why:** main is semantic page content.

### 634. On the exam, which option is the best answer?

Which element represents the main page content?

- A. main
- B. aside only
- C. title
- D. span

**Answer:** A. main

**Why:** main is semantic page content.

### 635. Which choice accurately describes the behavior?

Which element represents the main page content?

- A. main
- B. span
- C. aside only
- D. title

**Answer:** A. main

**Why:** main is semantic page content.

### 636. Which answer is correct?

How many appropriate page-level h1 elements should a document generally have?

- A. Unlimited required h1s
- B. One per paragraph
- C. None
- D. One

**Answer:** D. One

**Why:** Use one appropriate page-level h1.

### 637. A student is reviewing this concept. Which choice should they select?

How many appropriate page-level h1 elements should a document generally have?

- A. One per paragraph
- B. None
- C. One
- D. Unlimited required h1s

**Answer:** C. One

**Why:** Use one appropriate page-level h1.

### 638. Which statement best completes the idea?

How many appropriate page-level h1 elements should a document generally have?

- A. One per paragraph
- B. Unlimited required h1s
- C. None
- D. One

**Answer:** D. One

**Why:** Use one appropriate page-level h1.

### 639. On the exam, which option is the best answer?

How many appropriate page-level h1 elements should a document generally have?

- A. Unlimited required h1s
- B. One per paragraph
- C. None
- D. One

**Answer:** D. One

**Why:** Use one appropriate page-level h1.

### 640. Which choice accurately describes the behavior?

How many appropriate page-level h1 elements should a document generally have?

- A. One per paragraph
- B. None
- C. One
- D. Unlimited required h1s

**Answer:** C. One

**Why:** Use one appropriate page-level h1.

### 641. Which answer is correct?

What does an a element with href create?

- A. A table row
- B. A link
- C. A form control
- D. A heading

**Answer:** B. A link

**Why:** href gives the anchor a destination.

### 642. A student is reviewing this concept. Which choice should they select?

What does an a element with href create?

- A. A link
- B. A heading
- C. A table row
- D. A form control

**Answer:** A. A link

**Why:** href gives the anchor a destination.

### 643. Which statement best completes the idea?

What does an a element with href create?

- A. A link
- B. A table row
- C. A heading
- D. A form control

**Answer:** A. A link

**Why:** href gives the anchor a destination.

### 644. On the exam, which option is the best answer?

What does an a element with href create?

- A. A heading
- B. A link
- C. A form control
- D. A table row

**Answer:** B. A link

**Why:** href gives the anchor a destination.

### 645. Which choice accurately describes the behavior?

What does an a element with href create?

- A. A table row
- B. A form control
- C. A link
- D. A heading

**Answer:** C. A link

**Why:** href gives the anchor a destination.

### 646. Which answer is correct?

What does a fragment such as #details do?

- A. Links to an element with that ID on the same page
- B. Downloads CSS
- C. Creates a new origin
- D. Submits a form

**Answer:** A. Links to an element with that ID on the same page

**Why:** Fragments target document IDs.

### 647. A student is reviewing this concept. Which choice should they select?

What does a fragment such as #details do?

- A. Creates a new origin
- B. Links to an element with that ID on the same page
- C. Downloads CSS
- D. Submits a form

**Answer:** B. Links to an element with that ID on the same page

**Why:** Fragments target document IDs.

### 648. Which statement best completes the idea?

What does a fragment such as #details do?

- A. Links to an element with that ID on the same page
- B. Creates a new origin
- C. Submits a form
- D. Downloads CSS

**Answer:** A. Links to an element with that ID on the same page

**Why:** Fragments target document IDs.

### 649. On the exam, which option is the best answer?

What does a fragment such as #details do?

- A. Downloads CSS
- B. Submits a form
- C. Creates a new origin
- D. Links to an element with that ID on the same page

**Answer:** D. Links to an element with that ID on the same page

**Why:** Fragments target document IDs.

### 650. Which choice accurately describes the behavior?

What does a fragment such as #details do?

- A. Submits a form
- B. Downloads CSS
- C. Links to an element with that ID on the same page
- D. Creates a new origin

**Answer:** C. Links to an element with that ID on the same page

**Why:** Fragments target document IDs.

### 651. Which answer is correct?

What requirement applies to IDs?

- A. They must be numeric
- B. They must match class names
- C. They can repeat freely
- D. Each ID value must be unique within its element tree

**Answer:** D. Each ID value must be unique within its element tree

**Why:** For a typical HTML document without shadow trees, each ID must be unique across the document.

### 652. A student is reviewing this concept. Which choice should they select?

What requirement applies to IDs?

- A. They must be numeric
- B. They must match class names
- C. They can repeat freely
- D. Each ID value must be unique within its element tree

**Answer:** D. Each ID value must be unique within its element tree

**Why:** For a typical HTML document without shadow trees, each ID must be unique across the document.

### 653. Which statement best completes the idea?

What requirement applies to IDs?

- A. They must be numeric
- B. They must match class names
- C. They can repeat freely
- D. Each ID value must be unique within its element tree

**Answer:** D. Each ID value must be unique within its element tree

**Why:** For a typical HTML document without shadow trees, each ID must be unique across the document.

### 654. On the exam, which option is the best answer?

What requirement applies to IDs?

- A. They must be numeric
- B. Each ID value must be unique within its element tree
- C. They must match class names
- D. They can repeat freely

**Answer:** B. Each ID value must be unique within its element tree

**Why:** For a typical HTML document without shadow trees, each ID must be unique across the document.

### 655. Which choice accurately describes the behavior?

What requirement applies to IDs?

- A. They must match class names
- B. They can repeat freely
- C. They must be numeric
- D. Each ID value must be unique within its element tree

**Answer:** D. Each ID value must be unique within its element tree

**Why:** For a typical HTML document without shadow trees, each ID must be unique across the document.

### 656. Which answer is correct?

Which list is for an unordered collection?

- A. ol
- B. dl
- C. ul
- D. caption

**Answer:** C. ul

**Why:** ul represents unordered lists.

### 657. A student is reviewing this concept. Which choice should they select?

Which list is for an unordered collection?

- A. dl
- B. ol
- C. caption
- D. ul

**Answer:** D. ul

**Why:** ul represents unordered lists.

### 658. Which statement best completes the idea?

Which list is for an unordered collection?

- A. dl
- B. ol
- C. ul
- D. caption

**Answer:** C. ul

**Why:** ul represents unordered lists.

### 659. On the exam, which option is the best answer?

Which list is for an unordered collection?

- A. caption
- B. dl
- C. ol
- D. ul

**Answer:** D. ul

**Why:** ul represents unordered lists.

### 660. Which choice accurately describes the behavior?

Which list is for an unordered collection?

- A. dl
- B. ol
- C. ul
- D. caption

**Answer:** C. ul

**Why:** ul represents unordered lists.

### 661. Which answer is correct?

Which list is for an ordered sequence?

- A. fieldset
- B. ul
- C. ol
- D. figure

**Answer:** C. ol

**Why:** ol represents ordered lists.

### 662. A student is reviewing this concept. Which choice should they select?

Which list is for an ordered sequence?

- A. fieldset
- B. ul
- C. ol
- D. figure

**Answer:** C. ol

**Why:** ol represents ordered lists.

### 663. Which statement best completes the idea?

Which list is for an ordered sequence?

- A. ol
- B. figure
- C. fieldset
- D. ul

**Answer:** A. ol

**Why:** ol represents ordered lists.

### 664. On the exam, which option is the best answer?

Which list is for an ordered sequence?

- A. fieldset
- B. ul
- C. figure
- D. ol

**Answer:** D. ol

**Why:** ol represents ordered lists.

### 665. Which choice accurately describes the behavior?

Which list is for an ordered sequence?

- A. ul
- B. figure
- C. fieldset
- D. ol

**Answer:** D. ol

**Why:** ol represents ordered lists.

### 666. Which answer is correct?

Which elements form a description list?

- A. ul, li, p
- B. table, tr, td
- C. dl, dt, and dd
- D. form, label, input

**Answer:** C. dl, dt, and dd

**Why:** dl groups terms and descriptions.

### 667. A student is reviewing this concept. Which choice should they select?

Which elements form a description list?

- A. ul, li, p
- B. form, label, input
- C. dl, dt, and dd
- D. table, tr, td

**Answer:** C. dl, dt, and dd

**Why:** dl groups terms and descriptions.

### 668. Which statement best completes the idea?

Which elements form a description list?

- A. form, label, input
- B. table, tr, td
- C. ul, li, p
- D. dl, dt, and dd

**Answer:** D. dl, dt, and dd

**Why:** dl groups terms and descriptions.

### 669. On the exam, which option is the best answer?

Which elements form a description list?

- A. form, label, input
- B. ul, li, p
- C. dl, dt, and dd
- D. table, tr, td

**Answer:** C. dl, dt, and dd

**Why:** dl groups terms and descriptions.

### 670. Which choice accurately describes the behavior?

Which elements form a description list?

- A. dl, dt, and dd
- B. form, label, input
- C. table, tr, td
- D. ul, li, p

**Answer:** A. dl, dt, and dd

**Why:** dl groups terms and descriptions.

### 671. Which answer is correct?

What does the HTML `figure` element represent?

- A. Only a form
- B. A database table
- C. Self-contained content, optionally captioned with `figcaption`
- D. Only navigation

**Answer:** C. Self-contained content, optionally captioned with `figcaption`

**Why:** A figure can contain a diagram, photo, code listing, or other self-contained material.

### 672. A student is reviewing this concept. Which choice should they select?

What does the HTML `figure` element represent?

- A. A database table
- B. Only a form
- C. Self-contained content, optionally captioned with `figcaption`
- D. Only navigation

**Answer:** C. Self-contained content, optionally captioned with `figcaption`

**Why:** A figure can contain a diagram, photo, code listing, or other self-contained material.

### 673. Which statement best completes the idea?

What does the HTML `figure` element represent?

- A. Only navigation
- B. Self-contained content, optionally captioned with `figcaption`
- C. Only a form
- D. A database table

**Answer:** B. Self-contained content, optionally captioned with `figcaption`

**Why:** A figure can contain a diagram, photo, code listing, or other self-contained material.

### 674. On the exam, which option is the best answer?

What does the HTML `figure` element represent?

- A. Only navigation
- B. A database table
- C. Only a form
- D. Self-contained content, optionally captioned with `figcaption`

**Answer:** D. Self-contained content, optionally captioned with `figcaption`

**Why:** A figure can contain a diagram, photo, code listing, or other self-contained material.

### 675. Which choice accurately describes the behavior?

What does the HTML `figure` element represent?

- A. Only a form
- B. Self-contained content, optionally captioned with `figcaption`
- C. A database table
- D. Only navigation

**Answer:** B. Self-contained content, optionally captioned with `figcaption`

**Why:** A figure can contain a diagram, photo, code listing, or other self-contained material.

### 676. Which answer is correct?

What does th communicate in a table?

- A. A paragraph
- B. An image alternative
- C. A table header cell
- D. A form action

**Answer:** C. A table header cell

**Why:** th marks header cells.

### 677. A student is reviewing this concept. Which choice should they select?

What does th communicate in a table?

- A. A table header cell
- B. A paragraph
- C. An image alternative
- D. A form action

**Answer:** A. A table header cell

**Why:** th marks header cells.

### 678. Which statement best completes the idea?

What does th communicate in a table?

- A. A paragraph
- B. An image alternative
- C. A form action
- D. A table header cell

**Answer:** D. A table header cell

**Why:** th marks header cells.

### 679. On the exam, which option is the best answer?

What does th communicate in a table?

- A. An image alternative
- B. A form action
- C. A paragraph
- D. A table header cell

**Answer:** D. A table header cell

**Why:** th marks header cells.

### 680. Which choice accurately describes the behavior?

What does th communicate in a table?

- A. A table header cell
- B. A paragraph
- C. A form action
- D. An image alternative

**Answer:** A. A table header cell

**Why:** th marks header cells.

### 681. Which answer is correct?

What does scope help express?

- A. Header relationships in a table
- B. CSS priority
- C. HTTP caching
- D. Image loading

**Answer:** A. Header relationships in a table

**Why:** scope associates headers with rows or columns.

### 682. A student is reviewing this concept. Which choice should they select?

What does scope help express?

- A. Header relationships in a table
- B. HTTP caching
- C. Image loading
- D. CSS priority

**Answer:** A. Header relationships in a table

**Why:** scope associates headers with rows or columns.

### 683. Which statement best completes the idea?

What does scope help express?

- A. Header relationships in a table
- B. HTTP caching
- C. Image loading
- D. CSS priority

**Answer:** A. Header relationships in a table

**Why:** scope associates headers with rows or columns.

### 684. On the exam, which option is the best answer?

What does scope help express?

- A. Header relationships in a table
- B. CSS priority
- C. HTTP caching
- D. Image loading

**Answer:** A. Header relationships in a table

**Why:** scope associates headers with rows or columns.

### 685. Which choice accurately describes the behavior?

What does scope help express?

- A. HTTP caching
- B. Header relationships in a table
- C. CSS priority
- D. Image loading

**Answer:** B. Header relationships in a table

**Why:** scope associates headers with rows or columns.

### 686. Which answer is correct?

What does meaningful alt text provide?

- A. A text alternative for an informative image
- B. A filename
- C. A CSS class
- D. A tooltip only

**Answer:** A. A text alternative for an informative image

**Why:** Alt text conveys image meaning.

### 687. A student is reviewing this concept. Which choice should they select?

What does meaningful alt text provide?

- A. A CSS class
- B. A tooltip only
- C. A filename
- D. A text alternative for an informative image

**Answer:** D. A text alternative for an informative image

**Why:** Alt text conveys image meaning.

### 688. Which statement best completes the idea?

What does meaningful alt text provide?

- A. A text alternative for an informative image
- B. A CSS class
- C. A filename
- D. A tooltip only

**Answer:** A. A text alternative for an informative image

**Why:** Alt text conveys image meaning.

### 689. On the exam, which option is the best answer?

What does meaningful alt text provide?

- A. A CSS class
- B. A text alternative for an informative image
- C. A tooltip only
- D. A filename

**Answer:** B. A text alternative for an informative image

**Why:** Alt text conveys image meaning.

### 690. Which choice accurately describes the behavior?

What does meaningful alt text provide?

- A. A CSS class
- B. A tooltip only
- C. A filename
- D. A text alternative for an informative image

**Answer:** D. A text alternative for an informative image

**Why:** Alt text conveys image meaning.

### 691. Which answer is correct?

What alt value is appropriate for a decorative image?

- A. title only
- B. alt=""
- C. No alt attribute ever
- D. alt="decorative image" always

**Answer:** B. alt=""

**Why:** Empty alt hides decorative content from screen readers.

### 692. A student is reviewing this concept. Which choice should they select?

What alt value is appropriate for a decorative image?

- A. alt="decorative image" always
- B. title only
- C. alt=""
- D. No alt attribute ever

**Answer:** C. alt=""

**Why:** Empty alt hides decorative content from screen readers.

### 693. Which statement best completes the idea?

What alt value is appropriate for a decorative image?

- A. title only
- B. No alt attribute ever
- C. alt=""
- D. alt="decorative image" always

**Answer:** C. alt=""

**Why:** Empty alt hides decorative content from screen readers.

### 694. On the exam, which option is the best answer?

What alt value is appropriate for a decorative image?

- A. No alt attribute ever
- B. title only
- C. alt=""
- D. alt="decorative image" always

**Answer:** C. alt=""

**Why:** Empty alt hides decorative content from screen readers.

### 695. Which choice accurately describes the behavior?

What alt value is appropriate for a decorative image?

- A. alt="decorative image" always
- B. title only
- C. alt=""
- D. No alt attribute ever

**Answer:** C. alt=""

**Why:** Empty alt hides decorative content from screen readers.

### 696. Which answer is correct?

Why is title not a substitute for alt?

- A. Title is not a reliable text alternative
- B. Title is only for tables
- C. Title is always hidden from browsers
- D. Title changes the image pixels

**Answer:** A. Title is not a reliable text alternative

**Why:** Informative images need alt.

### 697. A student is reviewing this concept. Which choice should they select?

Why is title not a substitute for alt?

- A. Title is always hidden from browsers
- B. Title changes the image pixels
- C. Title is only for tables
- D. Title is not a reliable text alternative

**Answer:** D. Title is not a reliable text alternative

**Why:** Informative images need alt.

### 698. Which statement best completes the idea?

Why is title not a substitute for alt?

- A. Title changes the image pixels
- B. Title is always hidden from browsers
- C. Title is not a reliable text alternative
- D. Title is only for tables

**Answer:** C. Title is not a reliable text alternative

**Why:** Informative images need alt.

### 699. On the exam, which option is the best answer?

Why is title not a substitute for alt?

- A. Title is only for tables
- B. Title is not a reliable text alternative
- C. Title changes the image pixels
- D. Title is always hidden from browsers

**Answer:** B. Title is not a reliable text alternative

**Why:** Informative images need alt.

### 700. Which choice accurately describes the behavior?

Why is title not a substitute for alt?

- A. Title is always hidden from browsers
- B. Title is not a reliable text alternative
- C. Title changes the image pixels
- D. Title is only for tables

**Answer:** B. Title is not a reliable text alternative

**Why:** Informative images need alt.

### 701. Which answer is correct?

Which pair of attributes explicitly associates a visible label with a labelable control?

- A. Placeholder text only
- B. Matching label for and control id
- C. Matching class names only
- D. The same name attribute only

**Answer:** B. Matching label for and control id

**Why:** The label’s for value matches the control’s id. Nesting a labelable control in its label can also associate them.

### 702. A student is reviewing this concept. Which choice should they select?

Which pair of attributes explicitly associates a visible label with a labelable control?

- A. Matching label for and control id
- B. The same name attribute only
- C. Placeholder text only
- D. Matching class names only

**Answer:** A. Matching label for and control id

**Why:** The label’s for value matches the control’s id. Nesting a labelable control in its label can also associate them.

### 703. Which statement best completes the idea?

Which pair of attributes explicitly associates a visible label with a labelable control?

- A. Matching label for and control id
- B. The same name attribute only
- C. Matching class names only
- D. Placeholder text only

**Answer:** A. Matching label for and control id

**Why:** The label’s for value matches the control’s id. Nesting a labelable control in its label can also associate them.

### 704. On the exam, which option is the best answer?

Which pair of attributes explicitly associates a visible label with a labelable control?

- A. Placeholder text only
- B. Matching class names only
- C. The same name attribute only
- D. Matching label for and control id

**Answer:** D. Matching label for and control id

**Why:** The label’s for value matches the control’s id. Nesting a labelable control in its label can also associate them.

### 705. Which choice accurately describes the behavior?

Which pair of attributes explicitly associates a visible label with a labelable control?

- A. Placeholder text only
- B. The same name attribute only
- C. Matching label for and control id
- D. Matching class names only

**Answer:** C. Matching label for and control id

**Why:** The label’s for value matches the control’s id. Nesting a labelable control in its label can also associate them.

### 706. Which answer is correct?

Is a placeholder a reliable label replacement?

- A. Only on mobile
- B. Only for screen readers
- C. Yes, always
- D. No

**Answer:** D. No

**Why:** Placeholders disappear and do not replace labels.

### 707. A student is reviewing this concept. Which choice should they select?

Is a placeholder a reliable label replacement?

- A. Only on mobile
- B. Only for screen readers
- C. Yes, always
- D. No

**Answer:** D. No

**Why:** Placeholders disappear and do not replace labels.

### 708. Which statement best completes the idea?

Is a placeholder a reliable label replacement?

- A. No
- B. Yes, always
- C. Only on mobile
- D. Only for screen readers

**Answer:** A. No

**Why:** Placeholders disappear and do not replace labels.

### 709. On the exam, which option is the best answer?

Is a placeholder a reliable label replacement?

- A. No
- B. Only for screen readers
- C. Only on mobile
- D. Yes, always

**Answer:** A. No

**Why:** Placeholders disappear and do not replace labels.

### 710. Which choice accurately describes the behavior?

Is a placeholder a reliable label replacement?

- A. Only for screen readers
- B. Only on mobile
- C. Yes, always
- D. No

**Answer:** D. No

**Why:** Placeholders disappear and do not replace labels.

### 711. Which answer is correct?

On a text input, what constraint does `required` impose?

- A. Image compression
- B. Server authentication
- C. The field must have a value to pass native constraint validation
- D. CSS grid

**Answer:** C. The field must have a value to pass native constraint validation

**Why:** An empty required text input has a valueMissing validity error.

### 712. A student is reviewing this concept. Which choice should they select?

On a text input, what constraint does `required` impose?

- A. Image compression
- B. The field must have a value to pass native constraint validation
- C. CSS grid
- D. Server authentication

**Answer:** B. The field must have a value to pass native constraint validation

**Why:** An empty required text input has a valueMissing validity error.

### 713. Which statement best completes the idea?

On a text input, what constraint does `required` impose?

- A. Image compression
- B. Server authentication
- C. The field must have a value to pass native constraint validation
- D. CSS grid

**Answer:** C. The field must have a value to pass native constraint validation

**Why:** An empty required text input has a valueMissing validity error.

### 714. On the exam, which option is the best answer?

On a text input, what constraint does `required` impose?

- A. Server authentication
- B. CSS grid
- C. The field must have a value to pass native constraint validation
- D. Image compression

**Answer:** C. The field must have a value to pass native constraint validation

**Why:** An empty required text input has a valueMissing validity error.

### 715. Which choice accurately describes the behavior?

On a text input, what constraint does `required` impose?

- A. CSS grid
- B. Image compression
- C. The field must have a value to pass native constraint validation
- D. Server authentication

**Answer:** C. The field must have a value to pass native constraint validation

**Why:** An empty required text input has a valueMissing validity error.

### 716. Which answer is correct?

What does form method select?

- A. The table scope
- B. The HTTP method used for submission
- C. The input keyboard
- D. The page language

**Answer:** B. The HTTP method used for submission

**Why:** method chooses submission semantics.

### 717. A student is reviewing this concept. Which choice should they select?

What does form method select?

- A. The page language
- B. The table scope
- C. The input keyboard
- D. The HTTP method used for submission

**Answer:** D. The HTTP method used for submission

**Why:** method chooses submission semantics.

### 718. Which statement best completes the idea?

What does form method select?

- A. The input keyboard
- B. The page language
- C. The HTTP method used for submission
- D. The table scope

**Answer:** C. The HTTP method used for submission

**Why:** method chooses submission semantics.

### 719. On the exam, which option is the best answer?

What does form method select?

- A. The table scope
- B. The HTTP method used for submission
- C. The input keyboard
- D. The page language

**Answer:** B. The HTTP method used for submission

**Why:** method chooses submission semantics.

### 720. Which choice accurately describes the behavior?

What does form method select?

- A. The table scope
- B. The HTTP method used for submission
- C. The input keyboard
- D. The page language

**Answer:** B. The HTTP method used for submission

**Why:** method chooses submission semantics.

### 721. Which answer is correct?

What does form action specify?

- A. The form label
- B. The submission destination
- C. The input type
- D. The CSS file

**Answer:** B. The submission destination

**Why:** action supplies the target URL.

### 722. A student is reviewing this concept. Which choice should they select?

What does form action specify?

- A. The submission destination
- B. The form label
- C. The input type
- D. The CSS file

**Answer:** A. The submission destination

**Why:** action supplies the target URL.

### 723. Which statement best completes the idea?

What does form action specify?

- A. The form label
- B. The CSS file
- C. The submission destination
- D. The input type

**Answer:** C. The submission destination

**Why:** action supplies the target URL.

### 724. On the exam, which option is the best answer?

What does form action specify?

- A. The form label
- B. The input type
- C. The CSS file
- D. The submission destination

**Answer:** D. The submission destination

**Why:** action supplies the target URL.

### 725. Which choice accurately describes the behavior?

What does form action specify?

- A. The input type
- B. The CSS file
- C. The submission destination
- D. The form label

**Answer:** C. The submission destination

**Why:** action supplies the target URL.

### 726. Which answer is correct?

Which button type avoids submitting its containing form?

- A. type="button"
- B. type="form"
- C. type="submit"
- D. type="cancel-submit"

**Answer:** A. type="button"

**Why:** A plain button inside a form can otherwise submit by default.

### 727. A student is reviewing this concept. Which choice should they select?

Which button type avoids submitting its containing form?

- A. type="form"
- B. type="button"
- C. type="cancel-submit"
- D. type="submit"

**Answer:** B. type="button"

**Why:** A plain button inside a form can otherwise submit by default.

### 728. Which statement best completes the idea?

Which button type avoids submitting its containing form?

- A. type="form"
- B. type="cancel-submit"
- C. type="submit"
- D. type="button"

**Answer:** D. type="button"

**Why:** A plain button inside a form can otherwise submit by default.

### 729. On the exam, which option is the best answer?

Which button type avoids submitting its containing form?

- A. type="button"
- B. type="submit"
- C. type="cancel-submit"
- D. type="form"

**Answer:** A. type="button"

**Why:** A plain button inside a form can otherwise submit by default.

### 730. Which choice accurately describes the behavior?

Which button type avoids submitting its containing form?

- A. type="cancel-submit"
- B. type="form"
- C. type="submit"
- D. type="button"

**Answer:** D. type="button"

**Why:** A plain button inside a form can otherwise submit by default.

### 731. Which answer is correct?

What do fieldset and legend do?

- A. Add HTTP headers
- B. Group related controls and name the group
- C. Load scripts
- D. Create a table

**Answer:** B. Group related controls and name the group

**Why:** They provide meaningful form grouping.

### 732. A student is reviewing this concept. Which choice should they select?

What do fieldset and legend do?

- A. Create a table
- B. Add HTTP headers
- C. Load scripts
- D. Group related controls and name the group

**Answer:** D. Group related controls and name the group

**Why:** They provide meaningful form grouping.

### 733. Which statement best completes the idea?

What do fieldset and legend do?

- A. Load scripts
- B. Add HTTP headers
- C. Create a table
- D. Group related controls and name the group

**Answer:** D. Group related controls and name the group

**Why:** They provide meaningful form grouping.

### 734. On the exam, which option is the best answer?

What do fieldset and legend do?

- A. Add HTTP headers
- B. Group related controls and name the group
- C. Load scripts
- D. Create a table

**Answer:** B. Group related controls and name the group

**Why:** They provide meaningful form grouping.

### 735. Which choice accurately describes the behavior?

What do fieldset and legend do?

- A. Group related controls and name the group
- B. Load scripts
- C. Add HTTP headers
- D. Create a table

**Answer:** A. Group related controls and name the group

**Why:** They provide meaningful form grouping.

### 736. Which answer is correct?

What does inputmode provide?

- A. Validation of the value
- B. An HTTP method
- C. A required label
- D. A hint about a suitable virtual keyboard

**Answer:** D. A hint about a suitable virtual keyboard

**Why:** inputmode hints; it does not validate.

### 737. A student is reviewing this concept. Which choice should they select?

What does inputmode provide?

- A. A required label
- B. Validation of the value
- C. An HTTP method
- D. A hint about a suitable virtual keyboard

**Answer:** D. A hint about a suitable virtual keyboard

**Why:** inputmode hints; it does not validate.

### 738. Which statement best completes the idea?

What does inputmode provide?

- A. A hint about a suitable virtual keyboard
- B. Validation of the value
- C. An HTTP method
- D. A required label

**Answer:** A. A hint about a suitable virtual keyboard

**Why:** inputmode hints; it does not validate.

### 739. On the exam, which option is the best answer?

What does inputmode provide?

- A. An HTTP method
- B. Validation of the value
- C. A hint about a suitable virtual keyboard
- D. A required label

**Answer:** C. A hint about a suitable virtual keyboard

**Why:** inputmode hints; it does not validate.

### 740. Which choice accurately describes the behavior?

What does inputmode provide?

- A. An HTTP method
- B. Validation of the value
- C. A required label
- D. A hint about a suitable virtual keyboard

**Answer:** D. A hint about a suitable virtual keyboard

**Why:** inputmode hints; it does not validate.

### 741. Which answer is correct?

What does details with summary provide?

- A. A table header
- B. A form action
- C. A disclosure component
- D. A script loader

**Answer:** C. A disclosure component

**Why:** summary labels the expandable details.

### 742. A student is reviewing this concept. Which choice should they select?

What does details with summary provide?

- A. A disclosure component
- B. A form action
- C. A table header
- D. A script loader

**Answer:** A. A disclosure component

**Why:** summary labels the expandable details.

### 743. Which statement best completes the idea?

What does details with summary provide?

- A. A table header
- B. A script loader
- C. A form action
- D. A disclosure component

**Answer:** D. A disclosure component

**Why:** summary labels the expandable details.

### 744. On the exam, which option is the best answer?

What does details with summary provide?

- A. A table header
- B. A script loader
- C. A form action
- D. A disclosure component

**Answer:** D. A disclosure component

**Why:** summary labels the expandable details.

### 745. Which choice accurately describes the behavior?

What does details with summary provide?

- A. A table header
- B. A form action
- C. A disclosure component
- D. A script loader

**Answer:** C. A disclosure component

**Why:** summary labels the expandable details.

### 746. Which answer is correct?

What does lang on html help with?

- A. HTTP redirects
- B. CSS specificity
- C. Database indexing
- D. Assistive technologies identifying the page language

**Answer:** D. Assistive technologies identifying the page language

**Why:** The language metadata improves pronunciation and interpretation.

### 747. A student is reviewing this concept. Which choice should they select?

What does lang on html help with?

- A. Database indexing
- B. HTTP redirects
- C. Assistive technologies identifying the page language
- D. CSS specificity

**Answer:** C. Assistive technologies identifying the page language

**Why:** The language metadata improves pronunciation and interpretation.

### 748. Which statement best completes the idea?

What does lang on html help with?

- A. CSS specificity
- B. Database indexing
- C. HTTP redirects
- D. Assistive technologies identifying the page language

**Answer:** D. Assistive technologies identifying the page language

**Why:** The language metadata improves pronunciation and interpretation.

### 749. On the exam, which option is the best answer?

What does lang on html help with?

- A. HTTP redirects
- B. CSS specificity
- C. Database indexing
- D. Assistive technologies identifying the page language

**Answer:** D. Assistive technologies identifying the page language

**Why:** The language metadata improves pronunciation and interpretation.

### 750. Which choice accurately describes the behavior?

What does lang on html help with?

- A. Assistive technologies identifying the page language
- B. Database indexing
- C. HTTP redirects
- D. CSS specificity

**Answer:** A. Assistive technologies identifying the page language

**Why:** The language metadata improves pronunciation and interpretation.

## CSS layout and selectors

### 751. Which answer is correct?

What does .card select?

- A. All card descendants only
- B. The card ID only
- C. Every element
- D. Elements with the card class

**Answer:** D. Elements with the card class

**Why:** A dot selector targets a class.

### 752. A student is reviewing this concept. Which choice should they select?

What does .card select?

- A. The card ID only
- B. Elements with the card class
- C. All card descendants only
- D. Every element

**Answer:** B. Elements with the card class

**Why:** A dot selector targets a class.

### 753. Which statement best completes the idea?

What does .card select?

- A. Every element
- B. The card ID only
- C. All card descendants only
- D. Elements with the card class

**Answer:** D. Elements with the card class

**Why:** A dot selector targets a class.

### 754. On the exam, which option is the best answer?

What does .card select?

- A. The card ID only
- B. Every element
- C. Elements with the card class
- D. All card descendants only

**Answer:** C. Elements with the card class

**Why:** A dot selector targets a class.

### 755. Which choice accurately describes the behavior?

What does .card select?

- A. Elements with the card class
- B. The card ID only
- C. Every element
- D. All card descendants only

**Answer:** A. Elements with the card class

**Why:** A dot selector targets a class.

### 756. Which answer is correct?

What does #card select?

- A. The element with the card ID
- B. Every card class
- C. Only links
- D. All descendants

**Answer:** A. The element with the card ID

**Why:** A hash selector targets an ID.

### 757. A student is reviewing this concept. Which choice should they select?

What does #card select?

- A. All descendants
- B. The element with the card ID
- C. Every card class
- D. Only links

**Answer:** B. The element with the card ID

**Why:** A hash selector targets an ID.

### 758. Which statement best completes the idea?

What does #card select?

- A. Only links
- B. Every card class
- C. The element with the card ID
- D. All descendants

**Answer:** C. The element with the card ID

**Why:** A hash selector targets an ID.

### 759. On the exam, which option is the best answer?

What does #card select?

- A. The element with the card ID
- B. Every card class
- C. Only links
- D. All descendants

**Answer:** A. The element with the card ID

**Why:** A hash selector targets an ID.

### 760. Which choice accurately describes the behavior?

What does #card select?

- A. All descendants
- B. The element with the card ID
- C. Only links
- D. Every card class

**Answer:** B. The element with the card ID

**Why:** A hash selector targets an ID.

### 761. Which answer is correct?

What does A > B select?

- A. A elements with B attributes
- B. Only adjacent siblings
- C. All B descendants at any depth
- D. B elements that are direct children of A

**Answer:** D. B elements that are direct children of A

**Why:** > means direct child.

### 762. A student is reviewing this concept. Which choice should they select?

What does A > B select?

- A. Only adjacent siblings
- B. B elements that are direct children of A
- C. A elements with B attributes
- D. All B descendants at any depth

**Answer:** B. B elements that are direct children of A

**Why:** > means direct child.

### 763. Which statement best completes the idea?

What does A > B select?

- A. Only adjacent siblings
- B. A elements with B attributes
- C. All B descendants at any depth
- D. B elements that are direct children of A

**Answer:** D. B elements that are direct children of A

**Why:** > means direct child.

### 764. On the exam, which option is the best answer?

What does A > B select?

- A. A elements with B attributes
- B. B elements that are direct children of A
- C. Only adjacent siblings
- D. All B descendants at any depth

**Answer:** B. B elements that are direct children of A

**Why:** > means direct child.

### 765. Which choice accurately describes the behavior?

What does A > B select?

- A. B elements that are direct children of A
- B. Only adjacent siblings
- C. All B descendants at any depth
- D. A elements with B attributes

**Answer:** A. B elements that are direct children of A

**Why:** > means direct child.

### 766. Which answer is correct?

What does A B select?

- A. B descendants of A at any depth
- B. Only direct children
- C. Only IDs
- D. Only siblings

**Answer:** A. B descendants of A at any depth

**Why:** Whitespace is the descendant combinator.

### 767. A student is reviewing this concept. Which choice should they select?

What does A B select?

- A. Only direct children
- B. Only siblings
- C. Only IDs
- D. B descendants of A at any depth

**Answer:** D. B descendants of A at any depth

**Why:** Whitespace is the descendant combinator.

### 768. Which statement best completes the idea?

What does A B select?

- A. Only siblings
- B. Only IDs
- C. B descendants of A at any depth
- D. Only direct children

**Answer:** C. B descendants of A at any depth

**Why:** Whitespace is the descendant combinator.

### 769. On the exam, which option is the best answer?

What does A B select?

- A. B descendants of A at any depth
- B. Only direct children
- C. Only IDs
- D. Only siblings

**Answer:** A. B descendants of A at any depth

**Why:** Whitespace is the descendant combinator.

### 770. Which choice accurately describes the behavior?

What does A B select?

- A. Only direct children
- B. Only siblings
- C. Only IDs
- D. B descendants of A at any depth

**Answer:** D. B descendants of A at any depth

**Why:** Whitespace is the descendant combinator.

### 771. Which answer is correct?

What does [class~=active] match?

- A. Any substring containing active
- B. Only the ID active
- C. An exact active word in a space-separated class attribute
- D. Every active element

**Answer:** C. An exact active word in a space-separated class attribute

**Why:** ~= matches a whitespace-separated word.

### 772. A student is reviewing this concept. Which choice should they select?

What does [class~=active] match?

- A. Any substring containing active
- B. Every active element
- C. Only the ID active
- D. An exact active word in a space-separated class attribute

**Answer:** D. An exact active word in a space-separated class attribute

**Why:** ~= matches a whitespace-separated word.

### 773. Which statement best completes the idea?

What does [class~=active] match?

- A. An exact active word in a space-separated class attribute
- B. Only the ID active
- C. Every active element
- D. Any substring containing active

**Answer:** A. An exact active word in a space-separated class attribute

**Why:** ~= matches a whitespace-separated word.

### 774. On the exam, which option is the best answer?

What does [class~=active] match?

- A. An exact active word in a space-separated class attribute
- B. Every active element
- C. Only the ID active
- D. Any substring containing active

**Answer:** A. An exact active word in a space-separated class attribute

**Why:** ~= matches a whitespace-separated word.

### 775. Which choice accurately describes the behavior?

What does [class~=active] match?

- A. Every active element
- B. Any substring containing active
- C. An exact active word in a space-separated class attribute
- D. Only the ID active

**Answer:** C. An exact active word in a space-separated class attribute

**Why:** ~= matches a whitespace-separated word.

### 776. Which answer is correct?

Which has more specificity: an ID or a class?

- A. A class
- B. An ID
- C. An element selector
- D. The universal selector

**Answer:** B. An ID

**Why:** IDs outrank classes in specificity.

### 777. A student is reviewing this concept. Which choice should they select?

Which has more specificity: an ID or a class?

- A. The universal selector
- B. An element selector
- C. An ID
- D. A class

**Answer:** C. An ID

**Why:** IDs outrank classes in specificity.

### 778. Which statement best completes the idea?

Which has more specificity: an ID or a class?

- A. An ID
- B. An element selector
- C. The universal selector
- D. A class

**Answer:** A. An ID

**Why:** IDs outrank classes in specificity.

### 779. On the exam, which option is the best answer?

Which has more specificity: an ID or a class?

- A. An ID
- B. A class
- C. The universal selector
- D. An element selector

**Answer:** A. An ID

**Why:** IDs outrank classes in specificity.

### 780. Which choice accurately describes the behavior?

Which has more specificity: an ID or a class?

- A. An element selector
- B. The universal selector
- C. A class
- D. An ID

**Answer:** D. An ID

**Why:** IDs outrank classes in specificity.

### 781. Which answer is correct?

What specificity does * add?

- A. None
- B. One ID point
- C. One element point
- D. One class point

**Answer:** A. None

**Why:** The universal selector adds no specificity.

### 782. A student is reviewing this concept. Which choice should they select?

What specificity does * add?

- A. One class point
- B. One element point
- C. None
- D. One ID point

**Answer:** C. None

**Why:** The universal selector adds no specificity.

### 783. Which statement best completes the idea?

What specificity does * add?

- A. None
- B. One element point
- C. One class point
- D. One ID point

**Answer:** A. None

**Why:** The universal selector adds no specificity.

### 784. On the exam, which option is the best answer?

What specificity does * add?

- A. One element point
- B. One class point
- C. One ID point
- D. None

**Answer:** D. None

**Why:** The universal selector adds no specificity.

### 785. Which choice accurately describes the behavior?

What specificity does * add?

- A. One element point
- B. One ID point
- C. One class point
- D. None

**Answer:** D. None

**Why:** The universal selector adds no specificity.

### 786. Which answer is correct?

What does display:flex create?

- A. A flex container
- B. A fixed element
- C. A new document
- D. A grid only

**Answer:** A. A flex container

**Why:** Children participate in flex layout.

### 787. A student is reviewing this concept. Which choice should they select?

What does display:flex create?

- A. A grid only
- B. A new document
- C. A fixed element
- D. A flex container

**Answer:** D. A flex container

**Why:** Children participate in flex layout.

### 788. Which statement best completes the idea?

What does display:flex create?

- A. A grid only
- B. A fixed element
- C. A flex container
- D. A new document

**Answer:** C. A flex container

**Why:** Children participate in flex layout.

### 789. On the exam, which option is the best answer?

What does display:flex create?

- A. A flex container
- B. A grid only
- C. A fixed element
- D. A new document

**Answer:** A. A flex container

**Why:** Children participate in flex layout.

### 790. Which choice accurately describes the behavior?

What does display:flex create?

- A. A flex container
- B. A grid only
- C. A fixed element
- D. A new document

**Answer:** A. A flex container

**Why:** Children participate in flex layout.

### 791. Which answer is correct?

In a flex container using `flex-direction: row` and horizontal writing mode, what is the main axis?

- A. The z axis
- B. The viewport diagonal
- C. Horizontal
- D. Vertical always

**Answer:** C. Horizontal

**Why:** A flex row follows the inline axis, which is horizontal in this writing mode.

### 792. A student is reviewing this concept. Which choice should they select?

In a flex container using `flex-direction: row` and horizontal writing mode, what is the main axis?

- A. Vertical always
- B. The z axis
- C. The viewport diagonal
- D. Horizontal

**Answer:** D. Horizontal

**Why:** A flex row follows the inline axis, which is horizontal in this writing mode.

### 793. Which statement best completes the idea?

In a flex container using `flex-direction: row` and horizontal writing mode, what is the main axis?

- A. Horizontal
- B. Vertical always
- C. The viewport diagonal
- D. The z axis

**Answer:** A. Horizontal

**Why:** A flex row follows the inline axis, which is horizontal in this writing mode.

### 794. On the exam, which option is the best answer?

In a flex container using `flex-direction: row` and horizontal writing mode, what is the main axis?

- A. Vertical always
- B. The z axis
- C. Horizontal
- D. The viewport diagonal

**Answer:** C. Horizontal

**Why:** A flex row follows the inline axis, which is horizontal in this writing mode.

### 795. Which choice accurately describes the behavior?

In a flex container using `flex-direction: row` and horizontal writing mode, what is the main axis?

- A. Vertical always
- B. The z axis
- C. Horizontal
- D. The viewport diagonal

**Answer:** C. Horizontal

**Why:** A flex row follows the inline axis, which is horizontal in this writing mode.

### 796. Which answer is correct?

Which property distributes available space between or around flex items along the main axis?

- A. object-fit
- B. z-index
- C. align-items
- D. justify-content

**Answer:** D. justify-content

**Why:** justify-content distributes along the main axis.

### 797. A student is reviewing this concept. Which choice should they select?

Which property distributes available space between or around flex items along the main axis?

- A. justify-content
- B. object-fit
- C. z-index
- D. align-items

**Answer:** A. justify-content

**Why:** justify-content distributes along the main axis.

### 798. Which statement best completes the idea?

Which property distributes available space between or around flex items along the main axis?

- A. object-fit
- B. align-items
- C. z-index
- D. justify-content

**Answer:** D. justify-content

**Why:** justify-content distributes along the main axis.

### 799. On the exam, which option is the best answer?

Which property distributes available space between or around flex items along the main axis?

- A. justify-content
- B. z-index
- C. object-fit
- D. align-items

**Answer:** A. justify-content

**Why:** justify-content distributes along the main axis.

### 800. Which choice accurately describes the behavior?

Which property distributes available space between or around flex items along the main axis?

- A. object-fit
- B. justify-content
- C. align-items
- D. z-index

**Answer:** B. justify-content

**Why:** justify-content distributes along the main axis.

### 801. Which answer is correct?

Which flex-container property sets the default cross-axis alignment of its items?

- A. align-items
- B. justify-content
- C. grid-column
- D. overflow

**Answer:** A. align-items

**Why:** align-items aligns across the cross axis.

### 802. A student is reviewing this concept. Which choice should they select?

Which flex-container property sets the default cross-axis alignment of its items?

- A. justify-content
- B. align-items
- C. overflow
- D. grid-column

**Answer:** B. align-items

**Why:** align-items aligns across the cross axis.

### 803. Which statement best completes the idea?

Which flex-container property sets the default cross-axis alignment of its items?

- A. grid-column
- B. justify-content
- C. align-items
- D. overflow

**Answer:** C. align-items

**Why:** align-items aligns across the cross axis.

### 804. On the exam, which option is the best answer?

Which flex-container property sets the default cross-axis alignment of its items?

- A. justify-content
- B. grid-column
- C. align-items
- D. overflow

**Answer:** C. align-items

**Why:** align-items aligns across the cross axis.

### 805. Which choice accurately describes the behavior?

Which flex-container property sets the default cross-axis alignment of its items?

- A. grid-column
- B. overflow
- C. justify-content
- D. align-items

**Answer:** D. align-items

**Why:** align-items aligns across the cross axis.

### 806. Which answer is correct?

Which property defines grid columns?

- A. flex-columns
- B. grid-template-columns
- C. column-layout
- D. grid-axis

**Answer:** B. grid-template-columns

**Why:** It declares grid track columns.

### 807. A student is reviewing this concept. Which choice should they select?

Which property defines grid columns?

- A. flex-columns
- B. grid-axis
- C. column-layout
- D. grid-template-columns

**Answer:** D. grid-template-columns

**Why:** It declares grid track columns.

### 808. Which statement best completes the idea?

Which property defines grid columns?

- A. grid-template-columns
- B. column-layout
- C. flex-columns
- D. grid-axis

**Answer:** A. grid-template-columns

**Why:** It declares grid track columns.

### 809. On the exam, which option is the best answer?

Which property defines grid columns?

- A. grid-template-columns
- B. column-layout
- C. flex-columns
- D. grid-axis

**Answer:** A. grid-template-columns

**Why:** It declares grid track columns.

### 810. Which choice accurately describes the behavior?

Which property defines grid columns?

- A. flex-columns
- B. grid-template-columns
- C. grid-axis
- D. column-layout

**Answer:** B. grid-template-columns

**Why:** It declares grid track columns.

### 811. Which answer is correct?

What does fr represent in CSS Grid?

- A. A font ratio only
- B. A fraction of available space
- C. A fixed pixel
- D. A frame rate

**Answer:** B. A fraction of available space

**Why:** fr distributes remaining grid space.

### 812. A student is reviewing this concept. Which choice should they select?

What does fr represent in CSS Grid?

- A. A font ratio only
- B. A frame rate
- C. A fraction of available space
- D. A fixed pixel

**Answer:** C. A fraction of available space

**Why:** fr distributes remaining grid space.

### 813. Which statement best completes the idea?

What does fr represent in CSS Grid?

- A. A fraction of available space
- B. A fixed pixel
- C. A frame rate
- D. A font ratio only

**Answer:** A. A fraction of available space

**Why:** fr distributes remaining grid space.

### 814. On the exam, which option is the best answer?

What does fr represent in CSS Grid?

- A. A fraction of available space
- B. A fixed pixel
- C. A font ratio only
- D. A frame rate

**Answer:** A. A fraction of available space

**Why:** fr distributes remaining grid space.

### 815. Which choice accurately describes the behavior?

What does fr represent in CSS Grid?

- A. A font ratio only
- B. A fixed pixel
- C. A frame rate
- D. A fraction of available space

**Answer:** D. A fraction of available space

**Why:** fr distributes remaining grid space.

### 816. Which answer is correct?

What does gap do in flex/grid layouts?

- A. Changes stacking context
- B. Hides overflow
- C. Adds outside margin only
- D. Spaces tracks or items

**Answer:** D. Spaces tracks or items

**Why:** gap inserts consistent layout spacing.

### 817. A student is reviewing this concept. Which choice should they select?

What does gap do in flex/grid layouts?

- A. Hides overflow
- B. Adds outside margin only
- C. Changes stacking context
- D. Spaces tracks or items

**Answer:** D. Spaces tracks or items

**Why:** gap inserts consistent layout spacing.

### 818. Which statement best completes the idea?

What does gap do in flex/grid layouts?

- A. Spaces tracks or items
- B. Changes stacking context
- C. Adds outside margin only
- D. Hides overflow

**Answer:** A. Spaces tracks or items

**Why:** gap inserts consistent layout spacing.

### 819. On the exam, which option is the best answer?

What does gap do in flex/grid layouts?

- A. Hides overflow
- B. Changes stacking context
- C. Adds outside margin only
- D. Spaces tracks or items

**Answer:** D. Spaces tracks or items

**Why:** gap inserts consistent layout spacing.

### 820. Which choice accurately describes the behavior?

What does gap do in flex/grid layouts?

- A. Adds outside margin only
- B. Hides overflow
- C. Changes stacking context
- D. Spaces tracks or items

**Answer:** D. Spaces tracks or items

**Why:** gap inserts consistent layout spacing.

### 821. Which answer is correct?

For an absolutely positioned child, what does `position: relative` on its block parent establish?

- A. A containing block for positioning the child
- B. A hidden element
- C. A grid automatically
- D. A new HTTP origin

**Answer:** A. A containing block for positioning the child

**Why:** The child can use the parent’s padding box as its positioning reference.

### 822. A student is reviewing this concept. Which choice should they select?

For an absolutely positioned child, what does `position: relative` on its block parent establish?

- A. A hidden element
- B. A new HTTP origin
- C. A containing block for positioning the child
- D. A grid automatically

**Answer:** C. A containing block for positioning the child

**Why:** The child can use the parent’s padding box as its positioning reference.

### 823. Which statement best completes the idea?

For an absolutely positioned child, what does `position: relative` on its block parent establish?

- A. A new HTTP origin
- B. A containing block for positioning the child
- C. A hidden element
- D. A grid automatically

**Answer:** B. A containing block for positioning the child

**Why:** The child can use the parent’s padding box as its positioning reference.

### 824. On the exam, which option is the best answer?

For an absolutely positioned child, what does `position: relative` on its block parent establish?

- A. A hidden element
- B. A containing block for positioning the child
- C. A grid automatically
- D. A new HTTP origin

**Answer:** B. A containing block for positioning the child

**Why:** The child can use the parent’s padding box as its positioning reference.

### 825. Which choice accurately describes the behavior?

For an absolutely positioned child, what does `position: relative` on its block parent establish?

- A. A grid automatically
- B. A containing block for positioning the child
- C. A new HTTP origin
- D. A hidden element

**Answer:** B. A containing block for positioning the child

**Why:** The child can use the parent’s padding box as its positioning reference.

### 826. Which answer is correct?

What is true of position:absolute?

- A. It is removed from normal flow
- B. It is relative to the browser history
- C. It creates a flex row
- D. It always stays in normal flow

**Answer:** A. It is removed from normal flow

**Why:** Absolute positioning removes the box from normal flow.

### 827. A student is reviewing this concept. Which choice should they select?

What is true of position:absolute?

- A. It is relative to the browser history
- B. It is removed from normal flow
- C. It always stays in normal flow
- D. It creates a flex row

**Answer:** B. It is removed from normal flow

**Why:** Absolute positioning removes the box from normal flow.

### 828. Which statement best completes the idea?

What is true of position:absolute?

- A. It creates a flex row
- B. It is relative to the browser history
- C. It is removed from normal flow
- D. It always stays in normal flow

**Answer:** C. It is removed from normal flow

**Why:** Absolute positioning removes the box from normal flow.

### 829. On the exam, which option is the best answer?

What is true of position:absolute?

- A. It always stays in normal flow
- B. It is removed from normal flow
- C. It is relative to the browser history
- D. It creates a flex row

**Answer:** B. It is removed from normal flow

**Why:** Absolute positioning removes the box from normal flow.

### 830. Which choice accurately describes the behavior?

What is true of position:absolute?

- A. It is relative to the browser history
- B. It creates a flex row
- C. It is removed from normal flow
- D. It always stays in normal flow

**Answer:** C. It is removed from normal flow

**Why:** Absolute positioning removes the box from normal flow.

### 831. Which answer is correct?

On screen, what is the containing block for a fixed-position element when no ancestor establishes one?

- A. The layout viewport
- B. The document title
- C. The flex parent always
- D. The nearest paragraph

**Answer:** A. The layout viewport

**Why:** An ancestor with a transform other than none can establish a fixed-position containing block.

### 832. A student is reviewing this concept. Which choice should they select?

On screen, what is the containing block for a fixed-position element when no ancestor establishes one?

- A. The layout viewport
- B. The nearest paragraph
- C. The flex parent always
- D. The document title

**Answer:** A. The layout viewport

**Why:** An ancestor with a transform other than none can establish a fixed-position containing block.

### 833. Which statement best completes the idea?

On screen, what is the containing block for a fixed-position element when no ancestor establishes one?

- A. The flex parent always
- B. The layout viewport
- C. The document title
- D. The nearest paragraph

**Answer:** B. The layout viewport

**Why:** An ancestor with a transform other than none can establish a fixed-position containing block.

### 834. On the exam, which option is the best answer?

On screen, what is the containing block for a fixed-position element when no ancestor establishes one?

- A. The flex parent always
- B. The layout viewport
- C. The document title
- D. The nearest paragraph

**Answer:** B. The layout viewport

**Why:** An ancestor with a transform other than none can establish a fixed-position containing block.

### 835. Which choice accurately describes the behavior?

On screen, what is the containing block for a fixed-position element when no ancestor establishes one?

- A. The layout viewport
- B. The document title
- C. The flex parent always
- D. The nearest paragraph

**Answer:** A. The layout viewport

**Why:** An ancestor with a transform other than none can establish a fixed-position containing block.

### 836. Which answer is correct?

How does `position: sticky` with `top: 0` behave as its scroll container scrolls?

- A. It keeps its space in normal flow and can stick at the top inset
- B. Always removes itself from flow
- C. Always covers the viewport
- D. Never responds to scrolling

**Answer:** A. It keeps its space in normal flow and can stick at the top inset

**Why:** The box retains its place in flow even while visually offset. Its nearest scrollport supplies the inset reference, and its containing block limits its movement.

### 837. A student is reviewing this concept. Which choice should they select?

How does `position: sticky` with `top: 0` behave as its scroll container scrolls?

- A. Never responds to scrolling
- B. Always covers the viewport
- C. Always removes itself from flow
- D. It keeps its space in normal flow and can stick at the top inset

**Answer:** D. It keeps its space in normal flow and can stick at the top inset

**Why:** The box retains its place in flow even while visually offset. Its nearest scrollport supplies the inset reference, and its containing block limits its movement.

### 838. Which statement best completes the idea?

How does `position: sticky` with `top: 0` behave as its scroll container scrolls?

- A. It keeps its space in normal flow and can stick at the top inset
- B. Always covers the viewport
- C. Never responds to scrolling
- D. Always removes itself from flow

**Answer:** A. It keeps its space in normal flow and can stick at the top inset

**Why:** The box retains its place in flow even while visually offset. Its nearest scrollport supplies the inset reference, and its containing block limits its movement.

### 839. On the exam, which option is the best answer?

How does `position: sticky` with `top: 0` behave as its scroll container scrolls?

- A. Always covers the viewport
- B. Always removes itself from flow
- C. It keeps its space in normal flow and can stick at the top inset
- D. Never responds to scrolling

**Answer:** C. It keeps its space in normal flow and can stick at the top inset

**Why:** The box retains its place in flow even while visually offset. Its nearest scrollport supplies the inset reference, and its containing block limits its movement.

### 840. Which choice accurately describes the behavior?

How does `position: sticky` with `top: 0` behave as its scroll container scrolls?

- A. It keeps its space in normal flow and can stick at the top inset
- B. Always covers the viewport
- C. Never responds to scrolling
- D. Always removes itself from flow

**Answer:** A. It keeps its space in normal flow and can stick at the top inset

**Why:** The box retains its place in flow even while visually offset. Its nearest scrollport supplies the inset reference, and its containing block limits its movement.

### 841. Which answer is correct?

Why might a large z-index fail to appear above an element?

- A. z-index only accepts 0
- B. Margins override it
- C. Stacking contexts affect z-index comparisons
- D. The browser ignores all z-index

**Answer:** C. Stacking contexts affect z-index comparisons

**Why:** z-index is scoped by stacking contexts.

### 842. A student is reviewing this concept. Which choice should they select?

Why might a large z-index fail to appear above an element?

- A. z-index only accepts 0
- B. Stacking contexts affect z-index comparisons
- C. The browser ignores all z-index
- D. Margins override it

**Answer:** B. Stacking contexts affect z-index comparisons

**Why:** z-index is scoped by stacking contexts.

### 843. Which statement best completes the idea?

Why might a large z-index fail to appear above an element?

- A. Margins override it
- B. The browser ignores all z-index
- C. z-index only accepts 0
- D. Stacking contexts affect z-index comparisons

**Answer:** D. Stacking contexts affect z-index comparisons

**Why:** z-index is scoped by stacking contexts.

### 844. On the exam, which option is the best answer?

Why might a large z-index fail to appear above an element?

- A. z-index only accepts 0
- B. Margins override it
- C. Stacking contexts affect z-index comparisons
- D. The browser ignores all z-index

**Answer:** C. Stacking contexts affect z-index comparisons

**Why:** z-index is scoped by stacking contexts.

### 845. Which choice accurately describes the behavior?

Why might a large z-index fail to appear above an element?

- A. Margins override it
- B. The browser ignores all z-index
- C. Stacking contexts affect z-index comparisons
- D. z-index only accepts 0

**Answer:** C. Stacking contexts affect z-index comparisons

**Why:** z-index is scoped by stacking contexts.

### 846. Which answer is correct?

What does box-sizing:border-box include in declared width?

- A. Margin only
- B. Padding and border
- C. Content only
- D. The viewport

**Answer:** B. Padding and border

**Why:** Border-box includes content, padding, and border.

### 847. A student is reviewing this concept. Which choice should they select?

What does box-sizing:border-box include in declared width?

- A. Margin only
- B. Padding and border
- C. The viewport
- D. Content only

**Answer:** B. Padding and border

**Why:** Border-box includes content, padding, and border.

### 848. Which statement best completes the idea?

What does box-sizing:border-box include in declared width?

- A. Content only
- B. The viewport
- C. Padding and border
- D. Margin only

**Answer:** C. Padding and border

**Why:** Border-box includes content, padding, and border.

### 849. On the exam, which option is the best answer?

What does box-sizing:border-box include in declared width?

- A. Padding and border
- B. Content only
- C. Margin only
- D. The viewport

**Answer:** A. Padding and border

**Why:** Border-box includes content, padding, and border.

### 850. Which choice accurately describes the behavior?

What does box-sizing:border-box include in declared width?

- A. Content only
- B. Margin only
- C. The viewport
- D. Padding and border

**Answer:** D. Padding and border

**Why:** Border-box includes content, padding, and border.

### 851. Which answer is correct?

Where is padding located?

- A. Inside the border
- B. Only around text nodes
- C. Above the viewport
- D. Outside the margin

**Answer:** A. Inside the border

**Why:** Padding is internal space.

### 852. A student is reviewing this concept. Which choice should they select?

Where is padding located?

- A. Outside the margin
- B. Above the viewport
- C. Inside the border
- D. Only around text nodes

**Answer:** C. Inside the border

**Why:** Padding is internal space.

### 853. Which statement best completes the idea?

Where is padding located?

- A. Only around text nodes
- B. Above the viewport
- C. Outside the margin
- D. Inside the border

**Answer:** D. Inside the border

**Why:** Padding is internal space.

### 854. On the exam, which option is the best answer?

Where is padding located?

- A. Outside the margin
- B. Only around text nodes
- C. Above the viewport
- D. Inside the border

**Answer:** D. Inside the border

**Why:** Padding is internal space.

### 855. Which choice accurately describes the behavior?

Where is padding located?

- A. Only around text nodes
- B. Outside the margin
- C. Inside the border
- D. Above the viewport

**Answer:** C. Inside the border

**Why:** Padding is internal space.

### 856. Which answer is correct?

What does display:none do?

- A. Fixes it to the viewport
- B. Removes the box from layout
- C. Preserves its space
- D. Makes it transparent only

**Answer:** B. Removes the box from layout

**Why:** The element participates in neither layout nor rendering.

### 857. A student is reviewing this concept. Which choice should they select?

What does display:none do?

- A. Preserves its space
- B. Removes the box from layout
- C. Fixes it to the viewport
- D. Makes it transparent only

**Answer:** B. Removes the box from layout

**Why:** The element participates in neither layout nor rendering.

### 858. Which statement best completes the idea?

What does display:none do?

- A. Makes it transparent only
- B. Preserves its space
- C. Removes the box from layout
- D. Fixes it to the viewport

**Answer:** C. Removes the box from layout

**Why:** The element participates in neither layout nor rendering.

### 859. On the exam, which option is the best answer?

What does display:none do?

- A. Removes the box from layout
- B. Makes it transparent only
- C. Fixes it to the viewport
- D. Preserves its space

**Answer:** A. Removes the box from layout

**Why:** The element participates in neither layout nor rendering.

### 860. Which choice accurately describes the behavior?

What does display:none do?

- A. Preserves its space
- B. Makes it transparent only
- C. Fixes it to the viewport
- D. Removes the box from layout

**Answer:** D. Removes the box from layout

**Why:** The element participates in neither layout nor rendering.

### 861. Which answer is correct?

What does visibility:hidden do?

- A. Deletes its children
- B. Preserves layout space while hiding the element
- C. Changes it to fixed
- D. Removes the box completely

**Answer:** B. Preserves layout space while hiding the element

**Why:** The box remains in layout.

### 862. A student is reviewing this concept. Which choice should they select?

What does visibility:hidden do?

- A. Deletes its children
- B. Removes the box completely
- C. Changes it to fixed
- D. Preserves layout space while hiding the element

**Answer:** D. Preserves layout space while hiding the element

**Why:** The box remains in layout.

### 863. Which statement best completes the idea?

What does visibility:hidden do?

- A. Preserves layout space while hiding the element
- B. Deletes its children
- C. Removes the box completely
- D. Changes it to fixed

**Answer:** A. Preserves layout space while hiding the element

**Why:** The box remains in layout.

### 864. On the exam, which option is the best answer?

What does visibility:hidden do?

- A. Deletes its children
- B. Preserves layout space while hiding the element
- C. Changes it to fixed
- D. Removes the box completely

**Answer:** B. Preserves layout space while hiding the element

**Why:** The box remains in layout.

### 865. Which choice accurately describes the behavior?

What does visibility:hidden do?

- A. Deletes its children
- B. Preserves layout space while hiding the element
- C. Removes the box completely
- D. Changes it to fixed

**Answer:** B. Preserves layout space while hiding the element

**Why:** The box remains in layout.

### 866. Which answer is correct?

What does opacity:0 do?

- A. Removes it from layout
- B. Disables all CSS
- C. Makes it display none
- D. Makes the element transparent while preserving layout space

**Answer:** D. Makes the element transparent while preserving layout space

**Why:** Opacity affects visibility, not layout participation.

### 867. A student is reviewing this concept. Which choice should they select?

What does opacity:0 do?

- A. Makes the element transparent while preserving layout space
- B. Makes it display none
- C. Removes it from layout
- D. Disables all CSS

**Answer:** A. Makes the element transparent while preserving layout space

**Why:** Opacity affects visibility, not layout participation.

### 868. Which statement best completes the idea?

What does opacity:0 do?

- A. Removes it from layout
- B. Makes it display none
- C. Disables all CSS
- D. Makes the element transparent while preserving layout space

**Answer:** D. Makes the element transparent while preserving layout space

**Why:** Opacity affects visibility, not layout participation.

### 869. On the exam, which option is the best answer?

What does opacity:0 do?

- A. Makes the element transparent while preserving layout space
- B. Removes it from layout
- C. Disables all CSS
- D. Makes it display none

**Answer:** A. Makes the element transparent while preserving layout space

**Why:** Opacity affects visibility, not layout participation.

### 870. Which choice accurately describes the behavior?

What does opacity:0 do?

- A. Removes it from layout
- B. Makes it display none
- C. Makes the element transparent while preserving layout space
- D. Disables all CSS

**Answer:** C. Makes the element transparent while preserving layout space

**Why:** Opacity affects visibility, not layout participation.

### 871. Which answer is correct?

What does rem measure relative to?

- A. The root font size
- B. The current line length
- C. The parent width
- D. The viewport height

**Answer:** A. The root font size

**Why:** rem is root-relative.

### 872. A student is reviewing this concept. Which choice should they select?

What does rem measure relative to?

- A. The root font size
- B. The viewport height
- C. The current line length
- D. The parent width

**Answer:** A. The root font size

**Why:** rem is root-relative.

### 873. Which statement best completes the idea?

What does rem measure relative to?

- A. The viewport height
- B. The root font size
- C. The current line length
- D. The parent width

**Answer:** B. The root font size

**Why:** rem is root-relative.

### 874. On the exam, which option is the best answer?

What does rem measure relative to?

- A. The parent width
- B. The current line length
- C. The viewport height
- D. The root font size

**Answer:** D. The root font size

**Why:** rem is root-relative.

### 875. Which choice accurately describes the behavior?

What does rem measure relative to?

- A. The current line length
- B. The viewport height
- C. The root font size
- D. The parent width

**Answer:** C. The root font size

**Why:** rem is root-relative.

## Mixed application review

### 876. Which answer is correct?

An endpoint accepts only JSON. A client sends an upload labeled `image/png`, which the endpoint rejects because of its media type. Which status fits?

- A. 308 Permanent Redirect
- B. 415 Unsupported Media Type
- C. 304 Not Modified
- D. 404 Not Found

**Answer:** B. 415 Unsupported Media Type

**Why:** 415 means the request content format is unsupported.

### 877. A student is reviewing this concept. Which choice should they select?

An endpoint accepts only JSON. A client sends an upload labeled `image/png`, which the endpoint rejects because of its media type. Which status fits?

- A. 415 Unsupported Media Type
- B. 404 Not Found
- C. 304 Not Modified
- D. 308 Permanent Redirect

**Answer:** A. 415 Unsupported Media Type

**Why:** 415 means the request content format is unsupported.

### 878. Which statement best completes the idea?

An endpoint accepts only JSON. A client sends an upload labeled `image/png`, which the endpoint rejects because of its media type. Which status fits?

- A. 308 Permanent Redirect
- B. 404 Not Found
- C. 304 Not Modified
- D. 415 Unsupported Media Type

**Answer:** D. 415 Unsupported Media Type

**Why:** 415 means the request content format is unsupported.

### 879. On the exam, which option is the best answer?

An endpoint accepts only JSON. A client sends an upload labeled `image/png`, which the endpoint rejects because of its media type. Which status fits?

- A. 308 Permanent Redirect
- B. 415 Unsupported Media Type
- C. 404 Not Found
- D. 304 Not Modified

**Answer:** B. 415 Unsupported Media Type

**Why:** 415 means the request content format is unsupported.

### 880. Which choice accurately describes the behavior?

An endpoint accepts only JSON. A client sends an upload labeled `image/png`, which the endpoint rejects because of its media type. Which status fits?

- A. 415 Unsupported Media Type
- B. 304 Not Modified
- C. 308 Permanent Redirect
- D. 404 Not Found

**Answer:** A. 415 Unsupported Media Type

**Why:** 415 means the request content format is unsupported.

### 881. Which answer is correct?

A client asks for a resource representation and wants the server to choose among formats it supports. Which header expresses the preference?

- A. Allow
- B. Content-Type
- C. Accept
- D. Location

**Answer:** C. Accept

**Why:** Accept lists preferred response media types.

### 882. A student is reviewing this concept. Which choice should they select?

A client asks for a resource representation and wants the server to choose among formats it supports. Which header expresses the preference?

- A. Location
- B. Allow
- C. Content-Type
- D. Accept

**Answer:** D. Accept

**Why:** Accept lists preferred response media types.

### 883. Which statement best completes the idea?

A client asks for a resource representation and wants the server to choose among formats it supports. Which header expresses the preference?

- A. Location
- B. Allow
- C. Content-Type
- D. Accept

**Answer:** D. Accept

**Why:** Accept lists preferred response media types.

### 884. On the exam, which option is the best answer?

A client asks for a resource representation and wants the server to choose among formats it supports. Which header expresses the preference?

- A. Allow
- B. Accept
- C. Content-Type
- D. Location

**Answer:** B. Accept

**Why:** Accept lists preferred response media types.

### 885. Which choice accurately describes the behavior?

A client asks for a resource representation and wants the server to choose among formats it supports. Which header expresses the preference?

- A. Content-Type
- B. Allow
- C. Accept
- D. Location

**Answer:** C. Accept

**Why:** Accept lists preferred response media types.

### 886. Which answer is correct?

A database report needs departments with more than five active employees. Which clause filters the aggregate groups?

- A. DISTINCT
- B. WHERE
- C. HAVING
- D. ORDER BY

**Answer:** C. HAVING

**Why:** HAVING filters groups after COUNT and GROUP BY.

### 887. A student is reviewing this concept. Which choice should they select?

A database report needs departments with more than five active employees. Which clause filters the aggregate groups?

- A. ORDER BY
- B. WHERE
- C. DISTINCT
- D. HAVING

**Answer:** D. HAVING

**Why:** HAVING filters groups after COUNT and GROUP BY.

### 888. Which statement best completes the idea?

A database report needs departments with more than five active employees. Which clause filters the aggregate groups?

- A. WHERE
- B. DISTINCT
- C. ORDER BY
- D. HAVING

**Answer:** D. HAVING

**Why:** HAVING filters groups after COUNT and GROUP BY.

### 889. On the exam, which option is the best answer?

A database report needs departments with more than five active employees. Which clause filters the aggregate groups?

- A. WHERE
- B. HAVING
- C. DISTINCT
- D. ORDER BY

**Answer:** B. HAVING

**Why:** HAVING filters groups after COUNT and GROUP BY.

### 890. Which choice accurately describes the behavior?

A database report needs departments with more than five active employees. Which clause filters the aggregate groups?

- A. DISTINCT
- B. WHERE
- C. HAVING
- D. ORDER BY

**Answer:** C. HAVING

**Why:** HAVING filters groups after COUNT and GROUP BY.

### 891. Which answer is correct?

An SQL query must preserve customers even when they have no orders. Which join is appropriate?

- A. INNER JOIN from orders to customers
- B. CROSS JOIN only
- C. LEFT JOIN from customers to orders
- D. UNION ALL only

**Answer:** C. LEFT JOIN from customers to orders

**Why:** LEFT JOIN preserves every left-side customer.

### 892. A student is reviewing this concept. Which choice should they select?

An SQL query must preserve customers even when they have no orders. Which join is appropriate?

- A. CROSS JOIN only
- B. INNER JOIN from orders to customers
- C. LEFT JOIN from customers to orders
- D. UNION ALL only

**Answer:** C. LEFT JOIN from customers to orders

**Why:** LEFT JOIN preserves every left-side customer.

### 893. Which statement best completes the idea?

An SQL query must preserve customers even when they have no orders. Which join is appropriate?

- A. LEFT JOIN from customers to orders
- B. UNION ALL only
- C. INNER JOIN from orders to customers
- D. CROSS JOIN only

**Answer:** A. LEFT JOIN from customers to orders

**Why:** LEFT JOIN preserves every left-side customer.

### 894. On the exam, which option is the best answer?

An SQL query must preserve customers even when they have no orders. Which join is appropriate?

- A. LEFT JOIN from customers to orders
- B. CROSS JOIN only
- C. INNER JOIN from orders to customers
- D. UNION ALL only

**Answer:** A. LEFT JOIN from customers to orders

**Why:** LEFT JOIN preserves every left-side customer.

### 895. Which choice accurately describes the behavior?

An SQL query must preserve customers even when they have no orders. Which join is appropriate?

- A. INNER JOIN from orders to customers
- B. CROSS JOIN only
- C. UNION ALL only
- D. LEFT JOIN from customers to orders

**Answer:** D. LEFT JOIN from customers to orders

**Why:** LEFT JOIN preserves every left-side customer.

### 896. Which answer is correct?

A FastAPI PATCH endpoint should leave omitted fields unchanged. Which technique is appropriate?

- A. DROP TABLE
- B. model_dump(exclude_unset=True)
- C. model_dump(include_all=True)
- D. Query(le=0)

**Answer:** B. model_dump(exclude_unset=True)

**Why:** exclude_unset distinguishes omitted fields from supplied fields.

### 897. A student is reviewing this concept. Which choice should they select?

A FastAPI PATCH endpoint should leave omitted fields unchanged. Which technique is appropriate?

- A. DROP TABLE
- B. model_dump(exclude_unset=True)
- C. Query(le=0)
- D. model_dump(include_all=True)

**Answer:** B. model_dump(exclude_unset=True)

**Why:** exclude_unset distinguishes omitted fields from supplied fields.

### 898. Which statement best completes the idea?

A FastAPI PATCH endpoint should leave omitted fields unchanged. Which technique is appropriate?

- A. model_dump(include_all=True)
- B. Query(le=0)
- C. model_dump(exclude_unset=True)
- D. DROP TABLE

**Answer:** C. model_dump(exclude_unset=True)

**Why:** exclude_unset distinguishes omitted fields from supplied fields.

### 899. On the exam, which option is the best answer?

A FastAPI PATCH endpoint should leave omitted fields unchanged. Which technique is appropriate?

- A. DROP TABLE
- B. model_dump(include_all=True)
- C. Query(le=0)
- D. model_dump(exclude_unset=True)

**Answer:** D. model_dump(exclude_unset=True)

**Why:** exclude_unset distinguishes omitted fields from supplied fields.

### 900. Which choice accurately describes the behavior?

A FastAPI PATCH endpoint should leave omitted fields unchanged. Which technique is appropriate?

- A. model_dump(exclude_unset=True)
- B. Query(le=0)
- C. DROP TABLE
- D. model_dump(include_all=True)

**Answer:** A. model_dump(exclude_unset=True)

**Why:** exclude_unset distinguishes omitted fields from supplied fields.

### 901. Which answer is correct?

A FastAPI handler needs a database session that closes after the request. Which design fits?

- A. A CSS dependency
- B. A yielded session dependency inside a context manager
- C. A response_model only
- D. A global session never closed

**Answer:** B. A yielded session dependency inside a context manager

**Why:** Request-scoped dependencies can yield and clean up.

### 902. A student is reviewing this concept. Which choice should they select?

A FastAPI handler needs a database session that closes after the request. Which design fits?

- A. A CSS dependency
- B. A global session never closed
- C. A response_model only
- D. A yielded session dependency inside a context manager

**Answer:** D. A yielded session dependency inside a context manager

**Why:** Request-scoped dependencies can yield and clean up.

### 903. Which statement best completes the idea?

A FastAPI handler needs a database session that closes after the request. Which design fits?

- A. A response_model only
- B. A global session never closed
- C. A yielded session dependency inside a context manager
- D. A CSS dependency

**Answer:** C. A yielded session dependency inside a context manager

**Why:** Request-scoped dependencies can yield and clean up.

### 904. On the exam, which option is the best answer?

A FastAPI handler needs a database session that closes after the request. Which design fits?

- A. A CSS dependency
- B. A response_model only
- C. A yielded session dependency inside a context manager
- D. A global session never closed

**Answer:** C. A yielded session dependency inside a context manager

**Why:** Request-scoped dependencies can yield and clean up.

### 905. Which choice accurately describes the behavior?

A FastAPI handler needs a database session that closes after the request. Which design fits?

- A. A global session never closed
- B. A yielded session dependency inside a context manager
- C. A CSS dependency
- D. A response_model only

**Answer:** B. A yielded session dependency inside a context manager

**Why:** Request-scoped dependencies can yield and clean up.

### 906. Which answer is correct?

A developer changes a SQLModel field and runs create_all. What should they expect?

- A. Existing tables are not migrated automatically
- B. All existing rows are deleted
- C. The change is always applied
- D. The database becomes a view

**Answer:** A. Existing tables are not migrated automatically

**Why:** create_all creates missing tables but is not a migration system.

### 907. A student is reviewing this concept. Which choice should they select?

A developer changes a SQLModel field and runs create_all. What should they expect?

- A. The change is always applied
- B. The database becomes a view
- C. All existing rows are deleted
- D. Existing tables are not migrated automatically

**Answer:** D. Existing tables are not migrated automatically

**Why:** create_all creates missing tables but is not a migration system.

### 908. Which statement best completes the idea?

A developer changes a SQLModel field and runs create_all. What should they expect?

- A. All existing rows are deleted
- B. The database becomes a view
- C. The change is always applied
- D. Existing tables are not migrated automatically

**Answer:** D. Existing tables are not migrated automatically

**Why:** create_all creates missing tables but is not a migration system.

### 909. On the exam, which option is the best answer?

A developer changes a SQLModel field and runs create_all. What should they expect?

- A. Existing tables are not migrated automatically
- B. All existing rows are deleted
- C. The change is always applied
- D. The database becomes a view

**Answer:** A. Existing tables are not migrated automatically

**Why:** create_all creates missing tables but is not a migration system.

### 910. Which choice accurately describes the behavior?

A developer changes a SQLModel field and runs create_all. What should they expect?

- A. The database becomes a view
- B. All existing rows are deleted
- C. The change is always applied
- D. Existing tables are not migrated automatically

**Answer:** D. Existing tables are not migrated automatically

**Why:** create_all creates missing tables but is not a migration system.

### 911. Which answer is correct?

A project must reproduce dependency versions on another machine. Which file is central?

- A. uv.lock
- B. README.txt only
- C. index.html
- D. .venv only

**Answer:** A. uv.lock

**Why:** The lockfile records resolved versions.

### 912. A student is reviewing this concept. Which choice should they select?

A project must reproduce dependency versions on another machine. Which file is central?

- A. README.txt only
- B. uv.lock
- C. index.html
- D. .venv only

**Answer:** B. uv.lock

**Why:** The lockfile records resolved versions.

### 913. Which statement best completes the idea?

A project must reproduce dependency versions on another machine. Which file is central?

- A. index.html
- B. README.txt only
- C. uv.lock
- D. .venv only

**Answer:** C. uv.lock

**Why:** The lockfile records resolved versions.

### 914. On the exam, which option is the best answer?

A project must reproduce dependency versions on another machine. Which file is central?

- A. README.txt only
- B. index.html
- C. uv.lock
- D. .venv only

**Answer:** C. uv.lock

**Why:** The lockfile records resolved versions.

### 915. Which choice accurately describes the behavior?

A project must reproduce dependency versions on another machine. Which file is central?

- A. .venv only
- B. uv.lock
- C. README.txt only
- D. index.html

**Answer:** B. uv.lock

**Why:** The lockfile records resolved versions.

### 916. Which answer is correct?

A developer wants a temporary package for one script without changing project metadata. Which command pattern fits?

- A. uv add --dev package
- B. uv build --with package
- C. uv run --with package script.py
- D. uv remove package

**Answer:** C. uv run --with package script.py

**Why:** The --with package is temporary for that run.

### 917. A student is reviewing this concept. Which choice should they select?

A developer wants a temporary package for one script without changing project metadata. Which command pattern fits?

- A. uv run --with package script.py
- B. uv remove package
- C. uv add --dev package
- D. uv build --with package

**Answer:** A. uv run --with package script.py

**Why:** The --with package is temporary for that run.

### 918. Which statement best completes the idea?

A developer wants a temporary package for one script without changing project metadata. Which command pattern fits?

- A. uv run --with package script.py
- B. uv add --dev package
- C. uv build --with package
- D. uv remove package

**Answer:** A. uv run --with package script.py

**Why:** The --with package is temporary for that run.

### 919. On the exam, which option is the best answer?

A developer wants a temporary package for one script without changing project metadata. Which command pattern fits?

- A. uv remove package
- B. uv add --dev package
- C. uv build --with package
- D. uv run --with package script.py

**Answer:** D. uv run --with package script.py

**Why:** The --with package is temporary for that run.

### 920. Which choice accurately describes the behavior?

A developer wants a temporary package for one script without changing project metadata. Which command pattern fits?

- A. uv build --with package
- B. uv run --with package script.py
- C. uv remove package
- D. uv add --dev package

**Answer:** B. uv run --with package script.py

**Why:** The --with package is temporary for that run.

### 921. Which answer is correct?

A JavaScript fallback should apply for null but not for zero. Which operator fits?

- A. ??
- B. &&
- C. ||
- D. ==

**Answer:** A. ??

**Why:** Nullish coalescing ignores ordinary falsy values such as 0.

### 922. A student is reviewing this concept. Which choice should they select?

A JavaScript fallback should apply for null but not for zero. Which operator fits?

- A. ||
- B. ??
- C. &&
- D. ==

**Answer:** B. ??

**Why:** Nullish coalescing ignores ordinary falsy values such as 0.

### 923. Which statement best completes the idea?

A JavaScript fallback should apply for null but not for zero. Which operator fits?

- A. ||
- B. ==
- C. ??
- D. &&

**Answer:** C. ??

**Why:** Nullish coalescing ignores ordinary falsy values such as 0.

### 924. On the exam, which option is the best answer?

A JavaScript fallback should apply for null but not for zero. Which operator fits?

- A. ??
- B. ==
- C. &&
- D. ||

**Answer:** A. ??

**Why:** Nullish coalescing ignores ordinary falsy values such as 0.

### 925. Which choice accurately describes the behavior?

A JavaScript fallback should apply for null but not for zero. Which operator fits?

- A. ==
- B. ||
- C. &&
- D. ??

**Answer:** D. ??

**Why:** Nullish coalescing ignores ordinary falsy values such as 0.

### 926. Which answer is correct?

A JavaScript loop needs array values rather than property names. Which loop fits?

- A. for...of
- B. while...property
- C. for...in
- D. for...keys only

**Answer:** A. for...of

**Why:** for...of iterates iterable values.

### 927. A student is reviewing this concept. Which choice should they select?

A JavaScript loop needs array values rather than property names. Which loop fits?

- A. while...property
- B. for...in
- C. for...keys only
- D. for...of

**Answer:** D. for...of

**Why:** for...of iterates iterable values.

### 928. Which statement best completes the idea?

A JavaScript loop needs array values rather than property names. Which loop fits?

- A. for...of
- B. for...keys only
- C. while...property
- D. for...in

**Answer:** A. for...of

**Why:** for...of iterates iterable values.

### 929. On the exam, which option is the best answer?

A JavaScript loop needs array values rather than property names. Which loop fits?

- A. for...in
- B. while...property
- C. for...of
- D. for...keys only

**Answer:** C. for...of

**Why:** for...of iterates iterable values.

### 930. Which choice accurately describes the behavior?

A JavaScript loop needs array values rather than property names. Which loop fits?

- A. while...property
- B. for...keys only
- C. for...in
- D. for...of

**Answer:** D. for...of

**Why:** for...of iterates iterable values.

### 931. Which answer is correct?

A page adds user-provided text to a paragraph safely. Which property is preferred?

- A. document.write
- B. innerHTML
- C. outerHTML
- D. textContent

**Answer:** D. textContent

**Why:** textContent treats the value as text rather than markup.

### 932. A student is reviewing this concept. Which choice should they select?

A page adds user-provided text to a paragraph safely. Which property is preferred?

- A. innerHTML
- B. document.write
- C. outerHTML
- D. textContent

**Answer:** D. textContent

**Why:** textContent treats the value as text rather than markup.

### 933. Which statement best completes the idea?

A page adds user-provided text to a paragraph safely. Which property is preferred?

- A. outerHTML
- B. textContent
- C. innerHTML
- D. document.write

**Answer:** B. textContent

**Why:** textContent treats the value as text rather than markup.

### 934. On the exam, which option is the best answer?

A page adds user-provided text to a paragraph safely. Which property is preferred?

- A. outerHTML
- B. innerHTML
- C. textContent
- D. document.write

**Answer:** C. textContent

**Why:** textContent treats the value as text rather than markup.

### 935. Which choice accurately describes the behavior?

A page adds user-provided text to a paragraph safely. Which property is preferred?

- A. outerHTML
- B. textContent
- C. document.write
- D. innerHTML

**Answer:** B. textContent

**Why:** textContent treats the value as text rather than markup.

### 936. Which answer is correct?

A click listener is on a list container and handles clicks on its buttons. What pattern is this?

- A. A database join
- B. A CSS cascade
- C. Event delegation
- D. A Promise chain

**Answer:** C. Event delegation

**Why:** Delegation handles descendant events from an ancestor listener.

### 937. A student is reviewing this concept. Which choice should they select?

A click listener is on a list container and handles clicks on its buttons. What pattern is this?

- A. A database join
- B. Event delegation
- C. A Promise chain
- D. A CSS cascade

**Answer:** B. Event delegation

**Why:** Delegation handles descendant events from an ancestor listener.

### 938. Which statement best completes the idea?

A click listener is on a list container and handles clicks on its buttons. What pattern is this?

- A. Event delegation
- B. A Promise chain
- C. A CSS cascade
- D. A database join

**Answer:** A. Event delegation

**Why:** Delegation handles descendant events from an ancestor listener.

### 939. On the exam, which option is the best answer?

A click listener is on a list container and handles clicks on its buttons. What pattern is this?

- A. A Promise chain
- B. A CSS cascade
- C. Event delegation
- D. A database join

**Answer:** C. Event delegation

**Why:** Delegation handles descendant events from an ancestor listener.

### 940. Which choice accurately describes the behavior?

A click listener is on a list container and handles clicks on its buttons. What pattern is this?

- A. A Promise chain
- B. A CSS cascade
- C. A database join
- D. Event delegation

**Answer:** D. Event delegation

**Why:** Delegation handles descendant events from an ancestor listener.

### 941. Which answer is correct?

A form control has placeholder text but no visible label. What is the accessibility problem?

- A. A placeholder is not a reliable label replacement
- B. The input cannot have an id
- C. The form must use GET
- D. The browser cannot submit forms

**Answer:** A. A placeholder is not a reliable label replacement

**Why:** Controls need an associated label.

### 942. A student is reviewing this concept. Which choice should they select?

A form control has placeholder text but no visible label. What is the accessibility problem?

- A. The input cannot have an id
- B. A placeholder is not a reliable label replacement
- C. The form must use GET
- D. The browser cannot submit forms

**Answer:** B. A placeholder is not a reliable label replacement

**Why:** Controls need an associated label.

### 943. Which statement best completes the idea?

A form control has placeholder text but no visible label. What is the accessibility problem?

- A. A placeholder is not a reliable label replacement
- B. The input cannot have an id
- C. The browser cannot submit forms
- D. The form must use GET

**Answer:** A. A placeholder is not a reliable label replacement

**Why:** Controls need an associated label.

### 944. On the exam, which option is the best answer?

A form control has placeholder text but no visible label. What is the accessibility problem?

- A. The browser cannot submit forms
- B. The form must use GET
- C. The input cannot have an id
- D. A placeholder is not a reliable label replacement

**Answer:** D. A placeholder is not a reliable label replacement

**Why:** Controls need an associated label.

### 945. Which choice accurately describes the behavior?

A form control has placeholder text but no visible label. What is the accessibility problem?

- A. A placeholder is not a reliable label replacement
- B. The form must use GET
- C. The browser cannot submit forms
- D. The input cannot have an id

**Answer:** A. A placeholder is not a reliable label replacement

**Why:** Controls need an associated label.

### 946. Which answer is correct?

An image conveys important information. Which HTML feature is required?

- A. A CSS background only
- B. title only
- C. Meaningful alt text
- D. alt omitted

**Answer:** C. Meaningful alt text

**Why:** Informative images need text alternatives.

### 947. A student is reviewing this concept. Which choice should they select?

An image conveys important information. Which HTML feature is required?

- A. alt omitted
- B. A CSS background only
- C. Meaningful alt text
- D. title only

**Answer:** C. Meaningful alt text

**Why:** Informative images need text alternatives.

### 948. Which statement best completes the idea?

An image conveys important information. Which HTML feature is required?

- A. Meaningful alt text
- B. alt omitted
- C. title only
- D. A CSS background only

**Answer:** A. Meaningful alt text

**Why:** Informative images need text alternatives.

### 949. On the exam, which option is the best answer?

An image conveys important information. Which HTML feature is required?

- A. A CSS background only
- B. title only
- C. Meaningful alt text
- D. alt omitted

**Answer:** C. Meaningful alt text

**Why:** Informative images need text alternatives.

### 950. Which choice accurately describes the behavior?

An image conveys important information. Which HTML feature is required?

- A. alt omitted
- B. Meaningful alt text
- C. A CSS background only
- D. title only

**Answer:** B. Meaningful alt text

**Why:** Informative images need text alternatives.

### 951. Which answer is correct?

A navigation link should move to a section in the same page. Which mechanism fits?

- A. An href fragment such as #details
- B. A fixed position
- C. A response_model
- D. A SQL foreign key

**Answer:** A. An href fragment such as #details

**Why:** Fragments target an element ID.

### 952. A student is reviewing this concept. Which choice should they select?

A navigation link should move to a section in the same page. Which mechanism fits?

- A. A response_model
- B. A SQL foreign key
- C. An href fragment such as #details
- D. A fixed position

**Answer:** C. An href fragment such as #details

**Why:** Fragments target an element ID.

### 953. Which statement best completes the idea?

A navigation link should move to a section in the same page. Which mechanism fits?

- A. An href fragment such as #details
- B. A fixed position
- C. A SQL foreign key
- D. A response_model

**Answer:** A. An href fragment such as #details

**Why:** Fragments target an element ID.

### 954. On the exam, which option is the best answer?

A navigation link should move to a section in the same page. Which mechanism fits?

- A. A response_model
- B. A fixed position
- C. An href fragment such as #details
- D. A SQL foreign key

**Answer:** C. An href fragment such as #details

**Why:** Fragments target an element ID.

### 955. Which choice accurately describes the behavior?

A navigation link should move to a section in the same page. Which mechanism fits?

- A. A response_model
- B. A fixed position
- C. A SQL foreign key
- D. An href fragment such as #details

**Answer:** D. An href fragment such as #details

**Why:** Fragments target an element ID.

### 956. Which answer is correct?

A flex row needs items spaced along its horizontal main axis. Which property is relevant?

- A. justify-content
- B. align-items only
- C. grid-template-columns
- D. object-fit

**Answer:** A. justify-content

**Why:** justify-content distributes free space along the flex container’s main axis.

### 957. A student is reviewing this concept. Which choice should they select?

A flex row needs items spaced along its horizontal main axis. Which property is relevant?

- A. align-items only
- B. object-fit
- C. grid-template-columns
- D. justify-content

**Answer:** D. justify-content

**Why:** justify-content distributes free space along the flex container’s main axis.

### 958. Which statement best completes the idea?

A flex row needs items spaced along its horizontal main axis. Which property is relevant?

- A. align-items only
- B. object-fit
- C. justify-content
- D. grid-template-columns

**Answer:** C. justify-content

**Why:** justify-content distributes free space along the flex container’s main axis.

### 959. On the exam, which option is the best answer?

A flex row needs items spaced along its horizontal main axis. Which property is relevant?

- A. justify-content
- B. align-items only
- C. object-fit
- D. grid-template-columns

**Answer:** A. justify-content

**Why:** justify-content distributes free space along the flex container’s main axis.

### 960. Which choice accurately describes the behavior?

A flex row needs items spaced along its horizontal main axis. Which property is relevant?

- A. object-fit
- B. align-items only
- C. grid-template-columns
- D. justify-content

**Answer:** D. justify-content

**Why:** justify-content distributes free space along the flex container’s main axis.

### 961. Which answer is correct?

An element should remain in layout but be invisible. Which declaration fits?

- A. position: absolute only
- B. overflow: delete
- C. display: none
- D. visibility: hidden

**Answer:** D. visibility: hidden

**Why:** visibility hidden preserves layout space.

### 962. A student is reviewing this concept. Which choice should they select?

An element should remain in layout but be invisible. Which declaration fits?

- A. position: absolute only
- B. overflow: delete
- C. visibility: hidden
- D. display: none

**Answer:** C. visibility: hidden

**Why:** visibility hidden preserves layout space.

### 963. Which statement best completes the idea?

An element should remain in layout but be invisible. Which declaration fits?

- A. visibility: hidden
- B. display: none
- C. position: absolute only
- D. overflow: delete

**Answer:** A. visibility: hidden

**Why:** visibility hidden preserves layout space.

### 964. On the exam, which option is the best answer?

An element should remain in layout but be invisible. Which declaration fits?

- A. position: absolute only
- B. visibility: hidden
- C. overflow: delete
- D. display: none

**Answer:** B. visibility: hidden

**Why:** visibility hidden preserves layout space.

### 965. Which choice accurately describes the behavior?

An element should remain in layout but be invisible. Which declaration fits?

- A. overflow: delete
- B. visibility: hidden
- C. position: absolute only
- D. display: none

**Answer:** B. visibility: hidden

**Why:** visibility hidden preserves layout space.

### 966. Which answer is correct?

A card should include padding inside its declared width. Which box model setting fits?

- A. position: fixed
- B. box-sizing: content-outside
- C. display: none
- D. box-sizing: border-box

**Answer:** D. box-sizing: border-box

**Why:** Border-box includes padding and border in the declared size.

### 967. A student is reviewing this concept. Which choice should they select?

A card should include padding inside its declared width. Which box model setting fits?

- A. box-sizing: border-box
- B. position: fixed
- C. box-sizing: content-outside
- D. display: none

**Answer:** A. box-sizing: border-box

**Why:** Border-box includes padding and border in the declared size.

### 968. Which statement best completes the idea?

A card should include padding inside its declared width. Which box model setting fits?

- A. position: fixed
- B. box-sizing: border-box
- C. box-sizing: content-outside
- D. display: none

**Answer:** B. box-sizing: border-box

**Why:** Border-box includes padding and border in the declared size.

### 969. On the exam, which option is the best answer?

A card should include padding inside its declared width. Which box model setting fits?

- A. position: fixed
- B. box-sizing: border-box
- C. box-sizing: content-outside
- D. display: none

**Answer:** B. box-sizing: border-box

**Why:** Border-box includes padding and border in the declared size.

### 970. Which choice accurately describes the behavior?

A card should include padding inside its declared width. Which box model setting fits?

- A. position: fixed
- B. box-sizing: border-box
- C. box-sizing: content-outside
- D. display: none

**Answer:** B. box-sizing: border-box

**Why:** Border-box includes padding and border in the declared size.

### 971. Which answer is correct?

A server accepts a request for later processing. Which status can it send before it knows the outcome?

- A. 504 Gateway Timeout
- B. 201 Created
- C. 204 No Content
- D. 202 Accepted

**Answer:** D. 202 Accepted

**Why:** 202 indicates acceptance while processing remains incomplete. Completion can still fail.

### 972. A student is reviewing this concept. Which choice should they select?

A server accepts a request for later processing. Which status can it send before it knows the outcome?

- A. 201 Created
- B. 504 Gateway Timeout
- C. 202 Accepted
- D. 204 No Content

**Answer:** C. 202 Accepted

**Why:** 202 indicates acceptance while processing remains incomplete. Completion can still fail.

### 973. Which statement best completes the idea?

A server accepts a request for later processing. Which status can it send before it knows the outcome?

- A. 202 Accepted
- B. 204 No Content
- C. 504 Gateway Timeout
- D. 201 Created

**Answer:** A. 202 Accepted

**Why:** 202 indicates acceptance while processing remains incomplete. Completion can still fail.

### 974. On the exam, which option is the best answer?

A server accepts a request for later processing. Which status can it send before it knows the outcome?

- A. 204 No Content
- B. 504 Gateway Timeout
- C. 201 Created
- D. 202 Accepted

**Answer:** D. 202 Accepted

**Why:** 202 indicates acceptance while processing remains incomplete. Completion can still fail.

### 975. Which choice accurately describes the behavior?

A server accepts a request for later processing. Which status can it send before it knows the outcome?

- A. 201 Created
- B. 204 No Content
- C. 504 Gateway Timeout
- D. 202 Accepted

**Answer:** D. 202 Accepted

**Why:** 202 indicates acceptance while processing remains incomplete. Completion can still fail.

### 976. Which answer is correct?

A client repeats a PUT request. Which property explains why the intended state should remain the same?

- A. Idempotence
- B. Specificity
- C. CORS
- D. Cache miss

**Answer:** A. Idempotence

**Why:** PUT is idempotent by semantics.

### 977. A student is reviewing this concept. Which choice should they select?

A client repeats a PUT request. Which property explains why the intended state should remain the same?

- A. Idempotence
- B. CORS
- C. Cache miss
- D. Specificity

**Answer:** A. Idempotence

**Why:** PUT is idempotent by semantics.

### 978. Which statement best completes the idea?

A client repeats a PUT request. Which property explains why the intended state should remain the same?

- A. Specificity
- B. Cache miss
- C. Idempotence
- D. CORS

**Answer:** C. Idempotence

**Why:** PUT is idempotent by semantics.

### 979. On the exam, which option is the best answer?

A client repeats a PUT request. Which property explains why the intended state should remain the same?

- A. Cache miss
- B. CORS
- C. Specificity
- D. Idempotence

**Answer:** D. Idempotence

**Why:** PUT is idempotent by semantics.

### 980. Which choice accurately describes the behavior?

A client repeats a PUT request. Which property explains why the intended state should remain the same?

- A. CORS
- B. Cache miss
- C. Specificity
- D. Idempotence

**Answer:** D. Idempotence

**Why:** PUT is idempotent by semantics.

### 981. Which answer is correct?

A SQL query must count rows even when a particular column is NULL. Which expression fits?

- A. COUNT(*)
- B. COUNT(nullable_column)
- C. DISTINCT NULL only
- D. AVG(NULL)

**Answer:** A. COUNT(*)

**Why:** COUNT(*) counts rows regardless of column NULLs.

### 982. A student is reviewing this concept. Which choice should they select?

A SQL query must count rows even when a particular column is NULL. Which expression fits?

- A. COUNT(nullable_column)
- B. AVG(NULL)
- C. DISTINCT NULL only
- D. COUNT(*)

**Answer:** D. COUNT(*)

**Why:** COUNT(*) counts rows regardless of column NULLs.

### 983. Which statement best completes the idea?

A SQL query must count rows even when a particular column is NULL. Which expression fits?

- A. COUNT(nullable_column)
- B. DISTINCT NULL only
- C. COUNT(*)
- D. AVG(NULL)

**Answer:** C. COUNT(*)

**Why:** COUNT(*) counts rows regardless of column NULLs.

### 984. On the exam, which option is the best answer?

A SQL query must count rows even when a particular column is NULL. Which expression fits?

- A. AVG(NULL)
- B. COUNT(nullable_column)
- C. DISTINCT NULL only
- D. COUNT(*)

**Answer:** D. COUNT(*)

**Why:** COUNT(*) counts rows regardless of column NULLs.

### 985. Which choice accurately describes the behavior?

A SQL query must count rows even when a particular column is NULL. Which expression fits?

- A. AVG(NULL)
- B. COUNT(*)
- C. DISTINCT NULL only
- D. COUNT(nullable_column)

**Answer:** B. COUNT(*)

**Why:** COUNT(*) counts rows regardless of column NULLs.

### 986. Which answer is correct?

A FastAPI route returns fields that should not be public. Which feature can filter them?

- A. UploadFile
- B. APIRouter only
- C. BackgroundTasks
- D. response_model

**Answer:** D. response_model

**Why:** Response models validate and filter output.

### 987. A student is reviewing this concept. Which choice should they select?

A FastAPI route returns fields that should not be public. Which feature can filter them?

- A. UploadFile
- B. response_model
- C. BackgroundTasks
- D. APIRouter only

**Answer:** B. response_model

**Why:** Response models validate and filter output.

### 988. Which statement best completes the idea?

A FastAPI route returns fields that should not be public. Which feature can filter them?

- A. APIRouter only
- B. UploadFile
- C. response_model
- D. BackgroundTasks

**Answer:** C. response_model

**Why:** Response models validate and filter output.

### 989. On the exam, which option is the best answer?

A FastAPI route returns fields that should not be public. Which feature can filter them?

- A. APIRouter only
- B. response_model
- C. UploadFile
- D. BackgroundTasks

**Answer:** B. response_model

**Why:** Response models validate and filter output.

### 990. Which choice accurately describes the behavior?

A FastAPI route returns fields that should not be public. Which feature can filter them?

- A. response_model
- B. UploadFile
- C. BackgroundTasks
- D. APIRouter only

**Answer:** A. response_model

**Why:** Response models validate and filter output.

### 991. Which answer is correct?

Which browser API explicitly queues a callback as a microtask before the next timer task can run?

- A. queueMicrotask
- B. localStorage
- C. setTimeout only
- D. querySelectorAll

**Answer:** A. queueMicrotask

**Why:** queueMicrotask schedules a microtask.

### 992. A student is reviewing this concept. Which choice should they select?

Which browser API explicitly queues a callback as a microtask before the next timer task can run?

- A. localStorage
- B. setTimeout only
- C. querySelectorAll
- D. queueMicrotask

**Answer:** D. queueMicrotask

**Why:** queueMicrotask schedules a microtask.

### 993. Which statement best completes the idea?

Which browser API explicitly queues a callback as a microtask before the next timer task can run?

- A. localStorage
- B. setTimeout only
- C. querySelectorAll
- D. queueMicrotask

**Answer:** D. queueMicrotask

**Why:** queueMicrotask schedules a microtask.

### 994. On the exam, which option is the best answer?

Which browser API explicitly queues a callback as a microtask before the next timer task can run?

- A. localStorage
- B. queueMicrotask
- C. setTimeout only
- D. querySelectorAll

**Answer:** B. queueMicrotask

**Why:** queueMicrotask schedules a microtask.

### 995. Which choice accurately describes the behavior?

Which browser API explicitly queues a callback as a microtask before the next timer task can run?

- A. localStorage
- B. setTimeout only
- C. querySelectorAll
- D. queueMicrotask

**Answer:** D. queueMicrotask

**Why:** queueMicrotask schedules a microtask.

### 996. Which answer is correct?

A layout should adapt when the user prefers less animation. Which CSS feature can detect that preference?

- A. prefers-reduced-motion media query
- B. z-index
- C. letter-spacing
- D. grid-column

**Answer:** A. prefers-reduced-motion media query

**Why:** Media queries can respond to user preferences.

### 997. A student is reviewing this concept. Which choice should they select?

A layout should adapt when the user prefers less animation. Which CSS feature can detect that preference?

- A. z-index
- B. prefers-reduced-motion media query
- C. letter-spacing
- D. grid-column

**Answer:** B. prefers-reduced-motion media query

**Why:** Media queries can respond to user preferences.

### 998. Which statement best completes the idea?

A layout should adapt when the user prefers less animation. Which CSS feature can detect that preference?

- A. grid-column
- B. prefers-reduced-motion media query
- C. letter-spacing
- D. z-index

**Answer:** B. prefers-reduced-motion media query

**Why:** Media queries can respond to user preferences.

### 999. On the exam, which option is the best answer?

A layout should adapt when the user prefers less animation. Which CSS feature can detect that preference?

- A. letter-spacing
- B. grid-column
- C. z-index
- D. prefers-reduced-motion media query

**Answer:** D. prefers-reduced-motion media query

**Why:** Media queries can respond to user preferences.

### 1000. Which choice accurately describes the behavior?

A layout should adapt when the user prefers less animation. Which CSS feature can detect that preference?

- A. grid-column
- B. letter-spacing
- C. prefers-reduced-motion media query
- D. z-index

**Answer:** C. prefers-reduced-motion media query

**Why:** Media queries can respond to user preferences.
