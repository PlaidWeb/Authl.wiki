Very rough idea for how a Flask app might look:

```python

app = Flask(...)
auth = authl.Authl(handlers=[
    authl.handlers.OpenIDHandler(),
    authl.handlers.TwitterHandler(oauth_key=..., ...),  # inherits from authl.OAuthHandler
    authl.handlers.MastodonHandler(...),
    authl.handlers.EmailHandler(check_message='check_email.html')])

@app.route('/login')
@app.route('/login/<path:redir_to>')
def login_page(profile_url=None, redir_to=None):
    if not profile_url:
        return render_template('login_form.html', redir=redir_to)

    handler = auth.get_handler_for_url(profile_url)
    disposition = handler.initiate_auth(profile_url, url_for(login_verified, _external=True, handler_id=id(handler), redir_to=redir_to))
    return handle_disposition(disposition)

@app.route('/auth/<str:handler_id>/<path:redir_to>')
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
