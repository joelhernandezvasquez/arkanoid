# SPEC 01 — MVP jugable de Arkanoid

> **Status:** Draft
> **Depends on:** —
> **Date:** 2026-08-04
> **Objective:** Construir una versión mínima jugable de Arkanoid en el navegador, con un solo nivel de bloques, control por teclado, vidas, puntaje y sonido, usando los assets existentes.

## Scope

**In:**

- Canvas HTML5 donde se dibuja paleta, bola y bloques usando `assets/spritesheet.js` (`loadSpritesheet`, `drawSprite`).
- Control de la paleta con teclado (flechas izquierda/derecha y A/D).
- Física básica: la bola rebota en paredes (izquierda, derecha, arriba) y en la paleta; el ángulo de rebote en la paleta depende del punto de impacto (borde vs. centro).
- Un único layout fijo de bloques: 7 filas (una por color: `gray`, `red`, `yellow`, `cyan`, `magenta`, `hotpink`, `green`), todas del mismo ancho de columnas.
- Cada bloque se destruye de un solo golpe, sin importar el color.
- Sistema de vidas: el jugador inicia con 3 vidas; al caer la bola se resta una vida y la bola/paleta se reinician al centro; al llegar a 0 vidas es Game Over.
- Condición de victoria: romper todos los bloques del layout.
- Puntaje simple: cada bloque roto suma puntos fijos (mismo valor para todos los colores); se muestra en pantalla en tiempo real.
- HUD (vidas y puntaje) como texto HTML fuera del `<canvas>`.
- Pantalla/estado de inicio con botón o tecla para arrancar el juego (la bola no se mueve hasta iniciar).
- Pantalla de Game Over y de Victoria, cada una con botón "Jugar de nuevo" que reinicia el estado completo (vidas, puntaje, bloques, posición de bola/paleta) sin recargar la página.
- Sonido: `assets/sounds/ball-bounce.mp3` al rebotar en pared o paleta, `assets/sounds/break-sound.mp3` al romper un bloque.
- Archivos nuevos: `index.html`, `js/game.js`, `css/style.css`.

**Out of scope (for future specs):**

- Múltiples niveles o progresión entre niveles.
- Resistencia variable por color de bloque (bloques indestructibles o de varios golpes).
- Power-ups o power-downs.
- Pausa durante el juego.
- Controles por mouse o touch.
- Tabla de puntajes altos / persistencia entre sesiones.
- Animaciones de explosión (`EXPLOSION_FRAMES`) al romper bloques — el MVP puede quitar el bloque directamente sin animar la secuencia de 4 frames.
- Versión responsive/móvil.

## Data model

```js
// Estado central del juego, en js/game.js
const state = {
  screen: 'start', // 'start' | 'playing' | 'gameover' | 'win'
  score: 0,
  lives: 3,
  paddle: { x: 0, y: 0, w: 162, h: 14 },
  ball: { x: 0, y: 0, dx: 0, dy: 0, radius: 8 },
  blocks: [ /* { x, y, w, h, color, alive } */ ],
};
```

Convenciones:

- Origen de coordenadas: esquina superior izquierda del canvas.
- Velocidades en píxeles por frame (`dx`, `dy`), actualizadas dentro de un loop con `requestAnimationFrame`.
- El layout de `blocks` se genera al iniciar/reiniciar la partida a partir de un arreglo fijo de 7 colores (uno por fila) y un número fijo de columnas.

## Implementation plan

