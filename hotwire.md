# Hotwire Rails
_Escrito por: Luis Alejandro Cruz Ordóñez._
_Dominio público._

Para comenzar a usar Hotwire y Turbo en la aplicación se deben seguir los siguientes pasos:

1. Agregar la gema al archivo `Gemfile`, agregando la línea `gem “hotwire-rails”`
2. Instalar hotwire con la orden `bin/rails hotwire:install`

Este documento presenta la investigación realizada sobre hotwire y una guía de ejemplo para aplicar la investigación en sivel2. La guía se presenta un ejemplo de cómo hotwire está siendo utilizado para optimizar los formularios, se está probando como una alternativa de cocoon  para los formularios anidados para evitar al máximo el uso de javascript, mejorar la experiencia de usuario al editar, agregar o eliminar registros, y buscar que carguen sólo partes específicas de la página gracias a turbo. 

## Investigación.
Resumen de conceptos:
### Hotwire
Hotwire en síntesis en una alternativa propuesta para la construcción de aplicaciones web sin usar mucho javascript. Esto se logra usando HTML en lugar de JSON para enviar datos (HTML over the wire).
Documentación oficial: https://github.com/hotwired/hotwire-rails

### Turbo
Turbo es el corazón de Hotwire, un conjunto de técnicas complementarias para acelerar los cambios de página y el envío de formularios, dividir páginas complejas en componentes y transmitir actualizaciones de páginas parciales a través de WebSocket.
Documentación oficial: https://github.com/hotwired/turbo-rails

### Stimulus
Este es un framework de javascript que se combina a la perfección con Turbo para proporcionar una solución completa para aplicaciones rápidas y atractivas con una cantidad mínima de esfuerzo. Stimulus observa continuamente la página y se activa tan pronto como aparecen o desaparecen los atributos. Funciona con cualquier actualización del DOM, independientemente de si proviene de una carga de página completa, un cambio de página Turbo o una solicitud Ajax.

Documentación oficial: https://github.com/hotwired/stimulus

## Guía
### Objetivo de la Guía: 
Usar hotwire para agregar un listado de asistentes al reconocimiento de cadáveres en el formulario de lugar preliminar del motor Apo214 a través de Sivel2. Mejorar la experiencia de usuario al editar, agregar o eliminar registros, y buscar que carguen sólo partes específicas de la página gracias a turbo. Se busca construir el primer prototipo presentado a continuación.

### Primer prototipo
Para el primer prototipo el usuario puede en el formulario agregar dinámicamente cada asistente, sin que se redirija las páginas o se cargue la página entera. Además cada registro se podrá crear, editar/actualizar y eliminar. El formulario de crear y editar debe ser dinámico.

