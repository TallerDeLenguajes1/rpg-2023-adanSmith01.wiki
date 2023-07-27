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

Se creó un método llamado **_DesarrolloJuego_**, donde se llevaron a cabo todos los combates del torneo, el bonus para el ganador por combate y muestra un mensaje para el ganador del torneo.

## Versión 4

Entra en juego la refactorización. Se agregó la clase estática **_Procesos_** y se crearon los métodos **Combate** y **TorneoLucha** para el desarrollo del juego.

## Versión 5

Se integra la API pública del sitio web _**Nationalize**_ (Enlace: https://nationalize.io/) para obtener los países de origen de los personajes del juego. Por lo cual, se agregó el atributo **PaisOrigen** en la clase **_Personaje_**

## Versión 6

- Mejoras en la mecánica del juego

Se agregó el método **DecidirGanador** para definir el ganador por combate, además del bonus que recibe por haber ganado que se traduce en aumento en salud y en algunas de sus características.

## Versión 7

En este punto, se desarrollo el juego para volverlo interactivo y se pensó en la implementación del diseño. Se crearon las clases **_Jugador_** e **_InterfazRPG_**. En esta última, se empezaron a agregar métodos para mostrar datos del juego, de los jugadores y se actualizó el método **Combate** para que muestre el estado del mismo, es decir, saber qué personaje ataca a quién, comentarios al azar, etc.

## Versión 8

Se crean métodos para el historial de ganadores del juego, el cual se guarda en un archivo de extensión .csv bajo el nombre de "historial.csv"

- **ExisteHistorialGanadores**: Comprueba si existe el archivo del historial de ganadores dada la ruta del mismo.
- **CargarHistorialGanadores**: Si el archivo del historial no existe, se crea y se escriben, por defecto, nombres y puntajes de jugadores. En caso contrario, se guardan el nombre y puntaje del ganador del torneo en el archivo "historial.csv".

## Versión 9

Se empieza a desarrollar el diseño de la interfaz del juego, principalmente:
- Título del juego.
- Mensaje de "_Cargando_".
- Menú principal.
- Mensaje para el ganador del torneo, etc.

Para ello, se utilizaron dos páginas que fueron de gran ayuda:
- Texto to ASCII Art Generator (Enlace: https://patorjk.com/software/taag/#p=display&f=Graffiti&t=Type%20Something%20)
- TEXT-IMAGE.com (Enlace: https://www.text-image.com/)

## Versión 10

Se refactorizó el código para distribuir la responsabilidad de ambas partes del juego: desarrollo e interfaz del juego

Es decir, en vez de definir ambas partes en la clase **_Procesos_**, se crearon dos clases diferentes: la clase **_InterfazJuego_** y la clase **_DesarrolloJuego_**

## Versión 11

Se realizaron renombramientos en gran parte de los métodos de todas las clases presentes con la finalidad de que sean lo suficientemente explicativos y no sea necesario hacer comentarios.