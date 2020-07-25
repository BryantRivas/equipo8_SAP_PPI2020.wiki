_**Prototipo sucio o de baja fidelidad.**_

https://marvelapp.com/ef3e9hh


***

Validación con al menos 5 usuarios de la propuesta de valor de la solución propuesta.

***

Historias de usuarios y criterios de aceptación

***

Mapa de historias de usuarios.

Enunciado de la Historia	Criterios de Aceptación
ID	Rol	Característica  /
Funcionalidad	Razón/Resultado	Escenario	Criterio de Aceptación	Contexto	Evento	Resultado/Comportamiento esperado	
1	Como un trabajador	Quiero ingresar a la plataforma funcional 	Para que los clientes accedan a los servicios de peluquería o barbería más fácilmente en esta pandemia. 	1	La cuenta del barbero o peluquero no existe	Dado que la aplicación busca los datos en una base de datos cuando quieren ingresar los trabajadores a la plataforma, y la cuenta del barbero o peluquero no existe cuando los datos ingresados no coinciden en la base de datos	Entonces la aplicación le permitirá registrarse como barbero o peluquero en la base de datos, y así hacer parte del grupo de trabajadores de la aplicación y trabajar como barbero o  peluquer@.
	El sistema da le permite ingresar de nuevo	 
				2	
La cuenta del barbero o peluquero ya existe
	Dado que la aplicación busca los datos en una base de datos cuando quieren ingresar los trabajadores a la plataforma, y la cuenta del barbero o peluquero existe cuando los datos ingresados coinciden en la base de datos	entonces la aplicación le permitirá ingresar como barbero o peluquero en la plataforma, y así continuar trabajando con nuestra aplicación	El sistema lo lleva al inicio para trabajadores 	 
2	Como cliente del aplicativo 
	quiero buscar un Barber@ o Peluquer@ cerca de mi ubicación actual	Para poder minimizar el trayecto y seguir las normas sanitarias en la pandemia.	1	El barbero o peluquer@ que se busca no se encuentra	Dado que la aplicación permite al usuario buscar un trabajador en específico, y los trabajadores se encuentran registrados en la base de datos	cuando el trabajador buscado no se encuentra en la base de datos	entonces la plataforma le mostrara una búsqueda con el perfil del trabajador que está buscando y le permitirá ver el perfil del mismo	 
				2	El barbero o peluquer@ que se busca se encuentra	Dado que la aplicación permite al usuario buscar  un trabajador en específico, y los trabajadores se encuentran registrados en la base de datos	cuando el trabajador buscado se encuentra en la base de datos	entonces la plataforma le mostrara una búsqueda con el perfil del trabajador que está buscando y le permitirá ver el perfil del mismo	 
3	Como usuario 	Quiero ingresar a una plataforma funcional	Para acceder a un corte de cabello y no incumplir las normas sanitarias en la pandemia.	1	El usuario tiene una cuenta de google	Dado que la aplicación les permite a los usuarios solicitar a un trabajador con una cuenta de google, y el trabajador que se quiere solicitar esta registrado y permitido para trabajar	cuando el usuario tenga una cuenta de google	Entonces se le permitirá solicitar a un barbero de la plataforma y acceder a los servicios de barbería o peluquería.	 
				2	El usuario no tiene una cuenta de google	Dado que la aplicación les permite a los usuarios solicitar a un trabajador con una cuenta de google, y el trabajador que se quiere solicitar esta registrado y permitido para trabajar	cuando el usuario no tenga una cuenta de google	Entonces no se le permitirá solicitar a un barbero de la plataforma y acceder a los servicios de barbería o peluquería; pero se le permitirá crear una cuenta de google para poder acceder.	
4	Como trabajador 	quiero ver mi perfil de trabajador	para poder modificarlo o actualizarlo en la plataforma	1	No se realiza una modificación del perfil	Dado que la plataforma le permite al trabajador realizar cambios de su perfil, y quiere realizar un cambio o actualización al mismo	cuándo el trabajador no realice o complete la modificación	Entonces la modificación será rechazada y no se guardara en la base de datos de los trabajadores.	 
				2	Si, se realiza una modificación del perfil	Dado que la plataforma le permite al trabajador realizar cambios de su perfil, y quiere realizar un cambio o actualización al mismo	cuándo el trabajador realice o complete la modificación	Entonces la modificación será aceptada y se guardara en la base de datos de los trabajadores	
5	Como cliente	Quiero consultar el perfil de los barberos o peluquer@s	Para tener la certeza de contratar al trabajador, además de saber que es confiable.	1	El usuario selecciona el perfil de un trabajador	Dado que la aplicación les permite a los usuarios solicitar a un trabajador con una cuenta de google, y el trabajador que se quiere solicitar esta registrado y permitido para trabajar	Cuando el usuario seleccione un perfil de un trabajador	Entonces se le permitirá verlo y además podrá solicitarlo y completar el proceso de solicitud.	 


***

Implementar prototipo de alta fidelidad enfocándose en la navegabilidad y usabilidad.