Experimento 3 grupo 2

El experimento se centró en realizar pruebas para verificar la arquitectura definida para cumplir con los ASRs definidos como los más importantes en los atributos de flexibilidad e interoperabilidad.

El código está compuesto por un proyecto EJB de nombre ClientQueueReader que corresponde al lector de la cola, y tres proyectos war JsonEndPoint, TextPlainEndPoint y SOAPEndPoint que corresponden a los end points que se probaron en el experimento.
•	Para desplegara el código se utilizó el contenedor de aplicaciones WildFly 10 ejecutando la configuración standalone-full.xml para lo cual se utilizó el comando    bin> standalone -c standalone-full.xml
•	Copie los archivos .jar y .war en la carteta deployments del contenedor de aplicaciones.

Como cliente de los end point se utilizó jmeter.

