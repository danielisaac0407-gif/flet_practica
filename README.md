##CONVERSOR DE MONEDAS CON FLET 

##¿Como lo hicimos?
1.usamos estos comandos  para la creacion de la carpeta 
cd Documents
mkdir flet_practica
cd flet_practica 

2.creamos un entorno virtual con el siguiente comando y prendemos el entorno virtual 

python -m venv venv
venv\Scripts\activate

3.instalamos  flet 
pip install flet

4.verificamos si se instalo 
pip freeze

5.luego instalamos el requierements.txt
pip install -r requirements.txt

6.Lo que quiere decir que con un comando podemos crear
de manera automática la estructura de carpetas necesarias para la práctica, en
este caso el comando es: flet create

7.modificamos el main.py con el codigo que nos proporciono 

8.pues corremos el programa con el siguiente comando 

flet run

9.tenemos la opcion de correr el programa en android o ios 

en android 
flet run --android

en ios 
flet run –ios

para construir el apk con este comando 
flet build apk

10.gitignore

Entorno virtual
venv/
env/
ENV/
Archivos de Python compilados
pycache/
*.py[cod]
*$py.class
*.so
Archivos de distribución
build/
dist/
*.egg-info/
IDE y editores

.vscode/
.idea/
*.swp
*.swo
*~
Sistema operativo
.DS_Store
Thumbs.db
Archivos de dependencias
*.egg
*.whl
Archivos de configuración local
.env
.env.local

11.pues por ultimo mandamos todo a nuestro repositorio
