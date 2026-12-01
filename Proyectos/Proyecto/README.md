# 🚚 Simulador de Logística Inteligente y Despacho de Recursos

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

## ⏱️ Análisis de complejidad temporal

En esta sección, `n` representa la cantidad de elementos recorridos por la
operación: nodos de una lista o cola, vehículos de la flota o paquetes de una
pila. Las complejidades corresponden al peor caso, salvo que se indique
expresamente.

### Implementaciones de estructuras

| Método | Complejidad | Motivo |
| --- | --- | --- |
| `Node.__init__` | **O(1)** | Inicializa datos y enlaces sin recorrer elementos. |
| `DoublyLinkedList.__init__` | **O(1)** | Inicializa referencias y contador. |
| `DoublyLinkedList.append` | **O(1)** | Usa `tail`; no recorre la lista. |
| `DoublyLinkedList.prepend` | **O(1)** | Modifica directamente `head`. |
| `DoublyLinkedList.remove` | **O(n)** | Puede buscar el elemento desde `head` hasta encontrarlo o llegar al final. |
| `DoublyLinkedList.search` | **O(n)** | Recorre secuencialmente los nodos hasta encontrar el dato. |
| `Stack.__init__` | **O(1)** | Inicializa la cima y el contador. |
| `Stack.push` | **O(1)** | Inserta directamente sobre `top`. |
| `Stack.pop` | **O(1)** | Extrae directamente el elemento superior. |
| `Stack.is_empty` | **O(1)** | Comprueba una única referencia. |
| `UndoRedoManager.__init__` | **O(1)** | Crea dos pilas vacías. |
| `UndoRedoManager.record_action` | **O(1)** | Empuja una acción y reemplaza la pila de rehacer. |
| `UndoRedoManager.undo` | **O(1)** | Realiza `pop` y `push` constantes. |
| `UndoRedoManager.redo` | **O(1)** | Realiza `pop` y `push` constantes. |
| `CircularQueue.__init__` | **O(1)** | Inicializa `tail` y contador. |
| `CircularQueue.enqueue` | **O(1)** | Actualiza enlaces alrededor de `tail`. |
| `CircularQueue.dequeue` | **O(1)** | Lee el primero mediante `tail.next` y actualiza la cola. |
| `PriorityQueue.__init__` | **O(1)** | Inicializa `head` y contador. |
| `PriorityQueue.enqueue` | **O(n)** | Busca la posición según la prioridad y mantiene el orden estable. |
| `PriorityQueue.dequeue` | **O(1)** | El elemento máximo permanece siempre en `head`. |
| `CircularDoublyLinkedList.__init__` | **O(1)** | Inicializa referencias y contador. |
| `CircularDoublyLinkedList.append` | **O(1)** | Se enlaza directamente con `tail` y `head`. |

### Motor logístico

| Método | Complejidad | Motivo |
| --- | --- | --- |
| `Package.__init__` | **O(1)** | Asigna identificador y prioridad. |
| `Package.get_weight` | **O(1)** | Realiza comparaciones constantes. |
| `Vehicle.__init__` | **O(1)** | Crea la pila y asigna la capacidad. |
| `Vehicle.current_load_weight` | **O(n)** | Recorre todos los paquetes de la carga de la pila. |
| `Warehouse.__init__` | **O(1)** | Asigna el nombre y crea una lista vacía. |
| `LogisticEngine.__init__` | **O(1)** | Inicializa las estructuras principales. |
| `LogisticEngine.add_warehouse` | **O(1)** | Agrega al final y registra una acción constante. |
| `LogisticEngine.register_vehicle` | **O(1)** | Encola el vehículo al final de la cola circular. |
| `LogisticEngine.receive_order` | **O(n)** | Inserta el pedido en la cola de prioridad recorriendo la posición adecuada. |
| `LogisticEngine.dispatch_next_order` | **O(n)** | Busca entre los vehículos y calcula cargas de sus pilas; también puede reinsertar el pedido con costo lineal. |

### Controlador

| Método | Complejidad | Motivo |
| --- | --- | --- |
| `AppController.__init__` | **O(1)** | Inicializa el motor y las variables de medición. |
| `AppController._measure_time` | **O(1)** adicional | El envoltorio solo mide y registra; el costo total depende del método ejecutado. |
| `AppController.add_warehouse` | **O(1)** | Delegado a una inserción constante en la lista circular. |
| `AppController.has_dispatched_vehicles` | **O(n)** | Recorre toda la cola circular de vehículos. |
| `AppController._empty_dispatched_vehicles` | **O(n)** | Recorre vehículos y puede desapilar todos los paquetes cargados. |
| `AppController.advance_route` | **O(n)** | Avanza en O(1), pero una vuelta completa puede verificar y vaciar todos los vehículos. |
| `AppController.add_vehicle` | **O(1)** | Delegado al encolamiento constante de la flota. |
| `AppController.add_order` | **O(n)** | `receive_order` recorre la cola de prioridad para encontrar la posición. |
| `AppController.dispatch_order` | **O(n)** | Delegado a la búsqueda del vehículo y al cálculo de las cargas. |
| `AppController.undo_action` | **O(1)** adicional | Ejecuta `_undo_logic`; el retorno a la cola puede ser lineal. |
| `AppController._undo_logic` | **O(n)** | Extrae el paquete y lo vuelve a insertar en la cola de prioridad. |
| `AppController.redo_action` | **O(n)** | Ejecuta el cálculo de pasos y delega a `_redo_logic`. |
| `AppController._redo_logic` | **O(n)** | Busca el paquete recorriendo la cola de prioridad antes de reapilarlo. |

