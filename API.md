The API is available via the path starting from the main script.

# ./ - The root
The API root gives back basic informations that are remaining constant during a session. The only exception is while changing from online to offline or vice-versa - if the user has been authorized, the API gives more information back.

# ./auth - Authentification information
The auth API manages the user authentification and gives back information about how the client could perform the authentification. The token received by OAuth2 is also postet to this path.

* GET
 * ./auth
 * ./auth/{word}
* POST
 *./auth

# ./character - Character Management

* GET
 * ./character 
 * ./character/current
 * ./character/create
 * ./character/{id}
* POST
 * ./character/create
 * ./character/current