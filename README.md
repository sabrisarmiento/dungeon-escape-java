# La Fuga de la Mazmorra

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Build-Gradle-02303A?logo=gradle&logoColor=white)
![JUnit](https://img.shields.io/badge/Tests-JUnit%205-25A162?logo=junit5&logoColor=white)
![Gson](https://img.shields.io/badge/JSON-Gson-blue)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Juego de mazmorras por turnos en Java, con laberintos generados proceduralmente, monstruos y cofres con comportamientos distintos, guardado de partidas, ranking y salida gráfica. Se puede jugar en una **ventana con sprites y sonido**

> **Trabajo práctico grupal** de la materia *CB100 – Algoritmos y Estructuras de Datos*, Facultad de Ingeniería de la Universidad de Buenos Aires (FIUBA). Grupo **JavaEdition**

---

## Índice

- [¿De qué trata el juego?](#de-qué-trata-el-juego)
- [Mi rol en el proyecto](#mi-rol-en-el-proyecto)
- [Funcionalidades](#funcionalidades)
- [Tech stack](#tech-stack)
- [Cómo ejecutarlo paso a paso](#cómo-ejecutarlo-paso-a-paso)
- [Controles](#controles)
- [Configuración](#configuración)
- [Estructuras de datos y algoritmos](#estructuras-de-datos-y-algoritmos)
- [Arquitectura y estructura del proyecto](#arquitectura-y-estructura-del-proyecto)
- [Tests](#tests)
- [Documentación completa](#documentación-completa)
- [Equipo](#equipo)
- [Créditos y licencia](#créditos-y-licencia)

---

## ¿De qué trata el juego?

Un héroe tiene que llegar a la **salida** de una mazmorra antes de quedarse sin **energía**. Cada acción es un paso: el héroe se mueve (o usa un objeto, o espera) y después se mueven los monstruos

- Cada terreno cuesta energía distinta: **piso 1, agua 3, lava 8** (configurable)
- Los **cofres** suman 100 puntos y pueden dar objetos, efectos temporales o ser trampas
- Los **monstruos** persiguen, vagan, congelan, atraviesan paredes o duermen hasta que te acercás
- Hay tres dificultades:

| Dificultad | Mundo | Cofres | Monstruos |
|---|---|---|---|
| **Fácil** | 1 plano de 25 × 40 | 12 | 4 |
| **Medio** | 1 tablero de 3 pisos (15 × 20) unidos por escaleras | 6 | 6 |
| **Difícil** | 3 tableros de 3 pisos (9 planos), unidos por escaleras y pasillos formando un ciclo | 3 | 10 |

**Puntaje** = `cofres abiertos × 100 + energía restante × 2 − pasos`. Al terminar, el puntaje entra a un **ranking** (top 10) que se conserva entre ejecuciones

---

## Mi rol en el proyecto

Soy **Sabrina Araceli Sarmiento** y en el grupo estuve a cargo del **Modelo base** del juego:

- `Mazmorra` (estado de la partida) y las reglas del juego que se aplican en cada paso
- `Mundo` y `Plano`: grilla de terreno, celdas visitadas, entidades por plano, y el **grafo de planos** para verificar que la salida sea alcanzable
- `Heroe`: energía, ubicación, inventario (hash `id → cantidad`) y efectos activos
- `Agenda`: eventos programados para pasos futuros, implementada con **cola de prioridad** y desempate FIFO
- `ColocadorDeConexiones`: coloca escaleras y pasillos entre planos (el generador no los conoce)
- `Puntaje`, `Ranking` y los *records* de valor del modelo (`Posicion`, `Ubicacion`, `Conexion`, `EventoProgramado`, `Costo`)
- Los tests unitarios de todo lo anterior

El resto del equipo trabajó en estructuras de datos, generador de laberintos, monstruos y cofres, persistencia y vistas, e integración (ver [Equipo](#-equipo)). El detalle de qué hizo cada integrante está en el [informe final](docs/JavaEdition-TP2.pdf)

---

## Funcionalidades

- **Generación procedural de laberintos** con backtracking iterativo (pila explícita) y semilla reproducible
- **Validador de planos** con 11 reglas (conexidad por BFS, bordes, proporción de piso, salida en la celda más lejana, etc.)
- **Generador intercambiable**: el contrato es una sola interfaz `String generar(String json)`, de modo que el generador de otro grupo encaja sin cambiar código
- **Mundo multi-plano**: escaleras entre pisos y pasillos entre tableros, con verificación de alcanzabilidad de la salida
- **5 tipos de monstruo** (polimorfismo): Errante, Cazador (Dijkstra), Fantasma (atraviesa paredes), Congelador y Dormilón
- **10 tipos de cofre**: puntos, zapatos de agua, poción de energía, trampa de energía, sueño, escudo, daga, brújula, puente y trampa de lava
- **Efectos temporales** programados en una agenda (zapatos, escudo, sueño, puente, lava, congelamiento)
- **Guardar y retomar** la partida exactamente igual (JSON)
- **Ranking** persistente con top 10 sobre un árbol AVL
- **Ventana gráfica** con sprites y 🔊 **sonido** (efectos + música)

---

## Tech stack

| Área | Tecnologías |
|---|---|
| Lenguaje | Java 17+ (records, `switch` expressions, text blocks) |
| Build | Gradle (wrapper incluido) |
| Tests | JUnit 5 |
| JSON | Gson |
| Gráficos | `BufferedImage` / `ImageIO` (BMP), Swing (ventana) |
| Sonido | `javax.sound` + `mp3spi` (MP3) |
| Control de versiones | Git + Pull Requests por rama (`feat/…`, `fix/…`, `docs/…`) |

---

## Cómo ejecutarlo paso a paso

### 1. Requisitos

- **JDK 17 o superior** → comprobalo con `java -version`
- **Git**
- No hace falta instalar Gradle: el proyecto trae el *wrapper* (`gradlew`)

### 2. Clonar el repositorio

```bash
git clone <URL-DEL-REPOSITORIO>
cd <NOMBRE-DEL-REPOSITORIO>
```

### 3. Jugar en la ventana gráfica (modo por defecto)

```bash
# Linux / macOS
./gradlew run

# Windows (PowerShell o CMD)
gradlew.bat run
```

Se abre una ventana, elegís **cargar partida** (si hay una guardada) o una **dificultad**, y a jugar

### 4. Jugar por consola

```bash
./gradlew run --args="--consola"
```

El tablero se dibuja con caracteres y se juega escribiendo comandos (ver [Controles](#-controles))

### 5. Opciones de ejecución

| Opción | Efecto |
|---|---|
| `--consola` | Juega por la terminal en lugar de la ventana |
| `--sin-sonido` | Desactiva música y efectos |
| `<ruta>` | Ruta a un `configuracion.json` alternativo |

Ejemplo: `./gradlew run --args="--consola --sin-sonido"`

### 6. Archivos que genera el juego

Se guardan junto a `configuracion.json` (carpeta `app/`):

| Archivo | Qué es |
|---|---|
| `partida.json` | Partida guardada (se puede retomar al volver a abrir el juego) |
| `ranking.json` | Ranking de puntajes (si lo borrás, empieza de cero) |
| `salida/paso-XXXX.bmp` | "Película" de la partida: una imagen BMP por paso |

> Si el sonido da problemas (por ejemplo, una máquina sin placa de audio), el juego avisa por consola y sigue en silencio

---

## Controles

### Ventana gráfica

| Tecla | Acción |
|---|---|
| Flechas o `W` `A` `S` `D` | Moverse |
| `E` | Esperar un turno |
| `U` | Usar el objeto elegido del inventario |
| `R` | Mostrar la ruta de menor costo a la salida (Dijkstra) |
| `I` | Ver el inventario |
| `G` | Guardar la partida |

También hay botones en el panel lateral (Guardar, Esperar, Usar, Salir y guardar).

### Consola

| Comando | Acción |
|---|---|
| `w` `a` `s` `d` | Moverse |
| `e` | Esperar |
| `u` o `usar <objeto>` | Usar un objeto (ej: `pocion`, `escudo`, `daga`, `brujula`, `zapatos`, `sueno`) |
| `ruta` | Ruta de menor costo hasta la salida |
| `inventario` | Ver inventario |
| `g` | Guardar |
| `q` | Salir (guarda el progreso) |
| `ayuda` | Ver los comandos |

---

## Configuración

Todo se parametriza en [`app/configuracion.json`](app/configuracion.json) — no hay valores escondidos en el código:

```json
{
  "energiaInicial": 100,
  "costos": { "piso": 1, "agua": 3, "lava": 8 },
  "semilla": null,
  "entidades": { "danioBasico": 30, "duracionEscudo": 10, "...": "..." },
  "dificultades": {
    "FACIL":   { "tableros": 1, "pisos": 1, "filas": 25, "columnas": 40, "cofres": 12, "monstruos": 4 },
    "MEDIO":   { "tableros": 1, "pisos": 3, "filas": 15, "columnas": 20, "cofres": 6,  "monstruos": 6 },
    "DIFICIL": { "tableros": 3, "pisos": 3, "filas": 15, "columnas": 20, "cofres": 3,  "monstruos": 10 }
  }
}
```

- **`semilla`**: con `null` cada partida es distinta; con un número, el mismo mundo se repite (ideal para reproducir bugs o jugar el mismo nivel)
- **`entidades`**: daños, duraciones de efectos y energía de las pociones

---

## Estructuras de datos y algoritmos

| Estructura / algoritmo | Dónde se usa |
|---|---|
| **Pila** (`ArrayDeque`) | Backtracking del generador de laberintos |
| **Cola** (`ArrayDeque`) | BFS: validación de conexidad, salida más lejana, alcanzabilidad entre planos |
| **Cola de prioridad** (`PriorityQueue`) | `Agenda` de eventos y Dijkstra |
| **Tabla hash** (`HashMap`/`HashSet`) | Inventario, efectos activos, celdas visitadas, catálogos de fábricas |
| **Lista** (`LinkedList`/`ArrayList`) | Entidades de cada plano y log de la partida |
| **Árbol AVL** (implementación propia) | Ranking: inserción en O(log n) aunque los puntajes lleguen ordenados |
| **Grafo con pesos** (implementación propia) | Cada plano es un grafo (celda = vértice, movimiento = arista con costo); Dijkstra para los cazadores |

Siguiendo el régimen de la materia, se usa primero la API de Java y las estructuras propias solo donde la API no tiene equivalente (AVL y grafo). Las estructuras `Lista`, `Pila`, `Cola`, `ColaDePrioridad` y `TablaHash` implementadas a mano se conservan con sus tests como parte del trabajo de la materia, aunque el juego no las usa

---

## Arquitectura y estructura del proyecto

Regla central de diseño: **el modelo no sabe cómo se dibuja, cómo suena ni cómo se guarda.** Las fronteras con el exterior son interfaces:

```
                     ┌─────────────────────┐
  GeneradorDeLaberinto ──▶│       MODELO        │◀── Vista (BMP / ventana)
  (propio o ajeno)       │ Mazmorra · Mundo ·  │◀── Sonido (detector externo)
                         │ Plano · Heroe ·     │
  Persistencia (JSON) ──▶│ Agenda · Monstruo · │
                         │ Cofre               │
                     └─────────────────────┘
```

```
app/
├── configuracion.json
├── sonidos/                 # efectos y música (.mp3)
├── sprites/                 # imágenes de la ventana gráfica
└── src/
    ├── main/java/
    │   ├── Principal/       # punto de entrada, controlador y ventana
    │   ├── modelo/          # Mazmorra, Mundo, Plano, Heroe, Agenda, reglas, eventos
    │   ├── entidades/       # Monstruo y Cofre (clases abstractas) + objetos usables
    │   ├── estructuras/     # ArbolAVL, GrafoConPesos y estructuras propias
    │   ├── generador/       # GeneradorDeLaberinto, generador propio y validador (R1–R11)
    │   ├── persistencia/    # configuración, guardado de partida y ranking (JSON)
    │   ├── vista/           # Vista, VistaBmp, VistaGrafica, sprites
    │   ├── sonido/          # Sonido, SonidoDelJuego, SinSonido, DetectorDeSonidos
    │   └── librerias/       # librerías de la cátedra (JuegoVisual, ReproductorDeSonido)
    └── test/java/           # tests JUnit por paquete
```

Decisiones de diseño destacadas:

- **Método plantilla** en `Monstruo.actuar()` y `Cofre.abrir()`: cada subclase solo define su comportamiento propio
- **Catálogos de fábricas** (`Catalogo<T>`): monstruos y cofres se sortean y se reconstruyen desde el guardado por identificador, sin que el modelo conozca los tipos concretos
- **Eventos polimórficos** en la agenda (`FinEfectoHeroe`, `FinPuente`, `FinSueno`, …) que saben ejecutarse solos
- **Records** para todos los objetos de valor y para los datos de persistencia, con conversores que separan el modelo del JSON
- **Sonido sin tocar el modelo**: `DetectorDeSonidos` compara una "foto" de la partida antes y después de cada acción

---

## Tests

```bash
./gradlew test
```

Incluye tests unitarios de estructuras, reglas del juego, generador y validador (una prueba por cada regla R1–R11), monstruos, cofres, objetos, persistencia, vista BMP y sonido

---

## Documentación completa

El informe final del trabajo (decisiones de diseño, diagramas de clases, respuestas al cuestionario, manual de usuario, manual del programador y la sección de cada integrante) está en [`docs/JavaEdition-TP2.pdf`](docs/JavaEdition-TP2.pdf).

---

## Equipo

Grupo **JavaEdition** — CB100, FIUBA:

| Integrante | Área |
|---|---|
| Sabrina Araceli Sarmiento | Modelo base: `Mazmorra`, `Mundo`, `Plano`, `Heroe`, `Agenda`, conexiones |
| Franco Yapura | Estructuras de datos: AVL, grafo y estructuras propias |
| Lukas Agustin Peneff | Generador de laberintos, validador y grafo del plano (BFS, Dijkstra) |
| Sofía Toledo | Monstruos, cofres, objetos y catálogos |
| Sofía Abril Rial | Persistencia JSON, ranking, vista BMP y ventana gráfica |
| Santiago Núñez | Integración, programa principal y tests de punta a punta |

---

## Créditos y licencia

- Proyecto académico desarrollado en la Facultad de Ingeniería de la UBA. El enunciado y las librerías `JuegoVisual` y `ReproductorDeSonido` (carpeta `librerias/`) pertenecen a la cátedra Schmidt
- Los sprites fueron dibujados por una integrante del equipo
- El código del proyecto se distribuye bajo licencia **MIT**. Ver [`LICENSE`](LICENSE)
