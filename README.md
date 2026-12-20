# Crónica de Mauri

App de rol de la vida real, estilo Baldur's Gate 3. Una sola página, sin instalar nada,
pensada para usarse desde el celular. Los datos quedan guardados en el navegador.

## Qué tiene

- **Ficha**: nombre, clase, concepto e ícono, todo editable.
- **Atributos**: Fuerza, Destreza, Constitución, Inteligencia, Sabiduría y Carisma.
  No se editan a mano: salen de los niveles de las skills. Base 8, y cada 2 puntos de
  aprendizaje en skills de ese atributo suman 1, hasta 20.
- **Árbol de skills** en ramas (Idiomas, Música, Cielo y naturaleza, Creación, Técnica,
  Cuerpo, Vida diaria). El nivel va de 0 a 10 y lo pones tú según lo que sientas que
  aprendiste. Se pueden agregar, editar y quitar skills y ramas.
- **Desbloqueos**: una skill puede pedir cierto nivel en otras. Vienen algunos armados
  (hiragana 5 + katakana 5 abren kanji básico; leer partituras 4 abre un instrumento;
  programación 3 + electrónica 3 abren domótica) y se editan desde cada skill.
- **Misiones**: las metas grandes, agrupadas por capítulo.
- **Dado d20**: para decisiones sin peso. Escribes la decisión, eliges dificultad y con
  qué la intentas (un atributo o una skill, que suma competencia + modificador).
  Crítico en 20 y pifia en 1, con animación.
- **Crónica**: el máster narra cada subida de nivel, desbloqueo, misión cumplida y crítico.

## Cómo abrirla

Abre `index.html` en cualquier navegador. En el celular, lo más cómodo es publicarla con
GitHub Pages y agregarla a la pantalla de inicio.

## Los datos

Viven en el `localStorage` del navegador donde la abres, no en este repo y no en la nube.
Cada navegador tiene su propia partida. En la pestaña Ficha hay **Exportar copia** e
**Importar copia** para moverla entre dispositivos o respaldarla.
