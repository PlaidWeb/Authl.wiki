```python
class Handler:
    def __str__(self):
        """ Returns a unique identifier for registering this handler with the Authl instance """
        return id(self)

    def handles_url(self, url):
        """ Returns True if this handler can handle this URL
        e.g. a Twitter OAuth Handler would be configured to return True if it matches r'(https?://)twitter\.com/(user/)?'
        """
        pass

    def handles_page(self, headers, content):
        """ Returns True if this handler can handle the page based on headers
        e.g. OpenIDHandler returns True if headers.links or the page links contain rel="openid.server"
        """
        pass

    def initiate_auth(self, url, return_to):
        """ Initiates a remote auth request for the URL, with the specified return URL.

        Returns a Disposition object to the browser
        """
        pass

    def check_client_verification(self, url, get, data):
        """ Checks the authorization of an incoming verification from the client.

        Params:
            url -- the full URL of the verification
            get -- the GET parameters for the verification
            data -- the POST parameters for the verification

        Returns a Disposition object to the browser
        """

    def check_provider_verification(self, url, get, data):
        """ Checks the authorization of an incoming verification from the provider.

        Params: see check_client_verification

        Returns: ???
        """
```
