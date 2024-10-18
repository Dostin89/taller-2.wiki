1.    Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash


![image](https://github.com/user-attachments/assets/1ca35693-4fd4-4b84-9a8f-1f124535b9d9)

2.    Crear un proyecto con el IDE de programación Netbeans, llamado proyecto01, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.

![image](https://github.com/user-attachments/assets/1fb518a6-8315-4b33-a71b-16f152314136)


3.    En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente dicha información al ejecutar el programa:

Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
Recuerde usar la sentencia

System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
![image](https://github.com/user-attachments/assets/27998d25-e9e2-4049-a695-2e2f1521f8e8)


4.    Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
![image](https://github.com/user-attachments/assets/f24a52ac-c888-4194-a1da-112207d08ec0)


5.    Ejecutar el comando

git status
![image](https://github.com/user-attachments/assets/961c89ad-82ce-4230-bf6d-6815b71885d6)


Analizar la salida en consola

6.    Ejecutar el comando

git add .
![image](https://github.com/user-attachments/assets/f001e36c-3d43-4afb-a1ad-59510608ee01)


7.    Ejecutar el comando

git commit -a -m "primer commit"
![image](https://github.com/user-attachments/assets/a1d0406d-680a-4623-813d-dc75426f8c70)


8.    Ejecutar el comando

git push
![image](https://github.com/user-attachments/assets/be06b54a-6967-49a4-a885-e68906472cf8)


Es posible que deba usar el proceso de autenticación con el token (creado previamente)

9.    Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, debe revisar los casos previos.
![image](https://github.com/user-attachments/assets/a80ed737-6b4f-4538-8580-e4fb1e9e6853)


10.   Modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
![image](https://github.com/user-attachments/assets/c58693f2-ac7b-4987-8bb1-f8fde582691c)


11.Ejecutar el comando

git add .
![image](https://github.com/user-attachments/assets/8db2511e-3cb7-4d2c-8fe6-a6800baddb72)


En esta circunstacia el comando git add sería opcional; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12.Ejecutar el comando

git commit -a -m "segundo commit"
![image](https://github.com/user-attachments/assets/2b8ef0f3-6f94-4435-a3da-f45ae64a6d8c)

13.  Ejecutar el comando

git push
![image](https://github.com/user-attachments/assets/5006134c-29cc-4400-adc2-0a6611ac4ca7)


14.  Verificar que el repositorio en su cuenta de github esté actualizado.
![image](https://github.com/user-attachments/assets/036cf467-3002-4489-ab4b-0e6bf077e00e)


15.  Crear un proyecto con el IDE de programación Netbeans, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
![image](https://github.com/user-attachments/assets/c27f9d46-5055-4a62-9d03-b5001edabc90)

16.  En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
![image](https://github.com/user-attachments/assets/3f8eed87-1078-465a-a2c0-dd76f505decd)


17.  Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
![image](https://github.com/user-attachments/assets/43331f5b-b329-40a8-8147-47a34c6a2c5f)


18.  Ejecutar el comando

git status

Analizar la salida en consola
![image](https://github.com/user-attachments/assets/d439ddfd-df3a-41fc-ae85-a587f3c6937f)


19.  Ejecutar el comando

git add .
![image](https://github.com/user-attachments/assets/580a5b11-de6e-45ef-bb08-8f012d8f7960)


20.  Ejecutar el comando

git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
![image](https://github.com/user-attachments/assets/55b668ba-575d-4b99-b340-e64169f776c4)


21.  Ejecutar el comando

git push
![image](https://github.com/user-attachments/assets/90b5c86d-4718-462e-a9ba-0a259afa152f)


22.  Verificar que el repositorio en su cuenta de github esté actualizado.
![image](https://github.com/user-attachments/assets/2202be1e-0b58-4c5e-8d9d-4a36e3efc920)


A continuación, se resume/ lista los comandos más usados en Git. Si alguno de ellos, le resulta nuevo, se sugiere ejecutarlo y analizar la salida.

CONFIGURACIÓN BÁSICA

Configurar nombre que salen en los commits
git config --global user.name "Nombre Usuario"

Configurar Email
git config --global user.email userName@gmail.com

INICIANDO REPOSITORIO

Iniciamos GIT en la carpeta donde esta el proyecto
git init

Clonamos el repositorio de github o bitbucket
git clone <url>

Añadimos todos los archivos para el commit
git add .

Aplicamos  el primer commit
git commit -m "Texto que identifique por que se hizo el commit"

Subimos al repositorio
git push origin master

GIT LOG

Muestra los logs de los commits
git log

Muestras los cambios en los commits
git log --oneline --stat

Muestra graficos de los commits
git log --oneline --graph