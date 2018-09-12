This example shows how to use the Tyk Gateway and Identity Broker to allow users to access an API using their Github credentials. This uses an OAuth 2.0 flow, so you could swap out Github for other OAuth 2.0 providers.

# Prerequisites

For this example I am using:

* Gateway 1.6.1
* Dashboard 2.6.1
* Identity Broker 0.3 

# Application configuration

The application configuration should be set up as standard. See [configuring Tyk Identity Broker](/TykTechnologies/tyk-identity-broker/wiki/How-to-configure-Tyk-Identity-Broker).

# Process

## Create an OAuth 2.0 API in the Dashboard

Click *APIs*, then *Add new API*.

* Set **API Name** to `OAuth API`
* Set **Listen Path** to `/oauth-api/`
* Set **Authentication Mode** `OAuth 2.0`
* Set **Allowed Access Types** to `Client Credentials`
* Set **Allowed Authorize Types** to `Token`

Click *Save*.

Go back into your API definition and note the **API Id**, we will need this later.

## Create a policy for the API

Click *Policies*, then *Add Policy*.

* Set **Policy Name** to `OAuth API Policy`
* Set **Access Rights** to `OAuth API`

Click *Create*.

Note the **Policy Id** for the `OAuth API Policy`, we will need this later.

## Set up an OAuth client for the API

Click *APIs*, then *Actions* dropdown for the `OAuth API` and select *OAuth Clients*, then *Add New Client*.

* Set **Redirect URI** to the URL for your application e.g. `http://my-web-app.com`
* Set **Available Policies** to `OAuth API Policy`

Click *Add new client*.

Click *View* for the OAuth Client you just created.

Note the **Client Id** and **Client Secret**, we will need them later.

## Note your Dashboard credentials and Organisation Id.

Click *Users*, then *Actions* dropdown for the your user and select *Edit*.

Note the **Tyk Dashboard API Access Credentials** and **Organisation Id**, we will need them later.

## Set up Github OAuth application

Log into Github.

Go to your profile *Developer Settings*.

Click *New OAuth App*.

* Set **Authorization callback URL** to the URL from which your identity broker callback URL e.g. `http://ddbef94f.ngrok.io/auth/1/github/callback`.

## Set up Identity Broker profile

