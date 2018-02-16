Welcome to the spring_boot_camel_base_archetype wiki!


Arquetipo Spring Boot Apache Camel
---------------------------------------------

Este aplicativo corre vía Spring boot. Por lo cual se deben cumplir las siguientes condiciones para desplegar el aplicativo:


A- El aplicativo debe vivir en un servidor bajo una ruta definida . En dicha ruta se deben copiar los siguientes archivos para un correcto despliegue:
	
	B.1- Componente compilado: %PROJECT_NAME%-${VERSION-MAS-RECIENTE}.jar
	B.3- Spring boot properties: application.yml

B- Para desplegar el componente rápidamente, en ambiente local, ejecutar el siguiente comando: [java -cp . -jar %PROJECT_NAME%-${VERSION-MAS-RECIENTE}-SNAPSHOT.jar CLASE_STARTUP.java]

C- Para desplegar la aplicación, levantar el servicio [utilitario_cartola_service] con el comando: [service deployment_details start].