### Lo clásico de dos modelos asociados
1. Creación de tabla
Creamos una nueva tabla apo214_asisreconocimiento, que tiene campos para una persona de sip y además una organización. Creamos llaves foráneas para relacionar esta tabla con lugarpreliminar:
![Captura de pantalla de 2021-03-08 23-59-39](https://user-images.githubusercontent.com/12545631/110420909-67b90700-806a-11eb-8cd9-efdd6d64162f.png)
2. Creación de modelo
Creamos el modelo en motor y aplicación con las relaciones correspondientes:
para app/models/apo214/asisreconocimiento.rb:

![Captura de pantalla de 2021-03-09 00-01-33](https://user-images.githubusercontent.com/12545631/110421033-a64ec180-806a-11eb-93b9-ec7e26c0580f.png)

para lib/apo214/concerns/models/asisreconocimiento.rb:

![Captura de pantalla de 2021-03-09 00-02-42](https://user-images.githubusercontent.com/12545631/110421100-cf6f5200-806a-11eb-977a-ba4d870bf8eb.png)

3. Relación en Lugarpreliminar
En lib/apo214/concerns/models/lugarpreliminar.rb:

![Captura de pantalla de 2021-03-09 00-04-27](https://user-images.githubusercontent.com/12545631/110421238-12c9c080-806b-11eb-9b2e-6baaa4e57b29.png)

4. Configuración de rutas
En config/routes.rb:

![Captura de pantalla de 2021-03-09 00-05-38 - 1](https://user-images.githubusercontent.com/12545631/110421309-3ab92400-806b-11eb-91e2-341a23948feb.png)

### Agregar nuevo registro de Asistente de reconocimiento
Se busca que el formulario de nuevo permita digitar nombre, apellido y sexo (información mínima requerida para crear persona de sip_persona) y organización. 

para agregar un nuevo registro, vamos a embeber el formulario de asisreconocimiento en el campo dispuesto para este en el formulario de lugarpreliminar, esto debe ser dinámico es decir sin cargar otra página o sobre cargar la misma:

![Captura de pantalla de 2021-03-09 00-07-23](https://user-images.githubusercontent.com/12545631/110421417-77851b00-806b-11eb-9a09-02fe7a2e3885.png)

Esto quiere decir que se crea una etiqueta html turbo-frame y dentro de esta se llamará un nuevo frame para un nuevo asistente (esto reemplazaría el link_to new), para desplegar el formulario turbo buscará una etiqueta turbo-frame que tenga el id =”new_asisreconocimiento” pasando la ruta de un nuevo registo, para esto, en la vista new.html.erb de asisreconocimiento creamos este frame con el respectivo formulario.

![Captura de pantalla de 2021-03-09 00-08-37](https://user-images.githubusercontent.com/12545631/110421526-abf8d700-806b-11eb-8f64-231b1f622879.png)

 y el formulario:
 
![Captura de pantalla de 2021-03-09 00-09-43](https://user-images.githubusercontent.com/12545631/110421587-cc289600-806b-11eb-97a5-07424550b809.png)

Al crear un nuevo registro, se llama el método create como se espera, sin embargo turbo tiene un formato para visualizarlo especial, por eso en la respuesta se agrega lo siguiente.

![Captura de pantalla de 2021-03-09 00-11-25](https://user-images.githubusercontent.com/12545631/110421705-05610600-806c-11eb-8b32-12381cff1a3a.png)

format.turbo_stream determina qué hacer con el nuevo registro creado. Es posible ponerlo ahí seguido o aparrte en una nueva vista, en este caso esta en la vista create.turbo_stream.html.erb se agrega <%= turbo_stream.append "asisreconocimientos", @asisreconocimiento %> que lo que indica es que se agregará al listado de asistentes (que ala vez debe ser un turbo-frame con el id asisreconocimientos) y se indica el registro(@asisreconocimiento) . Puede ser append o preppend según indique.
### Listar los registros
Para listar los registros se crea el fram de turbo. en esta caso se ha hecho abajo del formulario de asistente en el mismo formulario de lugarpreliinar.

![Captura de pantalla de 2021-03-09 00-12-54](https://user-images.githubusercontent.com/12545631/110421846-3ccfb280-806c-11eb-80ef-a121d04b476c.png)

Esto significa mostrar todos los asistentes según cada registro definiendo cómo se muestra en la vista _asisreconocimiento.html.erb. cada registro esta envuelto en un turbo-fram con un identifiacdor único gracias a domi_id, los registro quedarn con ids como “asisreconocimiento_1”, “asisireconocimiento_2”, etc.

![Captura de pantalla de 2021-03-09 00-14-14](https://user-images.githubusercontent.com/12545631/110421940-6dafe780-806c-11eb-8c2d-eaa0f8c821db.png) 

Note que se han agregado dos botones para editar y elmiminar el registro. explicaco a continuación
### Editar registro
![Captura de pantalla de 2021-03-09 00-15-25](https://user-images.githubusercontent.com/12545631/110422023-96d07800-806c-11eb-9084-1ba8619180eb.png)

En el controlador los métodos edit y update prácticamente tienen lo clásico de rails. sin embargo note que de nuevo se agrega el turbo_stream para reemplazar el template del registro por el nuevo editado dinámicamente. es decir en ese fram está el registro (show) al dar click en editar el contenido de ese frame se reemplazar por el formulario y al actualizar el contenido de ese frame se reemplaza por el nuevo editado. Vista edit.html.erb

![Captura de pantalla de 2021-03-09 00-16-43](https://user-images.githubusercontent.com/12545631/110422154-c97a7080-806c-11eb-955d-d6f96e129d64.png)

Note que es similar al de new, sin embargo este indica a cual de todos los turbo frames de registro va a reemplazar el contenido por eso de indica con dom_id el formulario respectivo.
### Eliminar un registro
Para eliminar dinámicamente un registro se hace uso del método remove de turbo stream según como se indica en el controlador:

![Captura de pantalla de 2021-03-09 00-17-56](https://user-images.githubusercontent.com/12545631/110422240-f7f84b80-806c-11eb-9755-804f563878b4.png)

Resumen de apuntes:
### Resumen General primer prototipo:
Se cumplió el objetivo inicial de construir un formulario totalmente dinámico con hotwire que reemplace la la gema cocoon que era como convencionalmente se había realizado. Es posible crear, editar y eliminar los registro, 

Funcionamiento: https://drive.google.com/file/d/1WBq89uef8pc2otixdiQuZSkzDJrx6SN0/view?usp=sharing



