You authenticate with the Octopus Deploy API by providing an API key. See our documentation to learn [How to create an API Key](https://octopus.com/docs/api-and-integration/api/how-to-create-an-api-key)

Once you have a key, you can provide it to the API in the following ways:

 1. Through the `X-Octopus-ApiKey` HTTP header with all requests (preferred)
 2. Through the `X-NuGet-ApiKey` HTTP header with all requests
 3. As an `apikey` query string parameter with all requests (should only be used for simple requests)

If you are using integrated Windows Authentication to host the Octopus web portal, you may also need to provide windows authentication credentials seperately. How you do this will depend on the client framework you are using; for .NET developers, it can be done by setting:

    request.Credentials = CredentialCache.DefaultNetworkCredentials;
