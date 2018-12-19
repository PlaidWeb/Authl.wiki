```python

class Authl:
    def __init__(handlers=None):
        self.handlers = handlers or []
        self._handler_map = {id(h):h for h in handlers}

    def add_handler(handler):
        self.handlers.append(handlers)
        self._handler_map[id(handler)] = handler

    def get_handler_for_url(url):
        for h in handlers:
            if h.handles_url(url):
                return h

        request = requests.get(url)
        for h in handlers:
            if h.handles_page(request.headers, request.text):
                return h

        return None

    def get_handler(handler_id):
        return self._handler_map.get(handler_id)

```