## OAuth2Provider

#### Constructor

```js
new OAuth2Provider (StorageProvider, {
    clientId: ***, // your Client/App Id
    clientSecret: ***, // your Client/App Secret

    accessTokenUrl: '***', // oAuth2 3rd party access token URL
    authorizeUrl: '***' // oAuth2 3rd party access authorization URL
});
```

#### Public Methods and Properties

**authProvider.get(url, access_token, function (err, data) {});**

Performs a secure call (using the auth token) to the 3rd party service, usually to get some specific user information based on the previously generated token 