1. Crear `index.html` con el `<canvas>`, el HUD (vidas/puntaje) en HTML, las pantallas de start/game over/win como elementos ocultos por defecto, y las referencias a `assets/spritesheet.js`, `css/style.css` y `js/game.js`.
2. Crear `css/style.css` con estilos mínimos: centrado del canvas, tipografía del HUD, y estilos de las pantallas de start/game over/win.
3. En `js/game.js`, implementar `loadSpritesheet` + dibujo estático: paleta, bola y el layout completo de 7 filas de bloques en sus posiciones iniciales, sin movimiento todavía. Prueba manual: abrir `index.html`, ver paleta/bola/bloques dibujados correctamente.
4. Implementar el control de paleta por teclado (flechas y A/D) y su límite dentro de los bordes del canvas. Prueba manual: mover la paleta de un lado a otro sin salirse del canvas.
5. Implementar el movimiento de la bola y su rebote contra paredes y paleta (con ángulo según punto de impacto), arrancando solo cuando `state.screen === 'playing'`. Prueba manual: iniciar el juego, ver la bola rebotar indefinidamente sin bloques.
6. Implementar colisión bola-bloque: al impactar un bloque, se marca `alive: false`, se suma el puntaje, se reproduce `break-sound.mp3` y se actualiza el HUD. Prueba manual: romper varios bloques y ver el puntaje subir.
7. Implementar la pérdida de vida (bola cae bajo la paleta): restar vida, reiniciar posición de bola/paleta, actualizar HUD; si `lives === 0`, pasar a pantalla Game Over. Prueba manual: dejar caer la bola 3 veces y ver la pantalla de Game Over.
8. Implementar la condición de victoria (todos los bloques `alive: false`) pasando a pantalla de Victoria. Prueba manual: romper todos los bloques y ver la pantalla de Victoria.
9. Implementar pantalla de inicio (botón/tecla Start) y botones "Jugar de nuevo" en Game Over/Victoria que reinician `state` por completo y regeneran el layout de bloques. Prueba manual: completar un ciclo start → jugar → game over/win → jugar de nuevo, sin recargar la página.
10. Añadir el sonido `ball-bounce.mp3` en cada rebote contra pared o paleta. Prueba manual: escuchar el sonido en cada rebote.

## Acceptance criteria

- [ ] `index.html` carga sin errores en la consola del navegador.
- [ ] La paleta se mueve con flechas izquierda/derecha y con A/D, sin salir de los límites del canvas.
- [ ] La pantalla de inicio se muestra antes de jugar y la bola no se mueve hasta pulsar Start.
- [ ] La bola rebota correctamente en las paredes izquierda, derecha y superior, y en la paleta.
- [ ] El ángulo de rebote en la paleta cambia según si el impacto es en el centro o en un borde.
- [ ] Romper un bloque lo elimina del canvas, suma puntos al puntaje visible en el HUD y reproduce `break-sound.mp3`.
- [ ] Cada rebote en pared o paleta reproduce `ball-bounce.mp3`.
- [ ] Perder la bola resta una vida visible en el HUD y reinicia la posición de bola y paleta.
- [ ] Al llegar a 0 vidas se muestra la pantalla de Game Over.
- [ ] Al romper todos los bloques se muestra la pantalla de Victoria.
- [ ] El botón "Jugar de nuevo" en Game Over o Victoria reinicia vidas, puntaje, bloques, y posición de bola/paleta sin recargar la página.

## Decisions

- **Sí:** control solo por teclado (flechas y A/D). Evita la complejidad extra de manejar mouse o touch en el MVP.
- **Sí:** sistema de 3 vidas en vez de una sola vida. Es el comportamiento clásico esperado de Arkanoid y no añade complejidad significativa.
- **Sí:** un único nivel con layout fijo de 7 filas por color. Suficiente para un MVP jugable; múltiples niveles quedan para otro spec.
- **Sí:** todos los bloques se rompen de un golpe, sin distinción por color más allá del puntaje/estética. Simplifica el estado por bloque a un booleano `alive`.
- **Sí:** HUD como HTML fuera del canvas. Más simple de estilizar con CSS que `ctx.fillText`.
- **Sí:** reinicio mediante botón "Jugar de nuevo" en vez de recarga manual de página. Da un ciclo de juego completo sin depender del navegador.
- **No:** animaciones de explosión (`EXPLOSION_FRAMES`) al romper bloques. El asset existe pero añade lógica de temporización no esencial para el MVP; el bloque se elimina directamente.
- **No:** pausa, power-ups, múltiples niveles, tabla de puntajes altos, controles por mouse/touch. Quedan fuera para mantener el MVP acotado.

## What is **not** in this spec

- Múltiples niveles o progresión.
- Bloques con resistencia variable o indestructibles.
- Power-ups/power-downs.
- Pausa durante el juego.
- Controles por mouse o touch.
- Persistencia de puntajes altos.
- Animación de explosión al romper bloques.
- Versión responsive/móvil.

Cada uno de estos, si se implementa, va en su propio spec.
