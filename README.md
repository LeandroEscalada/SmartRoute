# SmartRoute IA

Sistema inteligente de planificación de rutas de distribución urbana mediante
algoritmos de búsqueda informada y desinformada, sobre una representación en
grafo de una red vial real de OpenStreetMap.

## Descripción

El sistema permite planificar recorridos de entrega sobre la red vial de una
ciudad, comparar el comportamiento de cinco algoritmos de búsqueda bajo las
mismas condiciones y replanificar rutas ante bloqueos simulados de calles.

Se organiza en dos módulos:

1. **Planificación y simulación inteligente**: depósito, múltiples entregas,
   orden automático de visitas y cálculo de caminos con A\*, seguido del
   desplazamiento del vehículo, el bloqueo de calles y el recálculo de la ruta
   desde la posición actual. Termina con los resultados: el plan comparado con
   lo recorrido.
2. **Comparador de algoritmos**: ejecución de los cinco algoritmos entre un
   origen y un destino sobre la red vial real (o sobre un tramo del recorrido
   planificado), con tabla, árbol de búsqueda de cada algoritmo, gráficos y
   mapa comparativo.

## Objetivo académico

Trabajo integrador de la materia **Inteligencia Artificial y Sistemas
Expertos** (4.º año, Licenciatura en Sistemas de Información).

El objetivo es demostrar la aplicación práctica de los algoritmos de búsqueda
estudiados, comprender su funcionamiento interno y evaluar experimentalmente su
rendimiento. La inteligencia artificial del proyecto se fundamenta en los
algoritmos de búsqueda y en el comportamiento de un **agente inteligente basado
en objetivos**; no se utilizan modelos de lenguaje, redes neuronales ni
aprendizaje automático.

No se busca desarrollar un sistema logístico comercial.

### Algoritmos implementados

Los cinco algoritmos están implementados **manualmente**, sin utilizar las
funciones de búsqueda de NetworkX:

| Algoritmo | Tipo | Estructura | Función de evaluación | Óptimo |
| --- | --- | --- | --- | --- |
| BFS | No informada | Cola FIFO | profundidad | Sí en número de saltos |
| DFS | No informada | Pila LIFO | profundidad | No |
| Dijkstra | No informada | Cola de prioridad | `f(n) = g(n)` | Sí en distancia |
| Búsqueda voraz | Informada | Cola de prioridad | `f(n) = h(n)` | No |
| A\* | Informada | Cola de prioridad | `f(n) = g(n) + h(n)` | Sí con h admisible |

Donde `g(n)` es el costo real acumulado desde el origen y `h(n)` el costo
estimado hasta el destino.

NetworkX y OSMnx se usan como estructura de datos y para preparar el grafo.
Las funciones de búsqueda de NetworkX aparecen solo en las pruebas
automatizadas, como referencia independiente para verificar nuestros
resultados.

## Tecnologías

| Tecnología | Versión | Uso |
| --- | --- | --- |
| Python | 3.13.7 | Lenguaje principal |
| NetworkX | 3.4.2 | Representación y manipulación de grafos |
| OSMnx | 2.2.0 | Obtención de redes viales de OpenStreetMap |
| Streamlit | 1.68.0 | Interfaz web |
| Folium | 1.0.0 | Visualización de mapas |
| Streamlit-Folium | 0.28.1 | Mapas interactivos dentro de Streamlit |
| Pandas | 3.1.2 | Presentación de resultados |
| Plotly | 7.2.0 | Gráficos comparativos |
| Pytest | 8.3.4 | Pruebas automatizadas |

Las versiones están fijadas en `requirements.txt` tras verificar su
instalación conjunta en Windows.

## Estructura de directorios

