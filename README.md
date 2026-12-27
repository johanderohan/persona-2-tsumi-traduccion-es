# Persona 2: Tsumi (Innocent Sin) — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/playstation/persona-2-tsumi)**.

Traducción al **español de España** de *Persona 2: Tsumi* (ペルソナ2 罪, PlayStation, 1999),
el RPG de Atlus que en Occidente se conoce como *Innocent Sin* y cuya versión de PlayStation
nunca salió de Japón.

La traducción se distribuye como **parche**. No incluye el juego: necesitas tu propia copia
japonesa para aplicarlo.

## Estado

Última versión **[v1.8](../../releases/tag/v1.8)**. Se han ajustado doce mensajes de la tarjeta de memoria. El aviso de comprobación ya cabe en el cuadro al cargar y al guardar. También se han acortado los mensajes de formato, espacio insuficiente y errores de tarjeta.

| Parte | Estado |
|---|---|
| Guion de eventos | 9.339 mensajes traducidos |
| Diálogos de los personajes de los mapas de la ciudad | 947 mensajes traducidos |
| Contacto con demonios | 6.258 textos traducidos |
| Presentaciones de las Personas (Velvet Room) | 150 textos traducidos |
| Cofres de las mazmorras | Traducidos |
| Menús, objetos, demonios, habilidades, avisos y tarjeta de memoria | Traducidos |
| Pantalla de nombre | Teclado en castellano con tildes, ñ y ¡¿ |
| Mapas de la ciudad y mapa automático | Traducidos |
| Placas de nombre y estados alterados de la interfaz | Redibujados en castellano |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »** |
| Revisión durante una partida | Parcial (ver abajo) |

Detalles técnicos:

- Fuente proporcional nueva, con el mismo color y sombra que la original.
- El nombre del protagonista también se ve con ancho proporcional en los diálogos.
- Se admiten hasta 8 letras por nombre.

Se quedan como en el original:

- El poema del vídeo de introducción, que está grabado en la imagen.
- Los rótulos grandes que forman parte de la imagen de marca, como el logotipo, «CONTINUE» o
  «NEW GAME» y algunos títulos de menú en inglés.
- Los logotipos de las tiendas del mapa.

### Comprobaciones y trabajo pendiente

En Beetle PSX se probó una partida nueva, la carga de una partida de la 1.5, el guardado en tarjetas vacías y usadas y la recarga tras reiniciar. También se comprobó el aviso de espacio insuficiente y se formateó una tarjeta virtual de prueba. El bloqueo al guardar comunicado por otro jugador sigue sin reproducirse.

En la 1.7, las pruebas dirigidas de los menús incluyen a Yukino, Manannan y Eros. La placa de combate y los seis distritos se han comprobado en los datos del disco. Falta verlos en una partida normal.

Un jugador nos confirmó que completó la v1.5 en SwanStation sin cuelgues. Gracias por el aviso y por compartir el resultado.

Se ha jugado en emulador desde una partida nueva hasta el patio de la primera mazmorra del
instituto Seven Sisters. Se han comprobado:

- La pantalla de nombre y el prólogo.
- La escena de Joker y la cárcel de Sumaru.
- Los mapas de Hirasaka y Rengedai, con sus diálogos.
- Una tienda (comprar y vender), los rumores, la carga y el guardado.
- Tres combates con contactos que acaban en éxito y en fracaso, pactos, magia, tácticas y
  subida de nivel.

El parche se ha aplicado sobre el BIN japonés original y el resultado se ha comparado byte a
byte con la imagen probada.

En la v1.5 se han reproducido en emulador los cuelgues de los tres alumnos del instituto y de
los nombres de 8 letras, y se ha comprobado su corrección jugando: las tres conversaciones
terminan, se puede guardar y cargar después, y se aceptan apellido, nombre y apodo de 8 letras.
Además, todos los diálogos del juego (escenas, combate, contacto con demonios, distritos,
mazmorras, cofres, presentaciones y rumores) se han ejecutado con el código original del juego para comprobar que ninguno agota la
memoria de dibujo de texto en su contexto. Es una comprobación automática: no sustituye a una
partida completa, y algunos contextos se han probado con una interfaz simultánea supuesta.

En la v1.4 se ha reproducido en emulador el cuelgue del instituto y se ha comprobado la
corrección: los 160 diálogos de alumnos, puertas y tiendas que usa el módulo de las mazmorras
cargan sin bloquearse, y la puerta cerrada muestra «Está cerrado con llave.». Además, se han
revisado todas las lecturas de datos que hace el juego (250 llamadas en el ejecutable y sus
módulos) frente a los archivos que cambia la traducción, y una comprobación automática vigila
todas las tablas y límites conocidos. Las correcciones de dos mapas automáticos de zonas
avanzadas se han comprobado simulando el código del juego, no en partida.

