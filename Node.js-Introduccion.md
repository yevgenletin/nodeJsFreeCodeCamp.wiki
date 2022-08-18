* Entorno de ejecución de JavaScript orientado a eventos asíncronos, podemos ejecutar JavaScript en el servidor.

## Eventos asíncronos

Evento que se ejecuta independientemente del flujo principal de la aplicación.

## Evento síncrono

Se ejecuta como parte del proceso principal de la aplicación.

## Conceptos Basicos

* Arquitectura cliente- servidor -> Modelo en el cual el servidor envia recursos al dispositivo que los solicita (cliente).

## Protocolo = Reglas 

Regalas que permiten que dos entidades de una red se comuniquen.

## Protocolo HTTP y HTTPS

## Aplicaciones de Node.js

* Desarollo de Backend
* Desarollo de APIs

## API

* Node.js permite desarollar aplicaciones escalables y de tiempo real.

* Escalable: Su rendimiento se puede adaptar a medida que crece el uso de la aplicacion y recibe mas solicitudes.

## APlicacion en tiempo real:

* Establece una conexion bidireccional y dinamica entre el servidor y el cliente.

* Analiza los eventos que ocurren y reacciona de casi inmediata.

* Node no es un lenguaje de programacion ni un framework, es un entorno de ejecucion.

## Modulos en Node.js

* Funcionalidad organizada en uno o varios archivos javascript que puede ser reutilizada en una aplicacion.

## Ventajas 

* Evitar repetir el codigo

* Reutilizar el codigo 

* Es mas facil encontrar y corregir los bugs.

* Es mas facil modificar el codigo.

* Es mas facil agregar una nueva funcionalidad.

## Exportar e Importar modulos

* Importar: Darle acceso a funciones y elementos de otro modulo. Para importar en un modulo un elemento debemos exportar  desde otro modulo.

`module.exports.saludar = saludar`

* Importar

`const saludo = require('./saludo.js')`

`saludo.saludar('FreeCodeCamp')`

## Exportar varios elementos

`module.exports = {
  saludar: saludar,
  saludarHolaMundo: saludarHolaMundo
}`

## Sintaxis de destruccion y require()

* Cuando necesitamos importar de un modulod solo unas funciones especificas.

`const { saludarHolaMundo} = require('saludos.js')`

## Modulo built-in

* Muy utiles para realizar tareas comunes para trabajar en Node.js

* http y https, fs (file system), os(aperatin system), path y muchos mas.

## Modulo console (built-in)

`console.error(new Error('ocurrio un error'))`

## Modulo process

Nos provee informacion sobre el proceso de Node.js que se esta ejecutando. Y tambien tiene cierto contol sobre el proceso

`console.log(process)`

`console.log('process.argv');`



