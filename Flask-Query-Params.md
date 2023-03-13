### Fetching query params from flask request

`sample` :
``` ?host=192.168.1.1&port=21```

`basic usage` :
```python

@app.route('/some-path')
def some_path():
    ip_validating_regex :str = "^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])$"
    check_host = lambda v: v if re.search(ip_validating_regex, v) else abort(400)
    host :str = request.args.get('host', type=check_host)
    port :int = request.args.get('port', type=int)
    # ... continue code using host & port ...
    ...
```