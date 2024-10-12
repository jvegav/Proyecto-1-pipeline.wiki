## Desarrollo de la aplicación y justificación
* **Descripción del usuario:** los posibles usuarios u organizaciones que van a utilizar esta aplicación es la UNFPA y las entidades públicas que quieran tener acceso a un modelo de clasificación de ODS según los comentarios de la población.
* **Conexión entre aplicación y proceso del negocio:** Esta aplicación permite a los usuarios usar el modelo de clasificación y reentrenarlo en caso de ser necesario con facilidad. Solo tienen que subir un archivo que contenga la información y recibirán la información pertinente para hacer uso del modelo. 
* **Importancia de la aplicación:** esta aplicación le permitirá al a los usuarios clasificar los ODS sin necesidad de tener un encargado de hacerlo manualmente y poder desarrollar técnicas para mejorar el cumplimiento de las ODS's. Además, permite poder cambiar el contexto, objetivos o el grupo objetivo del negocio, por ende, no es necesario crear un nuevo modelo, sino que este se puede adaptar
## Resultados
https://uniandes-my.sharepoint.com/:v:/g/personal/d_fuentese_uniandes_edu_co/EbNGzqP5tFJAmukACmhrWJsBgfSMhCs9i3kZNj28v5F_sw?e=qkkzdS

## Trabajo en equipo
* **Líder del proyecto:** Josue Vega
* **Ingeniero de datos:** Josue Vega
* **Ingeniero de software responsable del diseño de la aplicación y resultados:** Daniel Fuentes
* **Ingeniero de software responsable de desarrollar la aplicación final:** Julian Contreras
### Reuniones
#### Reunión de lanzamiento y planeación 
Se definieron los roles descritos en el trabajo de equipo y los mencionados en la sección de Roles. Adicionalmente, se planearon las reuniones de seguimiento y los avances que se deberían tener para ese momento. 
Para la API se plantearon estas ideas:
* Definir dos endpoints cada uno con las funcionalidades distintas que se requieren.
* Posibilidad de guardar de nuevo el archivo .joblib cada vez que se haga un reentrenamiento para que si se hace una nueva predicción, se realice con los datos y el modelo del reentrenamiento.
* 
Para la aplicación se plantearon estas ideas:
* Aplicación en react para tener mayor organización de los componentes y tener actualización inmediata con respuesta de la API.
* La aplicación tendrá separada las 2 funcionalidades.
* Los resultados se mostraran en una tabla o de una forma que sea clara de entender.
#### Reunión de seguimiento 1
* Se terminó la implementación de la API.
* Se realizó la documentación de la API
* Se explicó el funcionamiento de la API y la inicialización.
* Se definió el tiempo y estructura de la aplicación.
#### Reunión de seguimiento 2
* Se terminó la implementación de la aplicación.
* Se hicieron pruebas del funcionamiento y conexión de aplicación con la API.
* Se hicieron archivos de prueba para realizar los test.
#### Reunión de finalización
* Se realizó el video explicando la aplicación y los resultados.
* Se realizó la wiki con los entregables y documentación extra.
* Se hizo envío del proyecto.
### Roles
#### Aporte Josue (33.33)
Josué supervisó que las tareas delegadas entre los diferentes miembros se cumplieran en las fechas establecidas.

Como **ingeniero de datos**, se encargó del entendimiento de datos, la dirección del proceso de limpieza de los mismos y la implementación de la API para los procesos anterior por medio de peticiones POST.

**Horas:** 6 horas

**Retos:** acondicionar el pipeline de la entrega pasada para recibir los archivos y enviar las respuestas por medio de las peticiones realizadas
#### Aporte Daniel (33.33)
Como **ingeniero de software responsable del diseño de la aplicación y resultados** se encargó del diseño de la aplicación, así como la apariencia como la navegabilidad que este debería tener. Además, se encargó de la creación de datos para probar la aplicación con el fin de presentar los resultados en el video e interpretarlos.

**Horas:** 4 horas

**Retos:** realizar las pruebas y corregir los errores que se presentaron con las peticiones y la muestra de resultados
#### Aporte Julian (33.33)
Como **ingeniero de software responsable de desarrollar la aplicación final** implementó el diseño de la aplicación, dio funcionalidad a las distintas pantallas, la conexión con la API y a la visualización de los respuestas de la API

**Horas:** 4 horas

**Retos:** procesar los archivos csv a formato json para el uso de la API.