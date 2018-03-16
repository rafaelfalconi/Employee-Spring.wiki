# Proyecto Employee Con tecnología Spring
## Back-end con Tecnologías de Código Abierto(Spring). [Máster en Ingeniería Web por la U.P.M](http://www.etsisi.upm.es/miw)

Este proyecto es la práctica de Spring.

## Tecnologías
* Spring-boot
* MongoDB

## Organización de test
* test unitarios:**/*Test
  * Prubas de métodos aislados con cierta complejidad
* test de integración:**/*It
  * Prubas de la BD,Querys...
  * Pruebas completas de la lógica de negocio,correctas e incorrectas
* Test de funcionalidad: **/*FunctionalTesting
  * Pruebas de seguridad del API
  * Pruebas de las peticiones correctas del API
* Agrupación de test para pruebas locales :
  * All<package>Tests
  * All<package>IntegrationTests
  * All<package>FunctionalTests
* El test raíz dispara todos los test de la aplicación, es:
  * AllMiwTests
## Ecosistema
### Gihutb
AllMiwTests
Ecosistema
Github
Se utilizará un flujo de trabajo ramificado (Git Workflow). Una rama por Historia, con aportaciones frecuentes a develop, y dividido por tareas
## Prototipo de interfaz
![principal](https://github.com/rafaelfalconi/docs/blob/master/images/Captura.PNG)
[Employee](../wiki/Employee)
![empleado](https://github.com/rafaelfalconi/docs/blob/master/images/empleado.PNG)
[Categoria](../wiki/Category)
![categoria](https://github.com/rafaelfalconi/docs/blob/master/images/Category.PNG)

## Persisntecia del proyecto Employee


![diagrama](https://image.ibb.co/kpLZDS/Main.png)

## DTOs

Son los objetos de transferencias del Api, para recibir los datos de entrada(input) y el los datos de salida(output)

![https://travis-ci.org/rafaelfalconi/Employee-Spring.svg?branch=develop](https://travis-ci.org/rafaelfalconi/Employee-Spring.svg?branch=develop)