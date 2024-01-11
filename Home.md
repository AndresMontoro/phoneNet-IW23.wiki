# Planificación
## Roles asignados

**Roles de la metodología Scrum**
* Scrum Master: Todos.
* Product owner: Todos.
* Arquitecto software: Todos.
* Analista: Todos.
* Diseñador: Todos.
* Programador: Todos.
* Tester: Todos.
* Administrador de sistemas: Todos.

## Periodicidad y ubicación de reuniones
**La planificación y ubicación de las reuniones es la siguiente:**
Daily Scrum: reunión de 15 mins online en la que discutiremos qué se ha hecho.
Sprint Planning: reunión presencial en la ESI en la que decidiremos los objetivos del siguiente sprint y cómo los implementaremos.
Sprint Review Meeting: reunión online en la que veremos el resultado de la Sprint (cada sprint durará dos semanas.
Sprint Restrospective Meeting: reunión presencial en la ESI en la que veremos las impresiones del sprint y posibles mejoras.

## Roadmap del proyecto
Definido en los MileStore del proyecto.


## Definición del DONE
Un ticket se dará por DONE cuando esté subido al repositorio, habiendo sido previamente testeado.

## Gestión de conflictos
1. Un compañero deja el grupo.
>* Comunicación abierta.
>* Reasignación de tareas.
>* Incorporación de un nuevo miembro a ser posible.

2. Diferencias en la visión del proyecto.
>* Reunión de alineación.
>* Flexibilidad.

3. Falta de comunicación.
>* Establecer canales de comunicación claros.
>* Reuniones regulares.
>* Feedback constructivo.

4. Conflictos personales entre miembros del equipo.
>* Intervención temprana.
>* Mediación.
>* Establecer normas de comportamiento.

5. Problemas de gestión del tiempo.
>* Planificación efectiva.

6. Falta de compromiso.
>* Reunión de equipo.
>* Establecer metas claras.
>* Reconocimiento de desempeño.

7. Falta de habilidades.
>* Identificación de las habilidades faltantes.
>* Intercambio de conocimientos entre los miembros del equipo.
>* Adquisición de nuevos conocimientos y habilidades por métodos externos.

8. Falta de motivación.
>* Reunión de motivación.
>* Rotación de tareas.

## Selección de herramientas
**Las herramientas que utilizaremos para el desarrollo del proyecto son:**
1. Visual Studio Code: se han incorporado extensiones específicas para mejorar la productividad y la experiencia de codificación. Algunas extensiones son:
>* Language Support for Java.
>* Spring Boot Tools. Proporciona soporte a la hora de codificar los archivos .java específicos de Spring, así como el application properties y el application.yml. También permite depurar y ejecutar el proyecto desde el IDE.
>* GitHub Copilot. Para agilizar el proceso de codificación.
2. Xampp: paquete que incluye Apache y MariaDB entre otros, facilitando la configuración de un entorno de desarrollo local. MariaDB se utiliza como sistema de gestión de base de datos relacional, proporcionando una solución robusta y de alto rendimiento.
3. Amazon Web Services. Para realizar un despliegue rápido y seguro del proyecto.
4. MySQL Workbench. Para trabajar con la base de datos de forma remota, conectando esta a Amazon Web Services.
5. Lucid.App y Icepanel.io. Para el diseño de diagramas.
6. Git. Para el control de versiones.
7. Discord y WhatsApp. Para las reuniones online y la comunicación general respectivamente.

# Requisitos del Sistema.
## Objetivos de Negocio.

Una empresa de telecomunicaciones que se posiciona como Operadora Móvil Virtual (OMV), recientemente establecida, se encuentra en la necesidad imperante de desarrollar un innovador software. Este software está concebido con la finalidad de proporcionar a sus clientes una experiencia fluida y accesible para llevar a cabo las gestiones cotidianas relacionadas con la contratación de servicios y la consulta de consumos.

En pos de optimizar la interacción y satisfacción de los usuarios, se proyecta la creación de un entorno virtual que simplifique y agilice las transacciones habituales. Este entorno abarca desde los procesos asociados a la contratación de servicios hasta la consulta de los consumos, asegurando una experiencia integral y eficiente.

La visión detrás de este desarrollo software es ofrecer a los clientes de la OMV una plataforma intuitiva, que les permita llevar a cabo estas gestiones de manera sencilla y conveniente. Se busca no solo satisfacer las expectativas operativas del cliente, sino también establecer un diferenciador competitivo mediante la implementación de un sistema tecnológico que proporcione un alto nivel de conveniencia y usabilidad. Este enfoque no solo fortalecerá la relación con los clientes existentes, sino que también posibilitará a la empresa atraer a nuevos usuarios, consolidando así su posición en el mercado de las telecomunicaciones.

## Objetivos del Sistema.

Los objetivos del sistema son principalmente proporcionar un front-office y un back-office:
1. Proporcionar un Front-Office. El sistema permitirá a los usuarios contratar (o cambiar) los servicios de fibra, móvil, fijo o combinados. Los usuarios podrán consultar el volumen mensual y el desglose de llamadas, sms y consumo (diario) de datos 5G. Asimismo, podrán descargar las facturas generadas en PDF. La plataforma permitirá a los usuarios activar opciones como roaming, compartir datos entre líneas o bloquear números especiales. El sistema canalizará las consultas o reclamaciones (online u offline) realizadas por los clientes para que sean atendidas por empleados de la empresa.
2. Proporcionar un Back-Office. El departamento de ventas y marketing podrá gestionar las características y las tarifas de los servicios prestados. El departamento de atención al cliente se encargará de gestionar los contratos establecidos y atender las consultas/reclamaciones enviadas por los clientes. El departamento de finanzas se encargará de generar y enviar las facturas.

## Requisitos funcionales.

Las funciones que debe cumplir el sistema software son las siguientes:
1. Contratación y cancelación de productos. 
El sistema debe dejar a los usuarios contratar y descontratar productos (fibra, móvil o fijo y combinados). Para descontratar un producto, no debe tener permanencia.
2. Consulta de consumos.
Los usuarios deben tener la capacidad de consultar el volumen mensual de llamadas, mensajes SMS y el consumo diario de datos 5G.
3. Descarga de facturas en PDF.
Debe ser posible para los usuarios descargar las facturas generadas en formato PDF.
4. Activación de opciones personalizadas.
El sistema debe permitir a los usuarios activar opciones como roaming, compartir datos entre líneas o bloquear números especiales.
5. Canalización de consultas y reclamaciones.
6. Gestión de contratos.
7. Gestión de características y tarifas.
8. Atención de consultas y reclamaciones.
9. Generación y envío de consultas.

## Requisitos no funcionales.

Los requisitos no funcionales son características y restricciones del sistema que no están directamente relacionadas con las funciones específicas que realiza, sino que abordan aspectos transversales como el rendimiento, la seguridad, la usabilidad y otros atributos de calidad. Estos requisitos definen cómo debe comportarse el sistema en términos de eficiencia, confiabilidad, mantenibilidad y otros criterios que no están directamente relacionados con la ejecución de funciones específicas.

Los requisitos no funcionales son esenciales para asegurar que el software no solo cumpla con sus funciones previstas, sino que también ofrezca una experiencia de usuario positiva y se desempeñe de manera confiable y segura a lo largo del tiempo

Algunos de los requisitos no funcionales que el sistema ha de cumplir son:
1. Rendimiento.
   >* El sistema debe procesar las solicitudes de contratación y cancelación de productos en un tiempo máximo de 3 segundos, garantizando una respuesta 
   rápida para los usuarios.
   >* El tiempo de descarga de facturas en formato PDF no debe exceder 3 segundos, asegurando eficiencia en la entrega de documentos.


2. Disponibilidad.
   >* El sistema debe estar disponible las 24 horas del día, los 7 días de la semana. (Esto no será así debido al plan elegido de AWS para el despliegue 
   del proyecto).


3. Seguridad.
   >* Para acceder al sistema, el usuario debe identificarse mediante un usuario y contraseña.


4. Usabilidad.
   >* La interfaz de usuario debe ser intuitiva y fácil de usar, con un tiempo de aprendizaje máximo de 15 minutos para nuevos usuarios.
   >* Las consultas de consumos así como la información de los productos deben presentarse de manera clara y comprensible para los usuarios.


5. Escalabilidad.
   >* En cuanto al software, el código está construido de una forma lo más modular posible para permitir añadir nuevas funcionalidades de una manera 
   sencilla gracias al uso del patrón arquitectónico en tres capas (presentación, negocio y datos).
   >* En cuanto a hardware, AWS nos permite contratar un plan que, en el momento en el que el rendimiento del servidor llegue al límite, levantará por sí 
   solo otra máquina más para compensar la carga de trabajo (escalabilidad horizontal)… También podríamos contratar un plan con mejores prestaciones si 
   fuese necesario (escalabilidad vertical).


6. Interoperabilidad.
   >* El sistema debe ser compatible con navegadores web populares y dispositivos móviles comunes para garantizar la accesibilidad desde diferentes 
   plataformas.


7. Mantenibilidad.
   >* El código del sistema debe distribuirse en archivos siguiendo el patrón arquitectónico en capas (presentación, negocio y datos) y debe estar documentado adecuadamente para facilitar su mantenimiento.


8. Cumplimiento normativo.

# Análisis del Sistema.
## Diagrama de casos de uso.

![Copia de Diagrama de caso de uso - Usuario - Diagrama de caso de uso](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/f2fd0b9b-9507-4c86-8454-e012cd474eef)
![Copia de Diagrama de caso de uso - Administrador - Diagrama de caso de uso (1)](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/253f03b3-1804-440f-a75c-6e8940efbf50)

## Modelo conceptual de datos.
![Clase_UML](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/bacbd2b5-f1fb-43aa-9d13-9094da1809e6)


## Modelo de interfaz de usuario y navegación.
![1](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/c48e5676-ef04-4f33-b6f7-20768dfc24fd)
![2](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/9aed4661-2140-45a5-99f7-20b70fe6dd59)
![3](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/e0413dd9-49d0-4af6-9910-542ef0032c42)

# Diseño y construcción del sistema.
## Diagrama de contexto C4.
![1](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/2ad92026-3dce-4402-89a1-ddf5b96caf67)
## Diagrama de contenedores C4.
![2](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/3668c93d-4fb5-4b4c-802a-ce8536b1331e)
## Diagrama de componentes C4.
![3](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/7b9d2cf3-afcd-4ab8-9ef7-bf59ad7ed629)
## Diagramas de clases UML.
![UML](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/ce8dfbf9-d18d-41a1-b313-8abeb4aaeb7d)



## Diagrama de arquitectura física.

![Diagrama de red genérico](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/a0b5848a-0cec-4a8e-b13a-1edf48b6d1ab)


# Pruebas del sistema.
## Pruebas unitarias y de integración.

Prueba unitaria de la función deleteUser de UserDetailsServiceImpl

![pruebaUnitaria](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/23976280-c043-440b-a649-2baf81094a79)
![pruebaUnitariaCMD](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/a39da419-2e54-4302-b117-1de7ccdf78d9)




Prueba de integración de la función findAll de UserDetailsServiceImpl

![pruebaIntegracion](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/e337ea03-f281-42dc-8ab4-a61b0151bd77)
![pruebaIntegracion2](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/a4d1329c-6423-462c-8402-99e75caacbe0)


## Pruebas funcionales.

Prueba funcional manual sobre el botón de inicio de sesión y el botón de cierre de sesión de la aplicación.

Primero abriremos nuestra aplicación en funcionamiento
![1](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/a26a1853-4af0-4889-840d-a9ccf26021b9)

Iremos hacia el área de empleado, vamos a probar las credenciales "admin" "admin" de un usuario existente en nuestra base de datos
![2](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/4842d6b1-94f9-49d5-868f-7e76b464aa87)

Ya dentro, comprobado que la sesión se ha iniciado correctamente, pulsamos sobre cerrar sesión, botón ubicado arriba a la derecha de la página
![3](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/f113aa4a-936f-4e04-ac25-a362152aba8a)
![1](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/a7682a04-460b-4aaa-8548-8662bd8004b9)

Y comprobamos que se cierra la sesión correctamente.

>* En el caso de realizar todas las pruebas funcionales de la aplicación, se debería hacer de forma automática con una herramienta como Selenium, teniendo previamente que añadirlo en las dependencias en nuestro archivo pom.xml

## Análisis estático de código.

Para realizar un análisis estático del código de nuestra aplicación, utilizaremos SonarCloud.

![imageee](https://github.com/AndresMontoro/phoneNet-IW23/assets/147847782/503a640b-9656-4efa-adaf-f97971b6273a)

En resumen, no hay vulnerabilidades de  se podría hacer una revisión para abordar los problemas de fiabilidad y mantenibilidad. Mejorar estos aspectos es esencial para garantizar la calidad y la
fiabilidad del software a largo plazo.

## Auditoría web.

Vamos a realizar una prueba de auditoría simple, en la que tratamos de acceder a las funciones del administrador desde un usuario sin rol de administrador:
Accedemos al área de empleados.
![1](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/5c41b404-09fd-457b-9b63-19675f093852)
Accedemos con nuestras credenciales.
![2](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/ee737e66-0b31-4a86-be3f-8e91d3346acc)
Obtenemos el acceso denegado.
![3](https://github.com/AndresMontoro/phoneNet-IW23/assets/101137524/6816a8bd-d25e-495d-8989-4532c3cfdd9a)

Como podemos ver, nos da acceso denegado a las vistas del administrador.
