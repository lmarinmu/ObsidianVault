
2025-04-17 09:45

Status:

Tags:

## Python Lambda

A lambda function is a small anonymous function.
A lambda function can take any number of arguments, but can only have one expression.

```python
x = lambda a, b, c : a + b + c  
print(x(5, 6, 2))
```

## Python Eval

The `eval()` function evaluates the specified expression, if the expression is a legal Python statement, it will be executed.

### Syntax

eval(_expression_, _globals_, _locals_)
### Parameter Values

| Parameter    | Description                                         |
| ------------ | --------------------------------------------------- |
| _expression_ | A String, that will be evaluated as Python code     |
| _globals_    | Optional. A dictionary containing global parameters |
| _locals_     | Optional. A dictionary containing local parameters  |

```python
funciones = {k: getattr(math,k) for k in dir(math) if not k.startswith("__")} # creamos un diccionario con lo atributos o funciones de math, para pasarselo a eval para que tenga en cuenta sin el usuario tener que escribir math

funciones.update({"pi" : math.pi, "e": math.e})  # aseguramos que 'pi' y 'e' estén

f = lambda x: eval(expr, {"__builtins__": {}}, {**funciones, "x": x})
```

so this is the way you'd read math expressions in python the global argument that we passes apparently makes it so that the user cannot input malicious expressions, then we pass our own dictionary so that the user doesn't have to write math before every expression, also that syntax makes it so that we are adding another entry to the dictionary and pass the updated dictionary with the value of x
# References