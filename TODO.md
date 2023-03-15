TODO :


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