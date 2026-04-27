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
###GIT Remote
Permite gestionar nuestras conexiones con los repositorios remotos, le 
dice a GIT local donde enviar o de donde traer la informacion
git remote - v Nos permite ver URL's exactas donde apunta nuestro repositorio
git remote add<apodo> "url" Vincula nuestro repo local con uno enla nube 
git remote set-url<apodo> "url" Cambia la URL donde apunta nuestro 
repositorio
###Multiples SSH
Es como tener una llave para cada puerta, una no abre la otra ¿no?, si una 
llave abre multiples puertas quiza deberiamos reconsiderar los cerrojos
###Configurar Multiples SSH
Paso 1: Generamos el SSH key con otro nombre 
ssh-keygen -t ed25519 -C "micorreo.gmail.com" -f ~/.ssh/id_miname
Paso 2: Creamos un archivo config para que no choquen las key
 #Cuenta Personal(la de siempre)
 Host github.com
  HostName github.com
  User git 
  IdentyFile ~/ssh/id_ed25519
 #Cuenta del otro Correo
 Host github-miname
  HostName github.com
  User git 
  IdentyFile ~/.ssh/id_miname
###Configuraciones Locales 
Las configuraciones Locales se imponen a las globales, y estas solo
funcionan para el repositorio en el que se aplican 
git config user.name "Mi nuevo Name"
git config user.email "micorreo@gmail.com"
###Git Checkout 
Es el comando quye nos permite desplazar el HEAD(nuestro puntero o
 lector actual)
###El Estado "Detached HEAD"
Normalmente el HEAD apunta a una Rama(que se mueve).En estado desacoplado el
HEAD apunta directamente a un Commit(que es fijo)
##Como ir y volver de un Commit 
Para ir atras debes hacer:
git checkout <hash_antiguo>
Y para volver al utimo hash de la rama
git checkout <rama>
###Buenas Practicas del Ckeckout 
No trabajes mucho tiempo en Detached HEAD
Limpia tu Directorio de Trabajo 
Usalo para aprender 

###Clase 5
Se cambio la fehca de entrega del trabajo y se definio la hora del examen 
del dia Sabado
Tambien se orgajizo los grupos para el trabajo Grupelmy se registraron los
grupos 
Este dia no hubieron diapositivas ni subtitulos pero basicamente aprendimos
connejemplos como funciona git flow 
tambien hicimos algunos checkouts 
###Clase 6 
git checkout develop
git fetch: mira las subramas apartir del log y no s muestra los cambios
realizados 
git pull origin develop
git merge -nn para saber cuando se hicieron los merge cuando aparecen commits
desconocidos
Tambien vimos como se van administrando las ramas y de ese modo tener
un manejo adecuado del trabajo en equipo 

### Clase 7

###Clase 8
Corrección de la clase anterior
Se aclaró que la configuración de reglas en GitHub no funcionó porque el nombre de la rama "Develop" estaba entre comillas. Al corregirlo, las reglas aplican a todos, incluso al admin.
Comandos enseñados

git stash -m "mensaje" — guarda cambios temporalmente sin hacer commit, útil cuando necesitas cambiar de rama sin perder trabajo.
git stash list — lista los cambios guardados en el stash.
git stash pop — recupera todos los cambios guardados.
git diff archivo — muestra diferencias entre el código actual y el staged.
git diff --staged archivo — muestra diferencias de archivos ya añadidos.
git diff rama1 rama2 — compara diferencias entre dos ramas.

Conflictos de merge
Se demostró qué pasa cuando dos personas tocan el mismo archivo y uno hace merge primero: el otro PR queda con conflicto. La solución es hacer git merge develop en tu rama, resolver los conflictos (en VS Code o Nano), y volver a subir.
Buenas prácticas recordadas

Borrar la rama después de mergear el PR.
Revisar siempre los PRs de los demás para anticipar conflictos.
