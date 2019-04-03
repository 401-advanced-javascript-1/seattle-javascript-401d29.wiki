OAuth is an important aspect of online access delegation.  It's how users allow access to their information from other sites without giving them passwords.  The important members of the OAuth process include:

- The client: this is the third party that is trying to access the user's information
- The API: this is the server used to access the user's information
- Authorization server: the server that enables the user to select whether or not to grant access
- The user: this is the person giving access

To enable the OAuth process, your application needs to be registered with the service provider. A URI is provided so the service will only redirect users to a registered URI.  This prevents interception of tokens during the authorization process. 

Once registered, the OAuth process can commence.  First, authorization from the user needs to be confirmed. Once this is confirmed, the service redirects back to your site with an authorization code. Next, the server will exchange the authorization code for an access token. This token can be exchanged each time access is required. And that's the basic approach to OAuth.