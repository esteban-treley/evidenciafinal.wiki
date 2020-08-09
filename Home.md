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
**Principal** 
Es la clase donde se ejecuta toda la aplicación. 
_showMenu()_: esta funcion muestra el menú y navega por las diversas funciones.
_registerDoctor():_ esta funcion permite registrar un nuevo doctor, agregandolo al respectivo archivo csv.
_registerPatient():_ esta funcion permite registrar un nuevo paciente, agregandolo al respectivo archivo csv.
_registerDate():_ esta funcion permite registrar una nueva cita, agregandola al respectivo archivo csv.
_manageDates():_ esta funcion permite agregar un doctor y un paciente a una cita.
_getDoctors():_ esta funcion crea una lista de objetos de tipo doctor con los registros que están en el archivo Doctor.csv.
_getPatients():_ esta funcion crea una lista de objetos de tipo paciente con los registros que están en el archivo Patient.csv.
_getDates():_ esta funcion crea una lista de objetos de tipo date con los registros que están en el archivo Date.csv.
_showDates():_ esta funcion muestra todas las citas con sus doctores.

**Doctor:**
Esta clase contiene la información del doctor (id, nombre y especialidad), y con el metodo save() se guarde en su respectivo archivo.
Esta clase tiene tres atributos: _id_, _name_ y _speciality_.

Tiene sus diversos constructores, y sus setters y getters (de los atributos antes mencionados).
También cuenta con un método llamado _setConsecutiveId()_, que toma el ultimo ID registrado, agregandole su consecutivo, siendo el nuevo ID.
Por ultimo, cuenta con un método llamado _save()_, que guarda el nuevo registro en el archivo CSV. 

**Patient:**
Esta clase contiene la información del paciente (id, nombre), y con el metodo save() se guarde en su respectivo archivo.
Esta clase tiene tres atributos: _id_ y _name_.

Tiene sus diversos constructores, y sus setters y getters (de los atributos antes mencionados).
También cuenta con un método llamado _setConsecutiveId()_, que toma el ultimo ID registrado, agregandole su consecutivo, siendo el nuevo ID.
Por ultimo, cuenta con un método llamado _save()_, que guarda el nuevo registro en el archivo CSV.

**Date:**
Esta clase contiene la información del doctor (id, fecha, hora, motivo, id de doctor, id de paciente), y con el metodo save() se guarde en su respectivo archivo.
Esta clase tiene tres atributos: _id_, _date_, _time_, _doctorId_, _patientId_.

Tiene sus diversos constructores, y sus setters y getters (de los atributos antes mencionados).
También cuenta con un método llamado _setConsecutiveId()_, que toma el ultimo ID registrado, agregandole su consecutivo, siendo el nuevo ID.
Por ultimo, cuenta con un método llamado _save()_, que guarda el nuevo registro en el archivo CSV.

### Archivos
**Todos los archivos se guardan en la carpeta de la aplicacion llamada "db".** Los archivos existentes son Doctor.csv, Date.csv y Patient.csv.

### Pruebas
Para hacer pruebas, el usuario y contraseña son "admin" y "admin123", respectivamente.
**IMAGENES DE PRUEBA**
![Inicio Sesión](https://raw.githubusercontent.com/esteban-treley/evidenciafinal/master/IMGS/inicio_sesion.jpeg)
![Crear Doctor](https://raw.githubusercontent.com/esteban-treley/evidenciafinal/master/IMGS/crear_doctor.jpeg)
![Crear Paciente](https://raw.githubusercontent.com/esteban-treley/evidenciafinal/master/IMGS/crear_paciente.jpeg)![Administrar Cita](https://raw.githubusercontent.com/esteban-treley/evidenciafinal/master/IMGS/adm_citas.jpeg)![Lista de Citas](https://raw.githubusercontent.com/esteban-treley/evidenciafinal/master/IMGS/lista.jpeg)
## Diagrama de flujo
![Diagrama de flujo](https://raw.githubusercontent.com/esteban-treley/evidenciafinal/master/WhatsApp%20Image%202020-08-08%20at%206.57.35%20PM.jpeg)