The Laughs API is organized around ReST. Our API has predicatable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers. 

Resources:
   * Users
   * Jokes
   * Messages
   * Followers

   ---

## `/api/users`

  * `GET` - get all users
  * `POST` - create new user
  * `PUT` - update user information

## `/api/jokes`

  * `GET` - get all jokes
  * `POST` - create new joke
  * `PUT` - update joke information
  * `DELETE` - delete joke

## `/api/messages`

  * `GET` - get all messages
  * `POST` - create new message
  
## `/api/followers`

  * `GET` - get all followers
  * `POST` - create new followers
  * `DELETE` - delete followers