# Crónica de Mauri

App de rol de la vida real, estilo Baldur's Gate 3. Una sola página, sin instalar nada,
pensada para usarse desde el celular. Los datos quedan guardados en el navegador.

En línea: https://magnetar-zip.github.io/vida-rol/

## Qué tiene

- **Ficha**: nombre, clase, concepto e ícono, todo editable.
- **Atributos**: Fuerza, Destreza, Constitución, Inteligencia, Sabiduría y Carisma.
  No se editan a mano: salen de los niveles de las skills. Base 8, y cada 2 puntos de
  aprendizaje en skills de ese atributo suman 1, hasta 20.
- **Test inicial**: unas preguntas por rama que dejan la ficha con lo que ya sabes, en vez
  de partir todo en cero. Lo que declaras que manejas sube también sus pasos previos al
  mínimo necesario, así queda desbloqueado de entrada.
- **Tu árbol**: las skills que elegiste, con nivel de 0 a 10 que pones tú según lo que
  sientas que aprendiste.
- **Explorar**: catálogo de skills para buscar y sumar a tu árbol. Si agregas algo que
  depende de otra skill, esa se suma sola. También puedes crear una skill propia,
  eligiendo qué atributos te sube y de qué depende.
- **Desbloqueos**: una skill puede pedir cierto nivel en otras, y eso se edita desde
  cada skill.
- **Misiones**: las metas grandes, agrupadas por capítulo.
- **Dado d20**: para decisiones sin peso. Escribes la decisión, eliges dificultad y con
  qué la intentas (un atributo o una skill, que suma competencia + modificador).
  Crítico en 20 y pifia en 1, con animación.
- **Crónica**: el máster narra cada subida de nivel, desbloqueo, misión cumplida y crítico.

## El catálogo

Todas las skills que se pueden explorar viven en [`catalogo.json`](catalogo.json), aparte
del código. Para sumar una skill nueva basta con editar ese archivo:

```json
{ "id": "mu_violin", "name": "Violín", "attrs": ["DES"],
  "requires": [{ "skill": "mu_partituras", "level": 3 }] }
```

- `id`: único en todo el archivo, es como se referencia desde `requires`.
- `attrs`: uno o varios de FUE, DES, CON, INT, SAB, CAR. Si pones dos, el nivel se
  reparte entre ambos.
- `requires`: opcional, lista de `{skill, level}`.

Las preguntas del test inicial están en el mismo archivo, en `test`, y cada una apunta a
un `id` de skill. Las respuestas y los niveles que dan salen de `escalas.dominio`.

## Cómo abrirla

Lo más simple es entrar a https://magnetar-zip.github.io/vida-rol/ y, en el celular,
agregarla a la pantalla de inicio.

Para abrirla local, el catálogo necesita un servidor: el navegador no deja que una página
abierta con doble clic lea archivos vecinos. Desde la carpeta del repo:

```
python3 -m http.server
```

y entra a http://localhost:8000. Si la abres con doble clic igual funciona todo lo demás;
solo la pestaña Explorar y el test quedan sin catálogo, y lo avisa.

## Los datos

Viven en el `localStorage` del navegador donde la abres, no en este repo y no en la nube.
Cada navegador tiene su propia partida. En la pestaña Ficha hay **Exportar copia** e
**Importar copia** para moverla entre dispositivos o respaldarla.
