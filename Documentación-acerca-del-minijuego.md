## Versión 1

Se desarrolló la implementación de los personajes a partir de dos clases: **_Personaje_** y **_CaracterísticasPersonaje_**. Además, se agregó
una clase llamada **_FábricaDePersonajes_**, que cuenta con los métodos para la creación de cada personaje del juego y para generar una lista de 
diez personajes.

## Versión 2

Una vez obtenida la lista, se agregó la clase **_PersonajesJSON_**, donde se definen los métodos para la gestión de la lista de personajes, guardando en un
archivo de extensión `.json`.

## Versión 3

- Presentación de los personajes

Para ello, se creó un método que muestra los datos y características de todos los personajes de la lista.

- Mecánica del juego

Se creó un método llamado **_DesarrolloJuego_**, donde se llevaron a cabo todos los combates del torneo y muestra un mensaje para el ganador del torneo.

## Versión 4

Entra en juego la refactorización. Se agregó la clase estática **_Procesos_** y se crearon los métodos **Combate** y **TorneoLucha** para el desarrollo del juego.

## Versión 5
Se integra la API pública del sitio web _**Nationalize**_