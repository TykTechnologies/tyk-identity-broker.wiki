Tyk Identity Broker comes with a few providers built-in, these are specialised around a few use cases, but we focus primarily on:

- Enabling easy access via social logins to the developer portal (e.g. Github login)
- Enabling internal access to the dashboard (e.g. via LDAP/ActiveDirectory)
- Enabling easy token generation from a third party for things such as mobile apps and webapps without complex configuration

This next section outlines how to configure the various built-in providers.

### Social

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

The social provider is ideal for SSO-style logins for the dashboard or for the portal, for certain providers (mainly Google+), where email addresses are returned as part fo the user data, a constraint can be added to validate the users domain. This is useful for Google For Business Apss users taht want to grant access to their domain users for the dashboard.

We've outlined a series of example configurations below for use with the social handler.