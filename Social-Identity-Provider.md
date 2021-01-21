The social provider is a thin wrapper around the excellent `goth` social auth library, modified slightly to work with a multi-tenant structure. The social provider should provide seamless integration with:

- Bitbucket
- Digital Ocean
- Dropbox
- Facebook
- GitHub
- Google+
- Lastfm
- Linkedin
- Spotify
- Twitch
- Twitter

The social provider is ideal for SSO-style logins for the dashboard or for the portal, for certain providers (mainly Google+), where email addresses are returned as part of the user data, a constraint can be added to validate the users domain. This is useful for Google For Business Apps users that want to grant access to their domain users for the dashboard.

## Examples 
We've outlined a series of example configurations below for use with the social handler.

  - [Authenticate a user for the portal using Google and a constraint](/TykTechnologies/tyk-identity-broker/wiki/Authenticate-a-user-for-the-dashboard-using-Google-and-a-constraint)
  - [Create an OAuth token (with redirect) for users logging into your webapp or iOS app via Google](/TykTechnologies/tyk-identity-broker/wiki/Create-an-OAuth-token-(with-redirect)-for-users-logging-into-your-web-app-or-iOS-app-via-Google)
  - [Authenticate a user for API access using Github OAuth](/TykTechnologies/tyk-identity-broker/wiki/Authenticate-a-user-for-API-access-using-Github-OAuth)
