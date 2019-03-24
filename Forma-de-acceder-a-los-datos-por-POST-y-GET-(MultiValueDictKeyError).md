### Actualmente tal se accede a los datos mediante:

`if request.method == "POST":`

`data = request.POST`

`limit_date = data['limit_date']`

Esta forma hace que si no existe limit_date por ejemplo, de un error **MultiValueDictKeyError** dado que data es un diccionario de valores. 
### Buscando he visto que deberíamos usar la siguiente forma:

`if request.method == "POST":`

`data = request.POST`

`limit_date = data.get('limit_date')`

Ya que de esta forma en lugar de devolver un error, si limit_date no existe devuelve **None**.