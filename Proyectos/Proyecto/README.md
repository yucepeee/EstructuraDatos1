# 🚚 Simulador de Centro Logístico

Aplicación educativa de escritorio desarrollada con **Python** y **Flet** para
visualizar el funcionamiento de un centro logístico y comparar estructuras de
datos enlazadas en operaciones reales.

El sistema permite crear almacenes, registrar pedidos y vehículos, gestionar
despachos por prioridad y recorrer una ruta circular desde una interfaz
interactiva.

---

## ✨ Funcionalidades

- 🏭 **Red de almacenes circular** con recorridos bidireccionales.
- 🚛 **Flota de vehículos** administrada mediante una cola circular.
- 📦 **Cola de pedidos por prioridad**, atendiendo primero los valores mayores.
- ⚖️ **Asignación por capacidad**, con un máximo de 10 unidades por vehículo.
- 🧱 **Carga tipo pila (LIFO)** dentro de cada vehículo.
- ↩️ **Deshacer y rehacer despachos** mediante pilas de historial.
- 🛣️ **Avance de ruta** y descarga automática al completar una vuelta.
- 🤖 **Demostración automática** con datos y animaciones de ejemplo.
- 📊 **Métricas aproximadas** de operaciones, recorridos y tiempo de ejecución.

---

## ⚖️ Capacidad y prioridades

Cada vehículo tiene una capacidad máxima de **10 unidades**.

| Prioridad del pedido | Espacio ocupado |
| ---: | ---: |
| `1` a `4` | 1 unidad |
| `5` a `9` | 2 unidades |
| `10` o superior | 10 unidades |

La interfaz presenta `1-10` como rango de referencia, aunque el motor admite
prioridades enteras positivas sin limitar el valor superior.

> Los pedidos de igual prioridad conservan el orden de llegada y se procesan
> con una cola estable basada en una lista enlazada.

---

## 🧠 Estructuras de datos implementadas

Las implementaciones manuales se encuentran en
[`src/models/structures.py`](src/models/structures.py).

| Estructura | Uso en el proyecto |
| --- | --- |
| `DoublyLinkedList` | Inventario y operaciones básicas con nodos enlazados |
| `CircularDoublyLinkedList` | Ruta circular de almacenes |
| `PriorityQueue` | Pedidos pendientes ordenados por prioridad |
| `CircularQueue` | Rotación circular de la flota |
| `Stack` | Carga LIFO de vehículos e historial |
| `UndoRedoManager` | Pilas independientes de deshacer y rehacer |

Las estructuras mantienen enlaces explícitos entre nodos y no utilizan
estructuras de colección equivalentes para representar sus operaciones
principales.

---

## 🗂️ Arquitectura

```text
src/
├── main.py                       # Punto de entrada de Flet
├── controllers/
│   └── app_controller.py         # Coordinación y medición de operaciones
├── models/
│   ├── logistic_engine.py        # Paquetes, vehículos, almacenes y despachos
│   └── structures.py             # Implementaciones enlazadas
├── views/
│   ├── desktop_view.py           # Interfaz principal
│   └── responsive_components.py  # Componentes visuales y métricas
├── test_engine.py                # Pruebas del motor logístico
└── test_structures.py            # Pruebas de las estructuras
```

El proyecto sigue una separación entre modelo, controlador y vista:

```mermaid
flowchart LR
    A[Vista Flet] --> B[AppController]
    B --> C[LogisticEngine]
    C --> D[PriorityQueue]
    C --> E[CircularQueue]
    C --> F[Stack]
    C --> G[Listas enlazadas]
```

---

## 🛠️ Requisitos

- Python **3.10** o superior
- Flet

El archivo [`requirements.txt`](requirements.txt) no contiene dependencias
actualmente. Instálalas manualmente o agrega Flet a ese archivo para usar
`pip install -r requirements.txt`.

---

## 🚀 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/yucepeee/EstructuraDatos1.git
cd EstructuraDatos1/Proyectos/Proyecto
```

### 2. Crear el entorno virtual

**Windows**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS o Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar Flet

```bash
python -m pip install flet
```

### 4. Ejecutar el simulador

Desde la raíz del proyecto:

```bash
python src/main.py
```

Flet abrirá la interfaz de escritorio de forma automática.

---

## 🎮 Uso rápido

1. Agrega uno o varios **almacenes**.
2. Registra los **vehículos** con sus identificadores o placas.
3. Ingresa los pedidos indicando ID y prioridad.
4. Pulsa **Despachar Siguiente** para asignar el pedido urgente.
5. Usa **Avanzar Ruta** después de cargar vehículos.
6. Prueba **Deshacer**, **Rehacer** o **Ejecutar Demo**.

Los vehículos que alcanzan la carga completa aparecen en la sección de
**Vehículos Despachados** y descargan su contenido al completar el recorrido
circular.

---

## 🧪 Pruebas

Ejecuta las pruebas desde la carpeta `src`:

```bash
cd src
python -m unittest test_structures test_engine
```

Las pruebas cubren:

- Inserción y eliminación en listas doblemente enlazadas.
- Ordenación de la cola de prioridad.
- Comportamiento circular de vehículos.
- Despacho según prioridad y capacidad.
- Operaciones básicas de deshacer.

---

## 📦 Ejecutable incluido

El proyecto incluye archivos generados de PyInstaller:

- [`SimuladorLogistico.spec`](SimuladorLogistico.spec)
- [`build/SimuladorLogistico/`](build/SimuladorLogistico/)

El ejecutable corresponde a una compilación previa y puede no reflejar cambios
posteriores realizados en el código fuente.

---

## ℹ️ Alcance del proyecto

- Los datos se mantienen únicamente en memoria y se reinician al cerrar.
- Las métricas son aproximaciones utilizadas con fines educativos.
- El simulador demuestra estructuras y algoritmos, no un sistema logístico
  real de producción.

---

## 🎓 Objetivo pedagógico

Este proyecto permite observar visualmente:

- Inserción y recorrido de nodos.
- Atención de elementos por prioridad.
- Comportamiento LIFO de una pila.
- Rotación circular de una cola.
- Recorrido circular en estructuras bidireccionales.
- Uso práctico de deshacer y rehacer.
- Medición aproximada del costo operativo.

---

## 👨‍🏫 Datos académicos

- **Autor:** Gabriel Romulo Arnez Joven
- **Registro:** `220000417`
- **Materia:** Estructura de Datos 1
- **Docente:** Ing. Juan Carlos Peinado Pereira