### Vistas y métricas

| Método | Complejidad | Motivo |
| --- | --- | --- |
| `StackView.__init__` | **O(n)** | Construye la vista recorriendo inicialmente todos los paquetes de la pila. |
| `StackView.update_view` | **O(n)** | Recorre cada elemento de la pila para crear sus componentes visuales. |
| `PriorityQueueView.__init__` | **O(n)** | Actualiza inicialmente la vista completa de la cola. |
| `PriorityQueueView.get_color_by_priority` | **O(1)** | Solo compara rangos de prioridad. |
| `PriorityQueueView.update_view` | **O(n)** | Recorre cada pedido y crea su tarjeta. |
| `CircularRouteView.__init__` | **O(n)** | Construye inicialmente la representación de todos los almacenes. |
| `CircularRouteView.update_view` | **O(n)** | Recorre circularmente la ruta completa. |
| `MetricsPanelView.__init__` | **O(1)** | Crea controles y una tabla de tamaño fijo. |
| `MetricsPanelView.count_total_nodes` | **O(n)** | Cuenta almacenes, pedidos, vehículos y paquetes de todas las cargas. |
| `MetricsPanelView.update_view` | **O(n)** | Cuenta todos los nodos y actualiza métricas y controles. |
| `refresh_views` | **O(n)** | Actualiza cola, ruta, métricas y recorre la flota completa. |

Los manejadores de interfaz de `desktop_view.py` (`on_add_order`,
`on_add_vehicle`, `on_add_warehouse`, `on_advance_route`, `on_dispatch`,
`on_undo` y `on_redo`) tienen el costo del método del controlador que invocan
y luego ejecutan `refresh_views`, por lo que su costo práctico es lineal,
O(n). `on_run_demo` ejecuta varias operaciones una tras otra, así que su
complejidad depende de la cantidad de datos introducidos y despachados.

---


### Diagrama de clases

```mermaid
classDiagram
    class Node {
        +data
        +next
        +prev
    }

    class DoublyLinkedList {
        +head
        +tail
        +append(data) O(1)
        +prepend(data) O(1)
        +remove(data) O(n)
        +search(data) O(n)
    }

    class CircularDoublyLinkedList {
        +head
        +tail
        +append(data) O(1)
    }

    class Stack {
        +top
        +push(data) O(1)
        +pop() O(1)
        +is_empty() O(1)
    }

    class UndoRedoManager {
        +undo_stack
        +redo_stack
        +record_action(action) O(1)
        +undo() O(1)
        +redo() O(1)
    }

    class CircularQueue {
        +tail
        +enqueue(data) O(1)
        +dequeue() O(1)
    }

    class PriorityQueue {
        +head
        +enqueue(data, priority) O(n)
        +dequeue() O(1)
    }

    class Package {
        +tracking_id
        +priority
        +get_weight() O(1)
    }

    class Vehicle {
        +plate_number
        +cargo
        +max_capacity
        +current_load_weight() O(n)
    }

    class Warehouse {
        +name
        +inventory
    }

    class LogisticEngine {
        +warehouses
        +pending_orders
        +vehicle_fleet
        +action_manager
        +add_warehouse(name) O(1)
        +register_vehicle(plate) O(1)
        +receive_order(id, priority) O(n)
        +dispatch_next_order() O(n)
    }

    class AppController {
        +engine
        +add_warehouse(name) O(1)
        +has_dispatched_vehicles() O(n)
        +advance_route() O(n)
        +add_vehicle(plate) O(1)
        +add_order(id, priority) O(n)
        +dispatch_order() O(n)
        +undo_action() O(n)
        +redo_action() O(n)
    }

    DoublyLinkedList "1" *-- "0..*" Node
    CircularDoublyLinkedList "1" *-- "0..*" Node
    CircularQueue "1" *-- "0..*" Node
    PriorityQueue "1" *-- "0..*" Node
    Stack "1" *-- "0..*" Node
    UndoRedoManager "1" *-- "2" Stack
    Vehicle "1" *-- "1" Stack
    Vehicle "1" o-- "0..*" Package
    Warehouse "1" *-- "1" DoublyLinkedList
    LogisticEngine "1" *-- "1" DoublyLinkedList
    LogisticEngine "1" *-- "1" CircularQueue
    LogisticEngine "1" *-- "1" PriorityQueue
    LogisticEngine "1" *-- "1" UndoRedoManager
    LogisticEngine "1" o-- "0..*" Warehouse
    LogisticEngine "1" o-- "0..*" Package
    LogisticEngine "1" o-- "0..*" Vehicle
    AppController "1" *-- "1" LogisticEngine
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
