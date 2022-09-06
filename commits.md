# ¿Como hacer mi commit?

Escribir buenos mensajes de commit nos ayudará a entender posibles errores en el futuro o cuando busquemos optimizar el código. A continuación se muestra algunas reglas simples si planea aportar en el proyecto.

Estrutura de un commit:
```
[verbo imperativo]            #([número de issues])
^----------------^ ^-------^  ^-------------------^
    │                 │           └--> Referencia a un issue
    │                 └--> Descripción de los cambios
    └ -------> Tipo del cambio
```
Ejemplo: 
- `git commit -m "Change the default system color(#7)"`
- `git commit -m "Fix cache issue (#45)"`

Use 50 carácteres como máximo en el encabezado:
- `git commit -m "Add new search feature and change typography to improve performance"` ❌
- `git commit -m "Add new search feature"` ✅

No uses punto final ni puntos suspensivos en tus mensajes:
- `git commit -m "Add new search feature."` ❌
- `git commit -m "Fix a problem with the topbar..."` ❌
- `git commit -m "Change the default system color"` ✅

Añade todo el contexto que sea necesario en el cuerpo del commit (opcional):

1. `git commit` (se te abrirá una nueva consola) 

Verbos permitidos:
- **Add**: Cuando se agrega nuevo código 
- **Change**: cuando se realiza cambios en la estructura del código
- **Remove**: Cuando se elimina código o scripts
- **Optimize**: Cambios que mejoran el rendimiento
- **Fix**: Solución a errores dentro del código
- **Build**: Cuando se realizan tareas de despliegue, instalación de paquete o librerias, cambios relacionados a devops.
- **Static**: Cuando se agregan, modifina o eliminan todo tipo de archivos que no sean código (imagenes, texto, etc)