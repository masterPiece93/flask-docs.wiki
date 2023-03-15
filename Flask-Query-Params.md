### Fetching query params from flask request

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

### Fetching query params from flask request with simple schema check

```python
import dataclasses


@dataclasses.dataclass()
class TypeCheck:
    def __post_init__(self):
        for (name, field_type) in self.__annotations__.items():
            if not isinstance(self.__dict__[name], field_type):
                current_type = type(self.__dict__[name])
                raise TypeError(f"The field `{name}` was assigned by `{current_type}` instead of `{field_type}`")


@dataclasses.dataclass()
class Schema(TypeCheck):
    host: str
    port: int

@app.route('/some-path')
def some_path():
    Schema(**request.args)
    ip_validating_regex :str = "^((25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])$"
    check_host = lambda v: v if re.search(ip_validating_regex, v) else abort(400)
    host :str = request.args.get('host', type=check_host)
    port :int = request.args.get('port', type=int)
    # ... continue code using host & port ...
```

`TODO: futuristic approach : direct sql binding , custom queryparam string parser`

```
'''#
class QueryParamParser:
    """
    USAGE :
    qparams = QueryParams(request)
    qparams.required('host',type=str,checker=lambda host: re.match(r'[d+]:[d+]:[d+]:[d+]',host))
    qparams.required('port',type=int,checker=lambda host: re.match(r'[d+]:[d+]:[d+]:[d+]',host))
    qparams.optional('name',type=str,default='admin',checker=lambda host: re.match(r'[d+]:[d+]:[d+]:[d+]',host))
    all_filters = qparams.extract()
    all_filters.host
    """
    def __init__(self,request) -> None:
        self._request = request
        self.__map = dict()
    @property
    def names(self) -> tuple:
        return self.__names
    def required(self,name :str, type :object, checker=lambda x:x) -> None:
        """
        add name : register a check function .
        """
        ...
    def optional(self,name :str, type :object, checker=lambda x:x) -> None:
        """
        add name : register a check function .
        """
        ...
    def extract(self) -> namedtuple:
        """
        execute __run_checks .
        form a namedtuple & return
        """
        ...
    def __run_checks(self) ->None:
        """
        run all check functions
        """
        ...
#'''
```

```
import dataclasses


@dataclasses.dataclass()
class TypeCheck:
    def __post_init__(self):
        for (name, field_type) in self.__annotations__.items():
            if not isinstance(self.__dict__[name], field_type):
                current_type = type(self.__dict__[name])
                raise TypeError(f"The field `{name}` was assigned by `{current_type}` instead of `{field_type}`")


@dataclasses.dataclass()
class MyClass(TypeCheck):
    name: str
    age: int
    bio: dict


obj1 = MyClass(name="1",age=23,bio={"desc":"i am cool"})

@dataclasses.dataclass()
class Args(TypeCheck):
    name: str
    age: int
    bio: dict
def f(name, age, bio):
    Args(name,age,bio)
    
f("ankit",30,{})
```