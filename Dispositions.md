Return types for the handlers to tell the web app what to do with an API response.

```python

class Disposition:
    """ Base class for all response dispositions """
    pass

class Redirect(Disposition):
    """ A disposition that indicates that the request should redirect to another URL """
    def __init__(self, url):
        self.url = url

class Verified(Disposition):
    """ A disposition that indicates that the user is verified; it is now up to the
    web app to add that authorization to the user session and redirect the client to the actual view
    """
    def __init__(self, identity):
        self.identity = identity

class Notify(Disposition):
    """ A disposition that indicates that a notification should be sent to the user (e.g. "check your email").

    For localization/generality purposes this will probably be configured in the handler by the web app,
    e.g.

    Authl.add_handler(authl.EmailHandler(check_message=('templates/check_email.html'), send_email=some_function)
    """
    def __init__(self, message, url):
        self.message = message
        self.url = url


class Error(Disposition):
    """ A disposition that indicates that authorization failed. This will probably be subclassed with
    specific failure types. """
    pass
```