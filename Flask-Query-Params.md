### Fetching query params from flask request

``` ?name_of_query_param1=2&&name_of_query_param1=9&&name_of_query_param2=good-morning```
```python
from flask import request

@app.route('/some-path')
def some_path():
    all_query_params = request.args
    query_param1 = all_query_params.get('name_of_query_param1')
    query_param2 = all_query_params.get('name_of_query_param2')
```

### Sample query param validation approach [ _basic_ ]
use this when you have one-line/simple validations on query params OR you want to have them in your main code only .

``` ?host=192.168.1.1&port=21```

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

**NOTE :**
This approach is - passing validation functions to request.args.get(type=`<valiadtion-function>`) , which is a wrong way .
In , `request.args.get(_type_)` , _type_ is provided by flask for typechecking & coercing to desired type , we are misusing it for validation purpose .

### Sample query param validation approach [ _Intermediate_ ]
use this when you have many validations on a query param OR you have too. many of them .
key specs : 
- Separate validation module
- Immutable result
- automated raising of 400 BAD REQUEST response

``` ?host=192.168.1.1&port=21```

```python
class QueryParamParser:

    def __init__(self, request) -> None:
        # Previously : Below two lines were in your main api function :-
        self._host :str =request.args.get("host",type=self.check_host)
        self._port :int =request.args.get("port",type=self.check_port)
    
    host = property(fget = lambda self: self._host, doc="Host Property")
    port = property(fget = lambda self: self._port, doc="Port Property")
    
    def check_host(self,v):
        """series of checks to be executed on host value. Else 400"""
        host :str = None
        ip_validating_regex :str = "^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])$"
        try:
            host=str(v)
            assert re.search(ip_validating_regex, v) 'IPv4 format required'
        except TypeError as e:
            abort(400, {'message': 'custom error message to appear in body. Incorrect Type.'})
        except AssertionError as e:
            abort(400, {'message': 'custom error message to appear in body. Incorrect Format.'})
        return host
    def check_port(self,n):
        """series of checks to be executed on port value. Else 400"""
        port :int = None
        try:
            port=int(n)
            assert port > 0 , 'positive integer required'
        except TypeError as e:
            abort(400, {'message': 'custom error message to appear in body. Incorrect Type.'})
        except AssertionError as e:
            abort(400, {'message': 'custom error message to appear in body. Invalid value'})
        return port

@app.route('/some-path')
def some_path():
    qparams = QueryParamParser(request)
    # host will be available as - qparams.host
    # port will be available as - qparams.port
    # ... continue code using host & port ...
    ...
```

**NOTE :**
This approach is - passing validation functions to request.args.get(type=`<valiadtion-function>`) , which is a wrong way .
In , `request.args.get(_type_)` , _type_ is provided by flask for typechecking & coercing to desired type , we are misusing it for validation purpose .


### Schema-Based query param validation approach

``` ?host=192.168.1.1&port=21```

```python
import dataclasses
from pyutils.typecheck import TypeCheck

ip_validating_regex :str = "^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])$"

@dataclasses.dataclass(frozen=True)
class Schema(TypeCheck):
    host: str
    port: int

    host_validator = lambda v: v if re.search(ip_validating_regex, v) else abort(400, {'message': 'Invalid Host', 'code': 'IP_CHECK'})


@app.route('/some-path')
def some_path():
    qparams = Schema(**request.args)
    
    # host = qparams.host # host will be available as - qparams.host
    # port = qparams.port # port will be available as - qparams.port
    # ... continue code using host & port ...
```
