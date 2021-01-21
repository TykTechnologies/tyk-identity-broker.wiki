The proxy identity provider is a generic solution to more legacy problems, as well as a way to handle flows such as basic auth access with third party providers or OAuth password grants where the request can just be passed through to the providing endpoint to return a direct response.

The proxy provider will take a request, proxy it to an upstream host, capture the response, and analyse it for triggers of "success", if the triggers come out as true, then the provider will treat the request as authenticated and hand over to the Identity Handler to perform whatever action is required with the user data.

Success can be triggered using three methods:

1. Response code - e.g. if this is an API request, a simple "200" response would suffice to act as a successful authentication
2. Response body exact match - You can have a base64 encoded body that you would expect as a successful match, if the two bodies are the same, then the request will be deemed successful
3. Regex - Most likely, the response might be dynamic (and return a response code, timestamp or other often changing parameter), in which case you may want to just match the response to a regex.

These can be used in conjunction as gates, e.g. a response must be 200 OK and match the regex in order to be marked as successful.

#### JSON Data and User names

The Proxy provider can do some clever things, such as extract JSON data from the response and decode it, as well as pull username data from the Basic Auth header (for example, if your identity provider supports dynamic basic auth).

## Examples
We've outlined a series of example configurations below for use with the proxy handler:

- [Logging into the dashboard using a proxy provider](/TykTechnologies/tyk-identity-broker/wiki/Logging-into-the-dashboard-using-a-proxy-provider)
- [Generating a standard Auth Token using a Proxy Provider](/TykTechnologies/tyk-identity-broker/wiki/Generating-a-standard-Auth-Token-using-a-Proxy-Provider)