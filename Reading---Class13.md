A JSON web token, or JWT, is a standard that defines a way to securely transmit information between two systems as a JSON object. These tokens are signed using a secret which is defined by the server, or a public/private key pair. These web tokens are useful for several scenarios. These include:

- For authorization: this is a basic case where a user logs in to an application. Each following request to routes within that application will include the JWT which confirms permissions to access to various routes.
- For information exchange : information can be exchanged between two parties securely using JWT. Signatures can be verified to ensure users are who they say they are. 

The three parts of a JWT are:

- Header: this consists of two parts, the type of token and the signing algorithm
- Payload: this contains the claims which are facts and data about the entity. 
- Signature: uses the encoded header, payload, a secret, and the specified algorithm to sign the token.

Once the JWT is returned to the user, it can be used to access protected routes. The server's protected routes will check for the Authorization header, which will contain the token, it will grant the user access to the requested path.