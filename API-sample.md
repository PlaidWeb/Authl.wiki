Very rough idea for how a Flask app might look:

```python

app = Flask(...)
auth = authl.Authl(handlers=[
    authl.handlers.OpenIDHandler(),
    authl.handlers.TwitterHandler(oauth_key=..., ...),  # inherits from authl.OAuthHandler
    authl.handlers.MastodonHandler(...),
    authl.handlers.EmailHandler(check_message={'template':'check_email.html'},send_email=send_login_email)])

@app.route('/_login')
@app.route('/_login/<path:redir_to>')
def login_page(profile_url=None, redir_to=None):
    if not profile_url:
        return render_template('login_form.html', redir=redir_to, handlers=authl.handlers)

    handler = auth.get_handler_for_url(profile_url)
    if not handler:
        return render_template('unknown_handler.html', profile_url=profile_url)

    disposition = handler.initiate_auth(profile_url,
                                        url_for(login_verified,
                                                _external=True,
                                                handler_id=id(handler),
                                                redir_to=redir_to))
    return handle_disposition(disposition)

@app.route('/_auth/<str:handler_id>/<path:redir_to>')
def login_verified(handler_id, redir_to):
    handler = auth.get_handler(handler)
    disposition = handler.check_client_verification(request.url, request.args, request.data)
    return handle_disposition(disposition)

def handle_disposition(disposition):
    if isinstance(disposition, authl.disposition.Redirect):
        return redirect(disposition.url)
    if isinstance(disposition, authl.disposition.Error):
        return render_template('auth_error.html', error=disposition), disposition.code
    if isinstance(disposition, authl.disposition.Verified):
        session.set('remote-user', disposition.identity)
        return redirect(redir_to)
    if isinstance(disposition, authl.disposition.Notification):
        return render_template(disposition.message.get('template'), **disposition.message.args)

@app.route('/_api/valid_profile')
def is_supported_profile(url):
    """ AJAXy handler for the login page """
    return json.dumps(auth.get_handler(url) is not None), {'content-type':'text/json'}
```


How this flow takes place:

1. User accesses a page at, say, `http://example.com/blog/12345` which has a login link. The login link points to `http://example.com/_login/blog/12345`.
2. User clicks on that link. The `_login` endpoint renders the `login_form.html` template with a `redir_to` of `blog/12345` (which gets passed in as an `<input type="HIDDEN">` into the login form)
3. User enters their profile URL (`http://user.example.com`) into the login form and submits, which then sends the user to `http://example.com/_login/blog/12345?profile_url=http%3A%2F%2Fuser.example.com` or maybe we use POST args for this, doesn't really matter)
4. The `_login` endpoint now asks the Authl instance which handler to use, which it finds out either by URL matching or by fetching the page and seeing what `<link rel>`s there are. Let's say it comes back with `<link rel="openid.server">` and thus matches the OpenID handler.
5. The OpenID handler does its thing and returns a redirection URL to the `_login` endpoint, which then redirects the client to the user's OpenID provider with an appropriate `return_to` URL, which will be something like `http://example.com/_auth/237498732/blog/12345?openid.foo=bar&openid.baz=quux`).
6. The user logs in to their provider, and gets redirected back to the `return_to` URL, which gets handled by the `_auth` endpoint.
7. The `_auth` endpoint asks the OpenID handler, "Hey, who is this?" The OpenID handler returns a `Verified` disposition that says, "Oh, it's `http://user.example.com/`. So the `_auth` endpoint sets the session data accordingly and then redirects the user back to `http://example.com/blog/12345`, which now knows the user's identity.

If the user provides an email address (say, `user@example.com`), then the `_login` endpoint does something like this:

1. The email handler calls the app-provided function `send_login_email`, which builds an email message with a provided login URL (which will be something like `http://example.com/_auth/92821331/blog/12345?user=user%40example.com&signature=3298AFEC23892`) and sends it to the profile email address
2. It returns a `Notification` disposition, which the app configured to contain a payload with the "Please check your email" webpage template.
3. The user hopefully receives an email, and clicks on the URL
4. The `_auth` endpoint checks the signature against the rest of the URL, decides that it's working, and returns a `Verified` disposition that says, "Oh, it's `user@example.com`," which sets the session data accordingly and then redirects the user back to `http://example.com/blog/12345`.

Also, the login form itself has an `on_change` event handler such that when a URL has been entered into the profile URL field, it sends the URL field to `http://example.com/_api/valid_profile?url=whatever` which just returns if there's a valid handler for the URL, and maybe marks the form non-submittable if it's `False`.