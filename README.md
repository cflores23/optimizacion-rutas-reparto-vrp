# 🚚 Rutas de reparto con algoritmos evolutivos: cuánto se pierde ruteando a mano

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ooi01bkToakAiBcHIZi1VHt1FBay_CBF#scrollTo=4761b332)

> **Resumen:** caso de estudio de optimización de rutas de reparto (VRP, *Vehicle Routing Problem*) sobre la red vial real de Xalapa, Veracruz. Compara 7 métodos, desde un despacho simple por zonas hasta búsqueda tabú y Google OR-Tools, y reporta kilómetros, vehículos, costo mensual y tiempo de cómputo. Resultado: hasta 27 % menos km que un despacho simple por zonas y alrededor de 7 % menos que una heurística sólida; en pesos, cerca de 8 % menos que el despacho simple, con supuestos de costos declarados. Disponible para proyectos remotos similares.

![Rutas optimizadas sobre la red vial de Xalapa](assets/mapa_rutas_xalapa.png)

## Resultados en breve

Sobre una red vial real (OpenStreetMap), con 20 paradas de entrega y un depósito:

- **27 % menos kilómetros** que un despacho simple por zonas (74.4 → 54.1 km al día) con Google OR-Tools. La búsqueda tabú logra casi lo mismo (54.4 km) en medio segundo.
- **Cerca de 7 % menos kilómetros** que la mejor heurística simple (vecino más cercano + reparto óptimo + 2-opt, 58.2 km). Esta es la comparación justa, porque ya es un método bueno y barato.
- **Cerca de 8 % menos costo operativo mensual** que el despacho simple por zonas (unos 3,000 MXN al mes en el modelo de costos de abajo). Frente a la mejor heurística simple, la ganancia en pesos es de solo 2 % aproximadamente: con tan pocas paradas, el costo lo dominan el costo fijo del vehículo y el tiempo en cada parada.

Cuánto ahorra un negocio depende de cómo reparte hoy. Las cifras son de una sola instancia y con supuestos declarados; no son una promesa para un cliente real.

## El problema

Un negocio con reparto propio (abarrotes, farmacia, agua, comida, paquetería) suele armar sus rutas a ojo o parada por parada en una aplicación de mapas. Cada kilómetro de más es combustible, horas de conductor y entregas tardías. La pregunta de este proyecto: **¿cuánto ahorra realmente un método de ruteo mejor, y cuál conviene usar?**

## Datos y supuestos

| Elemento | Detalle |
| :--- | :--- |
| Ubicaciones | 1 depósito + 20 paradas en ubicaciones aproximadas de Xalapa, Veracruz (los nombres son etiquetas indicativas) |
| Demanda | Simulada: de 1 a 3 paquetes por parada, 37 en total |
| Flota | Vehículos idénticos con capacidad de 10 paquetes, así que se necesitan al menos 4 |
| Distancias | Rutas más cortas por calle sobre la red vial de OpenStreetMap para conducción (OSMnx, radio de 5 km alrededor del centro). La matriz es asimétrica por las calles de un solo sentido: hasta 1.04 km de diferencia entre ir de A a B y de B a A |
| Costos | Supuestos, no datos medidos: 250 MXN/día fijos por vehículo, combustible a 9 km/l y 24 MXN/l, conductor a 90 MXN/h, velocidad promedio de 25 km/h, 4 min por parada, 24 días laborables al mes |

Las entregas, la demanda y los costos son simulados o supuestos. La red de calles es real.

## Métodos comparados

1. **Barrido por zonas (línea base).** Las paradas se ordenan por ángulo alrededor del depósito y se cortan en rutas según la capacidad. Simula un despacho simple por sectores.
2. **Zonas + reparto óptimo + 2-opt.** El mismo orden, con las rutas cortadas de forma óptima y luego mejoradas.
3. **Vecino más cercano + 2-opt.** Una heurística clásica y rápida.
4. **Vecino más cercano + reparto óptimo + 2-opt.** La heurística simple más fuerte; se usa como línea base justa.
5. **Algoritmo evolutivo** (algoritmo genético con reparto óptimo estilo Prins y búsqueda local 2-opt), ejecutado con 10 semillas.
6. **Búsqueda tabú** sobre el orden de visita, con reparto óptimo.
7. **Google OR-Tools**, el solucionador de ruteo de referencia en la industria, con búsqueda local guiada y un límite de 5 segundos.

Todos los métodos se verifican automáticamente: cada parada se visita exactamente una vez y ningún vehículo excede su capacidad. El paso 2-opt se escribió para distancias asimétricas, porque la versión estándar supone distancias simétricas y puede ciclarse sin fin sobre una red con calles de un solo sentido.

## Resultados sobre la red vial real

| Método | Vehículos | km/día | Costo mensual (MXN) | Tiempo de cómputo |
| :--- | :---: | :---: | :---: | :---: |
| 1. Barrido por zonas (línea base) | 4 | 74.36 | 38,064 | < 0.01 s |
| 2. Zonas + reparto óptimo + 2-opt | 5 | 64.15 | 42,528 | < 0.01 s |
| 3. Vecino más cercano + 2-opt | 4 | 61.87 | 36,185 | < 0.01 s |
| 4. Vecino más cercano + reparto óptimo + 2-opt | 4 | 58.23 | 35,639 | < 0.01 s |
| 5. Evolutivo (10 semillas) | 4.2 en promedio | 54.68 en promedio (54.06 a 56.13) | 34,933 | 1.23 s |
| 6. Búsqueda tabú | 4 | 54.43 | 35,066 | 0.52 s |
| 7. OR-Tools (límite de 5 s) | 4 | **54.06** | **35,011** | 5.00 s |

