# Pista 3D con señales (Three.js)

Simulador 3D de un circuito con un autobús que obedece señales de tránsito, mostradas a la cámara de la laptop o puestas en la pista.

## Cómo abrirlo

1. Descarga o clona el repositorio.
2. Abre `index.html` en **Chrome**. No hace falta instalar nada; Three.js se carga desde internet.
3. Presiona **Encender cámara** y da permiso.

> Si Chrome no deja usar la cámara abriendo el archivo directo, levanta un servidor local en la carpeta:
> `python -m http.server 8000` y entra a `http://localhost:8000`.

## Señales

Se reconocen por su color. Imprímelas desde la carpeta `senales/`.

| Señal | Color | Qué hace el autobús |
|---|---|---|
| Derecha | Azul (rombo) | Gira a la derecha en el siguiente cruce |
| Avanza | Verde (círculo) | Sigue derecho; si estaba detenido, arranca |
| Stop | Rojo (octágono) | Frena de inmediato y espera otra señal |
| Izquierda | Amarillo (rombo) | Gira a la izquierda en el siguiente cruce |

Consejos: muestra la señal de frente, a 30–60 cm y con buena luz, y evita objetos grandes de esos colores en el fondo. Si detecta cosas que no son señales, sube el control **Tamaño mínimo de la señal**.

## Controles

- Botones o teclado: ← ↑ → y barra espaciadora (Stop).
- Cámaras: Libre, Seguir, Arriba y Vista del carrito.
- **Editar señales**: clic en un poste para cambiar la señal de la pista.
- **Tiempo real con el robot**: el robot (ESP32, Raspberry Pi, etc.) puede mandar por WebSocket `IZQUIERDA`, `DERECHA`, `AVANZA` o `STOP` (también `L R F S` o `{"cmd":"IZQUIERDA"}`).

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El simulador completo (Three.js + cámara + reconocimiento de señales) |
| `modelo/pista_carrito.glb` | Modelo 3D de la pista y el autobús para el editor de Three.js (threejs.org/editor → File → Import) |
| `senales/` | Imágenes de las 4 señales para imprimir |

## Cómo está hecho (para el equipo)

Todo el código está en `index.html`, dentro de `<script type="module">`:

- **Track**: el circuito es un grafo de cruces (`NODES`) unidos por caminos (`EDGES`). Para cambiar el trazado, edita esos puntos.
- **Movement**: el autobús sigue el carril derecho; en cada cruce `decide()` elige la salida según el comando o la señal.
- **Camera sign recognition**: `analyze()` reduce cada cuadro de la cámara a 160×120, clasifica los píxeles por color y busca la mancha más grande. La señal se acepta si aparece en 7 de los últimos 10 cuadros.