En la v1.3 se ha comprobado en partida, desde una partida nueva, que el despertar de las
Personas y el combate contra Joker en el instituto salen completos y en castellano; con la
v1.2 ambas escenas se saltaban. Las demás escenas de combate (mazmorra del instituto y jefes
posteriores) se han comprobado en los datos del disco, no en partida.

La corrección del cuelgue de la v1.2 se ha comprobado midiendo los guiones de todos los mapas
frente al espacio que tienen en memoria, pero no se ha podido entrar en partida en esos
lugares concretos, porque salen avanzada la historia.

En la v1.1 se ha revisado todo el texto: se han traducido textos que faltaban, se han
corregido erratas y se ha unificado la terminología con la de *Persona 2: Batsu*. Las
presentaciones de las Personas, los cofres y los diálogos añadidos se han comprobado en los
datos del disco, pero todavía no dentro de una partida.

**No se ha jugado una partida completa de principio a fin** ni se ha probado en consola
real. Los distritos de Yumezaki, Aoba, Konan y el monte Katatsumuri, los jefes y el resto de
la historia no se han recorrido en las pruebas. La traducción y su revisión se han hecho con
asistencia de IA, sin revisores humanos independientes. Si encuentras un error, abre una
incidencia con una captura.

Limitaciones conocidas:

- La lista de partidas muestra el nombre y el apodo. El apellido se conserva en la partida. El bloqueo al guardar comunicado por un jugador sigue pendiente. No se ha reproducido en estas pruebas.
- Los estados alterados se muestran con abreviaturas de tres letras (MUE, VEN, DOR, CON…)
  sobre el nombre del personaje, en el mismo sitio que los kanji originales.
- En la placa de nombre de «Tatsuya» se ve una raya oscura de 1 píxel junto a la T.

## Cambios

- **v1.8** (27-12-2026). Se han ajustado doce mensajes de la tarjeta de memoria. El aviso de comprobación ya cabe en el cuadro al cargar y al guardar. También se han acortado los mensajes de formato, espacio insuficiente y errores de tarjeta.
- **v1.7** (21-12-2026). Corregido el nombre de Yukki en los paneles del grupo. Se han ajustado los perfiles, el análisis de demonios y las fichas de Personas. También se ha ampliado el selector de distritos para que quepan nombres como Rengedai. Se ha corregido el solape de nombres en la lista de partidas.

- **v1.6** (20-12-2026). Los nombres de los templos de Acuario, Escorpio, Leo y Tauro ya aparecen en castellano al acercarse a ellos en el mapa. Se han corregido tanto los rótulos cortos como los largos de los cuatro lugares.
- **v1.5** (08-10-2026):
  - Corregido el cuelgue al hablar con los alumnos del instituto que llevan a la profesora Saeko
    (plantas 1F, 2F y 3F): algunas páginas tenían más letras de las que el juego puede dibujar a
    la vez. Ahora esos diálogos se reparten en más páginas, sin perder texto.
  - Corregidos dos cuelgues de la pantalla de nombres con 8 letras: al confirmar un apellido,
    nombre o apodo de 8 letras, y al escribir la octava letra del apodo con el apellido y el
    nombre también llenos.
  - Revisados con el código original del juego todos los diálogos para que ninguno agote la
    memoria de dibujo de texto; corregidos otros dos diálogos de las mazmorras (unas opciones
    junto a una flor y una circular en el suelo de un pasillo) que podían colgarse al cambiar de
    página.
  - Corregidas tres líneas del contacto con demonios que se salían de la ventana y el nombre de
    la Sombra del protagonista en el contacto, que perdía la palabra «Sombra».
  - Puedes seguir con tu partida de la tarjeta de memoria; los estados guardados del
    emulador (savestates) de versiones anteriores no sirven.
- **v1.4** (08-10-2026):
  - Corregido el cuelgue en el instituto Seven Sisters al hablar con los alumnos (por ejemplo,
    los que ayudan a encontrar a la profesora Saeko) o al intentar abrir un aula cerrada. El
    juego localiza esos diálogos con una tabla interna que la traducción no actualizaba desde
    la v1.0. Afecta también a diálogos de otras mazmorras y algunas tiendas.
  - Corregidos otros fallos de carga que venían de versiones anteriores: un diálogo de la
    tienda de CD que no cabía en memoria, datos que quedaban partidos entre dos sectores del
    disco y la lectura de dos mapas automáticos.
  - Puedes seguir con tu partida de la tarjeta de memoria; los estados guardados del
    emulador (savestates) de versiones anteriores no sirven.
