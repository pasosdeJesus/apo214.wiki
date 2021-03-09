# Hotwire Rails
Para comenzar a usar Hotwire y Turbo en la aplicación se deben seguir los siguientes pasos:
Agregar la gema al archivo Gemfile gem “hotwire-rails”
Instalar hotwire con el comando bin/rails hotwire:install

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
2. 