| Método | km ahorrados vs. barrido por zonas | km ahorrados vs. mejor heurística simple (fila 4) | Costo mensual ahorrado vs. barrido por zonas |
| :--- | :---: | :---: | :---: |
| Búsqueda tabú | 26.8 % | 6.5 % | 7.9 % |
| OR-Tools | 27.3 % | 7.2 % | 8.0 % |

Qué muestra la tabla:

- **Una buena heurística ya captura la mayor parte del ahorro.** Las filas 3 y 4 casi no cuestan cómputo y recortan entre 17 % y 22 % de los kilómetros frente al barrido por zonas.
- **Las metaheurísticas suman unos puntos más.** La búsqueda tabú y OR-Tools quedan a 0.4 km (0.7 %) una de otra.
- **Menos kilómetros no siempre es más barato.** La fila 2 recorre menos kilómetros que la línea base, pero necesita un quinto vehículo, así que su costo mensual es mayor. Por eso la comparación incluye vehículos y costo, no solo distancia.

## Prueba de robustez: 10 ciudades sintéticas

Un resultado en una sola ciudad puede ser suerte. El cuaderno repite la comparación en 10 ciudades aleatorias de cuadrícula de 40×40 con 30 paradas cada una, y reporta el promedio y el rango de kilómetros ahorrados frente al barrido por zonas:

| Método | Promedio | Mínimo | Máximo |
| :--- | :---: | :---: | :---: |
| Vecino más cercano + 2-opt | 4.5 % | -4.1 % | 13.3 % |
| Zonas + reparto óptimo + 2-opt | 12.6 % | 7.2 % | 22.1 % |
| Algoritmo evolutivo | 16.9 % | 8.9 % | 29.1 % |

En promedio, el algoritmo evolutivo suma 4.3 puntos porcentuales sobre el mejor método sin evolución. En la primera ciudad sintética el ahorro fue de 26.2 %, pero la cifra confiable es el promedio de las 10 ciudades. En esa primera ciudad el modelo dio 11,448 MXN al mes para el despacho por zonas contra 9,576 MXN al mes para la solución evolutiva.

## Limitaciones

- Las paradas y la demanda son simuladas y los costos son supuestos. Sustitúyelos por datos reales antes de sacar conclusiones para un negocio.
- La distancia no es tiempo de viaje. No hay ventanas de entrega, ni tráfico, ni tiempos de servicio distintos por cliente.
- Es una sola instancia sobre la red real, con 20 paradas. Las filas de búsqueda tabú y OR-Tools son corridas únicas.
- Solo vehículos idénticos: no hay flotas mixtas, varios depósitos ni turnos de conductores.
- El ahorro depende de la línea base. Frente a un simple orden de llegada, las cifras se ven mucho mayores; por eso este proyecto compara contra un despacho por zonas y contra una heurística sólida.

## Cómo reproducirlo

1. Haz clic en el botón **Open in Colab**.
2. Ejecuta todas las celdas. El cuaderno descarga la red de calles de OpenStreetMap (requiere internet), construye la matriz de distancias, corre todos los métodos y guarda `vrp_benchmark_xalapa.csv`.
3. Para usar tus propias paradas, prepara un CSV con las columnas `id, lat, lon, demanda`, donde la primera fila es el depósito.

Dependencias: `osmnx`, `networkx`, `numpy`, `pandas`, `matplotlib`, `folium`, `shapely`, `ortools`.

## Contenido del repositorio

- `caso_rutas_reparto.ipynb`: el caso de estudio completo, ejecutado y con sus salidas.
- `mis_paradas_reales.csv`: los 21 puntos (depósito + 20 paradas) con su demanda.
- `vrp_benchmark_xalapa.csv`: la tabla comparativa que genera el cuaderno.
- `assets/`: mapa de las rutas optimizadas.

## Trabaja conmigo

Construyo herramientas de planeación de rutas y reparto para negocios con flotilla propia o repartidores. Trabajo de forma remota y por contrato.

- **Piloto de optimización de rutas.** Mándame unas 20 de tus paradas reales (o una hoja de cálculo con direcciones) y tus costos de combustible y conductor. Te devuelvo las rutas optimizadas, un mapa y una comparación contra cómo planeas hoy, con los supuestos por escrito.
- **Herramienta de planeación de reparto.** Una aplicación web, API o tablero que recibe tus pedidos y genera las rutas del día, construida de principio a fin.
- **Extensiones.** Ventanas de entrega, flotas mixtas, varios depósitos, tiempos de viaje a partir de datos de tráfico e integración con tus sistemas actuales.

Clientes típicos: reparto local, farmacias, distribuidores, reparto de comida y agua, y operaciones de paquetería y mensajería.

**Sobre mí.** Camilo Flores. Maestro en Computación Aplicada (Inteligencia Artificial y Ciencia de Datos) y candidato a Doctor en Ciencias del Software. Combino optimización e IA eficiente con ingeniería fullstack.

- LinkedIn: https://www.linkedin.com/in/camilo-flores-rodriguez/
- GitHub: https://github.com/cflores23

*Palabras clave: optimización de rutas, problema de ruteo de vehículos (VRP, vehicle routing problem), reparto de última milla (last-mile delivery), logística, OR-Tools, OpenStreetMap, OSMnx, búsqueda tabú, algoritmo genético, investigación de operaciones, Python, freelance, trabajo remoto.*

## Licencia

MIT
