# Crónica

Tu vida como una partida de rol, al estilo Baldur's Gate 3. Una sola página, sin instalar
nada, pensada para usarse desde el celular. Los datos quedan guardados en tu navegador.

En línea: https://magnetar-zip.github.io/vida-rol/

## Cómo funciona

Eliges las skills que te interesan, les pones el nivel que sientas que tienes, y de ahí
salen tus atributos, tu nivel de personaje y lo que se te va desbloqueando.

- **Test inicial**: unas preguntas por rama para partir con lo que ya sabes en vez de
  empezar todo en cero. Lo que declaras que manejas sube también sus pasos previos al
  mínimo necesario, así queda desbloqueado de entrada. Se puede rehacer cuando quieras.
- **Ficha**: nombre, concepto y retrato, elegido de una grilla o escrito a mano.
- **Clase**: sale sola de tus skills. El sustantivo lo pone tu rama más fuerte y el
  adjetivo la segunda, así que un músico que programa queda como "Bardo de circuitos".
  Cambia cuando cambias tú, y la crónica lo anota. Si prefieres una clase inventada,
  se destilda la opción en la ficha y queda la tuya.
- **Atributos**: Fuerza, Destreza, Constitución, Inteligencia, Sabiduría y Carisma.
  No se editan a mano: salen de los niveles de tus skills. Base 8, y cada 2 puntos de
  aprendizaje en skills de ese atributo suman 1, hasta 20.
- **Tu árbol**: las skills que elegiste, con nivel de 0 a 10 que pones tú.
- **Explorar**: el catálogo completo para buscar y sumar skills. Si agregas algo que
  depende de otra skill, esa se suma sola. También puedes crear una skill propia,
  eligiendo qué atributos te sube y de qué depende.
- **Misiones**: tus metas grandes, agrupadas por capítulo.
- **Subida de nivel**: cuando subes una skill, la pantalla se detiene con una fanfarria:
  el hito que acabas de alcanzar, lo que narra el máster, lo que se desbloqueó, y un
  botón para compartir la tarjeta como imagen.
- **Dado d20**: para decisiones sin peso. Escribes la decisión, eliges dificultad y con
  qué la intentas (un atributo o una skill, que suma competencia + modificador).
  Es un d20 de verdad, un icosaedro que rueda y rebota hasta quedar con la cara arriba.
  Se puede tirar con ventaja o desventaja: caen dos dados y se queda el más alto o el
  más bajo. Crítico en 20 y pifia en 1, con destello y vibración.
- **Crónica**: el máster narra cada subida de nivel, desbloqueo, misión cumplida y crítico.
- **Sonido**: la fanfarria y los dados suenan. Se apaga desde la tarjeta Datos de la ficha.

## El catálogo

Las skills viven en [`catalogo.json`](catalogo.json), aparte del código: hoy son 115
repartidas en 11 ramas (idiomas, música, deporte y cuerpo, arte y creación, cocina,
tecnología, casa y oficios, naturaleza y aire libre, dinero y trabajo, mente y bienestar,
gente y comunicación).

La idea es **una skill por cosa**: Japonés, Guitarra, Cocina, Programación. Lo específico
no son skills aparte, son **hitos**: la guía de qué significa cada nivel dentro de esa
skill. Tocando una skill en tu ficha ves la guía completa.

Para sumar una skill basta con editar ese archivo:

```json
{ "id": "mu_arpa", "name": "Arpa", "attrs": ["DES"],
  "requires": [{ "skill": "mu_lectura", "level": 3 }],
  "hitos": { "3": "Sacas melodías simples", "6": "Piezas completas", "9": "Repertorio de concierto" } }
```

- `id`: único en todo el archivo. Es como queda guardada la skill en la partida de cada
  persona, así que conviene no cambiarlo una vez publicado. Si una skill se fusiona con
  otra, se agrega la equivalencia vieja → nueva en `fusion` y las partidas existentes se
  migran solas.
- `attrs`: uno o varios de FUE, DES, CON, INT, SAB, CAR. Si pones dos, el nivel se
  reparte entre ambos.
- `hitos`: opcional, nivel → qué significa. Se muestra el último alcanzado bajo el nombre.
- `requires`: opcional, lista de `{skill, level}`. Se cumplen todos o la skill queda
  bloqueada. Conviene que sean pocos y amplios, no cadenas largas.

Las preguntas del test inicial están en el mismo archivo, en `test`, y cada una apunta al
`id` de una skill. Las respuestas y los niveles que dan salen de `escalas.dominio`.

## Cómo abrirla

Lo más simple es entrar a https://magnetar-zip.github.io/vida-rol/ y, en el celular,
agregarla a la pantalla de inicio.

Para abrirla local, el catálogo necesita un servidor: el navegador no deja que una página
abierta con doble clic lea archivos vecinos. Desde la carpeta del repo:

```
python3 -m http.server
```

y entra a http://localhost:8000. Si la abres con doble clic igual funciona todo lo demás;
solo Explorar y el test quedan sin catálogo, y lo avisa.

## Los datos

Viven en el `localStorage` del navegador donde la abres: no se suben a ningún lado, no hay
cuenta ni servidor. Cada navegador tiene su propia partida. En la pestaña Ficha hay
**Exportar copia** e **Importar copia** para moverla entre dispositivos o respaldarla.