```
SmartRoute-IA/
├── app.py                  # Punto de entrada Streamlit
├── pytest.ini              # Configuración de pruebas y marcadores
├── requirements.txt        # Dependencias de ejecución
├── requirements-dev.txt    # Dependencias de desarrollo
├── README.md
├── .gitignore
│
├── algoritmos/             # NÚCLEO DE IA: algoritmos de búsqueda
│   ├── bfs.py              #   búsqueda en amplitud
│   ├── dfs.py              #   búsqueda en profundidad
│   ├── dijkstra.py         #   costo uniforme
│   ├── greedy.py           #   búsqueda voraz
│   ├── astar.py            #   A* (algoritmo principal)
│   ├── heuristics.py       #   h(n): nula, euclidiana, Haversine, tabulada
│   └── common.py           #   validaciones, sucesores, métricas, tiempo
│
├── core/                   # LÓGICA DE APLICACIÓN
│   ├── graph_manager.py    #   redes viales: descarga, caché, nodo cercano
│   ├── metrics.py          #   medición y comparación de algoritmos
│   ├── search_tree.py      #   árbol de búsqueda: niveles, costos y posiciones
│   ├── planner.py          #   orden de entregas: vecino más cercano
│   ├── agent.py            #   agente basado en objetivos
│   └── simulator.py        #   simulación, cortes y replanificación
│
├── models/                 # MODELOS DE DATOS
│   ├── search_result.py    #   SearchResult
│   └── delivery.py         #   Delivery, RouteLeg, RoutePlan
│
├── views/                  # PRESENTACIÓN
│   ├── shared.py           #   zona global, mensajes, formatos, estilos y confirmación
│   ├── session_state.py    #   estado de sesión: fases, invalidación, avisos, encuadre
│   ├── selection.py        #   escenario: depósito, entregas e identidades (A, B, C…)
│   ├── map_components.py   #   mapa único: colores, marcadores, leyenda, encuadre
│   ├── zone_preview.py     #   vista previa de la zona y elección del centro con un clic
│   ├── operation.py        #   módulo principal y Estado 1 (escenario)
│   ├── planning.py         #     Estado 2: recorrido planificado
│   ├── simulation.py       #     Estado 3: simulación y cortes de calle
│   ├── results.py          #     Estado 4: resultados
│   ├── comparison.py       #   comparador de algoritmos
│   └── search_trees.py     #     dibujo de los árboles de búsqueda
│
├── .streamlit/config.toml  # Color principal en los temas claro y oscuro
├── data/maps/              # Caché de grafos (.graphml) y de respuestas OSM
├── tests/                  # Pruebas automatizadas
├── examples/
│   ├── demo_search.py      # Demostración por consola, sin interfaz
│   └── measure_planner.py  # Medición del planificador contra el óptimo
└── docs/
    └── architecture.md
```

## Instalación

Requisitos: Python 3.11 o superior (desarrollado con 3.13.7) y Git.

Desde la raíz del proyecto, en PowerShell (Windows):

```powershell
py -m venv .venv
```

```powershell
.\.venv\Scripts\Activate.ps1
```

```powershell
python -m pip install --upgrade pip
```

```powershell
pip install -r requirements-dev.txt
```

Si PowerShell impide ejecutar el script de activación, habilitar la política de
ejecución para el usuario actual:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

> La instalación de OSMnx arrastra GeoPandas, Shapely, PyProj y pyogrio. Si
> falla, conviene instalarlo solo (`pip install osmnx`) para aislar el error
> antes de continuar.

## Ejecutar la aplicación web

```powershell
streamlit run app.py
```

Se abre en `http://localhost:8501`. La zona de trabajo se elige una sola vez
en la barra lateral y vale para los dos módulos. Las zonas predefinidas son
Apóstoles (la que aparece al abrir) y Posadas, Misiones; el Obelisco, Buenos
Aires, y el centro de Córdoba. Con la opción **Personalizada**, un clic sobre el
mapa completa la latitud y la longitud del centro. Al elegir una zona, el mapa
se traslada a ella. La zona es un cuadrado (el radio es la distancia del centro
a cada lado): los mapas muestran su límite y no admiten puntos fuera de él.

Si la zona no está descargada, se muestra su área sobre el mapa y la
aplicación pide confirmación: **la primera descarga tarda varios minutos**
(209 s medidos en el Obelisco) y durante ese tiempo la página no
responde; después se lee de la caché local en milisegundos. Cambiar de zona
con trabajo en curso también pide confirmación.
