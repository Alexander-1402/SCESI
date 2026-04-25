# Trabajo Invididual 
Alexander Hinojosa Granados 
##Clase 1
### ¿Que es GIT?
Es un sistema de Control o Distribucion de Versiones
Nos permite guardar archivos y las versiones de estos a lo
largo del tiempo de manera local
### ¿Como nacio GIT?
Linus Torvalds tuvo rpoblemas con BitKeeper
y creo su propio repositorio. En caso 2 a 3 semanas creo GIT
### ¿Como instalar GIT?
En linux podemos hacerlo desde la terminal con un comando 
sudo apt-get install git
En windows pude haerse descargandolo de la pagina de GIT
### Configuraciones Basicas 
git config --global user.name"Nombre"
git config --global user.email"email"
### Explicacion y Tarea
Explico como calificara y dio una tarea

##Clase2
### States y Commits
Dentro de esto no explico los estados de GIT que son 3 
1.- Directorio de Trabajo(Modificado)
2.- Stage Area(Preparado)
3.- Repositorio Local(Confirmado)
### Directorio de Trabajo(Modificado)
GIT observa tus archivos y los cataloga en
 
UNTRACKED 

MODIFIED

tambien aca vimos que podiamos descartar cambios hechos o restaurar archivos
borrados con: git restore nombre del archivo

tambien vimos que para que un archivo no sea observado por git 

entramos al archivo de gitignore con nano .gitignore y aca ponemos el 
archivo que no queremos subir 
 git status para ver los cambios hechos 
### Stage Area 
Nos permite seleccionar que archivos modificados se incluiran en el siguiente
commit(guardado) y cuales no 
Para traer un archivo al stage area lo que hacemos es:
git add archivo (agrega el archivo lo hace uno por uno)
git add . (agrega todos los archivos que esten observados por GIT)
git restore --stage (para recuperar el archivo de stage)
### Repositorio Local(Confirmado)
Es la ultima fase , aqui es donde le decimos al repositorio que cree el punto
de guardado para que todos los cambios que estan en staged pasen a ser parte
del historial 
git commit -m mensaje
si quieres deshacer el ultimo commit el comando simple es 
git reset --soft HEAD~1 
### Buenas Practicas
Los commits deben hacerse cada que terminemos algo pequeño pero que cambie 
la funcionalidad 
Debemos hacer buenos commits 
Deben ser descriptivos
1.- Usa vervos imperativos Add, Change, Fix, Remove
2.- No uses punto final ni puntos suspensivos en los mensajes 
3.- Usa como maximo 50 caracteres
4.- Usa un prefijo para tus commits para hacerlos mas semánticos
feat, fix, perf, build, ci, docs, refactor, style, test
git commit -m tipo de commit: descripcion
5.- Añade todo el contexto que sea necesario en el cuerpo del commit
git commit para poder escribir una contexto mas descriptibo o mas largo
prefijo: Titulo del commit 
##Clase 3 
### Crear cuenta de GitHub
LO recoemndado es hacerlo con la cuenta personal de google no la 
institucional
Tambien vimos que GIT no es igual a Github
### Crear Nuevo Repositorio

Ponemos el nombre del Repositorio y la descripcion si queremos, la 
visivilidad puede ser Publica o Privada
### Configuramos el SSH

El SSH nos ayuda a conectar el git con github 
creamos una llave con el ssh key 
### Configuramos el repositorio y lo clonamos 
Explico como iniciar con el repositorio y tambien lo clonamos, 
### Readme en el perfil de github
Tenemos la opcion de editar el readme de nuestra cuenta de github por 5 
puntos
## Clase 4
