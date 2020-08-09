# Evidencia Final
### Esteban Treviño Leyva, 2893593

## Uso
Esta aplicación sirve para administrar los registros de citas, doctores y pacientes de una clínica u hospital.

## Requerimientos
* El programa se desarrolló con Java 11, por lo que es necesario tenerlo instalado.

## Como generar .JAR
### Netbeans
Click izquierdo en el proyecto (aparto de proyectos), y ejecutar Build with dependencies. 
Se creará un archivo JAR en target.
Posteriormente, abrir consola y ejecutar java -cp [ruta de archivo .jar] com.mycompany.evidencia.Principal

## Información del sistema
### Clases
**Principal:** es la clase donde se ejecuta toda la aplicación. 
**Doctor:** esta clase contiene la información del doctor (id, nombre y especialidad), y con el metodo save() se guarde en su respectivo archivo.
**Patient:** esta clase contiene la información del paciente (id, nombre), y con el metodo save() se guarde en su respectivo archivo.
**Date:** esta clase contiene la información del doctor (id, fecha, hora, motivo, id de doctor, id de paciente), y con el metodo save() se guarde en su respectivo archivo.

### Archivos
**Todos los archivos se guardan en la carpeta de la aplicacion llamada "db".** Los archivos existentes son Doctor.csv, Date.csv y Patient.csv.

### Pruebas
Para hacer pruebas, el usuario y contraseña son "admin" y "admin123", respectivamente.

## Diagrama de flujo
![Diagrama de flujo](https://raw.githubusercontent.com/esteban-treley/evidenciafinal/master/WhatsApp%20Image%202020-08-08%20at%206.57.35%20PM.jpeg)