- **v1.3** (06-10-2026):
  - Corregidas las escenas de los combates importantes: el despertar de las Personas, el
    combate contra Joker y las escenas con diálogo de los jefes. Desde la v1.0, sus 54 guiones
    se guardaban con una compresión distinta de la que el juego espera, así que el juego leía
    datos sin sentido: la escena se saltaba o el juego podía colgarse (por ejemplo, en el
    instituto Seven Sisters al principio de la partida).
  - La comprobación automática de cada versión lee ahora la imagen igual que el juego y
    verifica también el espacio en memoria de estas escenas.
  - Puedes seguir con tu partida de la tarjeta de memoria; los estados guardados del
    emulador (savestates) de versiones anteriores no sirven.
- **v1.2** (01-10-2026):
  - Corregido un cuelgue al entrar en algunos lugares, como la fábrica abandonada, la Velvet
    Room, el restaurante de sushi o los locales de los rumoreros. Seis guiones de evento
    traducidos eran más grandes que el espacio que el juego reserva para ellos en memoria y
    pisaban los datos del mapa. Ahora caben todos: su texto se guarda de forma más compacta y
    algunos diálogos de esos lugares se han condensado sin perder información.
  - Cada versión se comprueba ahora automáticamente contra todos los límites de memoria
    conocidos del juego antes de publicarse.
  - Si vienes de una versión anterior, puedes seguir con tu partida de la tarjeta de memoria.
    Los estados guardados del emulador (savestates) de versiones anteriores no sirven: carga
    la partida desde la tarjeta.
- **v1.1** (25-09-2026):
  - Se traducen textos que se habían quedado en japonés: las 150 presentaciones de las
    Personas en la Velvet Room, los mensajes de los cofres de las mazmorras, dos avisos del
    contacto y 51 diálogos de la historia que no llegaban a insertarse.
  - El número de ranura o de archivo en los mensajes de la tarjeta de memoria ya no se
    superpone al texto.
  - La terminología es la misma que en la traducción de *Persona 2: Batsu*.
  - Las armas legendarias y otros objetos se llaman igual en el inventario, las tiendas y
    los diálogos.
  - Más de mil correcciones de erratas, ortotipografía y coherencia.
- **v1.0** (25-09-2026): primera versión.

## Cómo aplicar el parche

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia de **Persona 2: Tsumi (Japón) (Rev 1)**, SLPS-02100, en formato
   BIN/CUE de una sola pista.
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `Persona 2 - Tsumi - Innocent Sin (Japan) (Rev 1).bin` |
   | Tamaño | 691.328.064 bytes |
   | MD5 | `fd0ca3c97da9f725938e087aac5a34bc` |

   ```bash
   md5sum "Persona 2 - Tsumi - Innocent Sin (Japan) (Rev 1).bin"            # Linux
   md5 "Persona 2 - Tsumi - Innocent Sin (Japan) (Rev 1).bin"               # macOS
   CertUtil -hashfile "Persona 2 - Tsumi - Innocent Sin (Japan) (Rev 1).bin" MD5   # Windows
   ```

   Si no coincide, el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
   - **Linux / macOS**: `xdelta3 -d -s "original.bin" parche.xdelta "Persona 2 - Tsumi (ES).bin"`
5. Comprueba que el BIN resultante tiene el MD5 **`1ae5e98960459a5070176cfa574664b0`** (v1.8).
6. Crea un CUE para el nuevo BIN, por ejemplo `Persona 2 - Tsumi (ES).cue`:

   ```
   FILE "Persona 2 - Tsumi (ES).bin" BINARY
     TRACK 01 MODE2/2352
       INDEX 01 00:00:00
   ```

7. Carga el CUE en tu emulador. Puedes empezar una partida nueva o continuar desde la tarjeta de memoria. Evita los estados rápidos de versiones anteriores.

Aplica el parche sobre el **BIN japonés original**, no sobre una copia ya parcheada.

SHA-256 del parche v1.8 — `2134969ae3f4c78715808bf75ddfeb9e4bd5d3e2e570b246b12d2eb45e3edcda`

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna
con Atlus ni SEGA. Aquí no se distribuye el juego ni ninguna parte de él: solo un parche que
modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
