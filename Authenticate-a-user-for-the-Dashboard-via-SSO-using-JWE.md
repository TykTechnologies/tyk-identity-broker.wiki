Since TIB 1.6.0, JWE is compatible with OIDC. To get started, simply enable it and specify the private key file. You can use the following profile as a starting point:

```
{
  "ID": "my-JWE-profile",
  "OrgID": "{ORGID}",
  "ActionType": "GenerateOrLoginUserProfile",
  "Type": "redirect",
  "ProviderName": "SocialProvider",
  "ProviderConfig": {
    "CallbackBaseURL": "{TIB-HOST}",
    "FailureRedirect": "{DASHBOARD-HOST}/?fail=true",
    "JWE": {
      "Enabled": true,
      "Private_key_location": "{private/key/path/or/cert-id.pem}",
    },
    "UseProviders": [
      {
        "DiscoverURL": "{IDP-.well-known/openid-configuration}",
        "Key": "{client-id}",
        "Secret": "{client-s3cr3t}",
        "Name": "openid-connect",
        "Scopes": [
          "openid",
          "email"
        ]
      }
    ]
  },
  "IdentityHandlerConfig": {
    "DashboardCredential": "{DASH-CREDENTIALS}"
  },
  "ReturnURL": "{DASBOARD-HOST}/tap"
}
```

To use JWE in Tyk Identity Broker (TIB), you need to load a certificate that contains both the public certificate and the private key. Here’s how to properly prepare and load the certificate:

Certificate Format
PEM Format: The certificate must be in PEM format, which includes:

- The public certificate section, starting with _-----BEGIN CERTIFICATE-----_ and ending with _-----END CERTIFICATE-----_.
- The private key section, starting with _-----BEGIN RSA PRIVATE KEY-----_ and ending with _-----END RSA PRIVATE KEY-----_.
- Combined Certificate: Both sections should be included in a single file, meaning you’ll concatenate the public certificate and the private key into one PEM file.