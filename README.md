# 🚚 Rutas de reparto con algoritmos evolutivos: cuánto se pierde ruteando a mano

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)]([https://colab.research.google.com/drive/1ooi01bkToakAiBcHIZi1VHt1FBay_CBF](https://colab.research.google.com/drive/1ooi01bkToakAiBcHIZi1VHt1FBay_CBF#scrollTo=4761b332))

Caso de estudio **reproducible** para medir cuántos kilómetros, horas y pesos se pierden cuando un negocio con reparto propio arma sus rutas a ojo, y cuánto se recupera con optimización.

> ⟦COMPLETAR: una frase con tu resultado real. Ejemplo: «Con ⟦N⟧ paradas en ⟦CIUDAD⟧, el algoritmo evolutivo redujo ⟦X⟧ % los km frente a agrupar por zonas.»⟧

---

## Resumen

| | |
|---|---|
| **Problema** | Un negocio con reparto propio (abarrotes, farmacia, agua, comida, paquetería local) arma sus rutas a ojo. Cada kilómetro de más es combustible, horas de conductor y entregas tardías. |
| **Qué hice** | Compré cinco formas de rutear: orden de llegada, agrupar por zonas, vecino más cercano + 2-opt, zonas + reparto óptimo + 2-opt, y un algoritmo evolutivo (genético con reparto óptimo y mejora 2-opt). |
| **Qué encontré** | Ver la sección **Resultados**. Resumen honesto: la mayor parte del ahorro viene de agrupar y repartir bien; la evolución aporta un extra menor pero consistente. |
| **Qué falta** | Tráfico, ventanas de entrega y calles reales con sentidos y giros prohibidos. Ver **Limitaciones**. |

### English summary

This is a reproducible case study on delivery-route optimization. It compares manual-style routing, simple heuristics and an evolutionary algorithm (genetic algorithm with optimal route splitting and 2-opt local search). Results are reported against a realistic baseline (grouping stops by zone), not only against random order. Costs are example assumptions, and all limitations are listed below. I am available for remote projects: send me an anonymized list of stops and I will run a test with your data.

---

## Resultados

### 1) Caso con coordenadas reales: ⟦CIUDAD⟧

⟦COMPLETAR con la salida de tu cuaderno. No escribas cifras que no aparezcan ahí.⟧

| Método | Vehículos | Km | Ahorro de km vs. zonas |
|---|---|---|---|
| 1. Orden de llegada | ⟦⟧ | ⟦⟧ | ⟦⟧ |
| 2. Agrupar por zonas (despachador) | ⟦⟧ | ⟦⟧ | — |
| 3. Vecino más cercano + 2-opt | ⟦⟧ | ⟦⟧ | ⟦⟧ |
| 4. Zonas + reparto óptimo + 2-opt (sin evolución) | ⟦⟧ | ⟦⟧ | ⟦⟧ |
| 5. Algoritmo evolutivo (genético + 2-opt) | ⟦⟧ | ⟦⟧ | ⟦⟧ |

- Paradas: ⟦N⟧ · Capacidad por vehículo: ⟦⟧ · Fuente de las coordenadas: ⟦fuente y licencia⟧
- Distancias: ⟦por calle (grafo) o Haversine × factor de calle; indica cuál⟧
- Ahorro estimado en pesos al mes: ⟦⟧ (**con costos supuestos**; ver más abajo).

### 2) Robustez: 10 escenarios sintéticos

Para no quedarme con el mejor caso, repetí el experimento en 10 ciudades sintéticas (semillas 100–109, 30 paradas, capacidad 12, algoritmo con 100 generaciones y población de 40):

| Método | Ahorro medio de km vs. agrupar por zonas | Rango |
|---|---|---|
| Zonas + reparto óptimo + 2-opt (sin evolución) | 12.6 % | ⟦⟧ |
| Algoritmo evolutivo | **16.9 %** | de 8.9 % a 29.1 % |

La evolución agrega unos **4.3 puntos porcentuales** sobre la mejor heurística sin evolución. ⟦Verifica que estas cifras coincidan con la salida de tu versión del cuaderno; si cambiaste parámetros, actualízalas.⟧

> **Lectura honesta:** comparar contra «orden de llegada» exagera el ahorro. La comparación justa es contra un despachador que agrupa por zonas, y contra heurísticas inteligentes que no usan evolución.

---

## Cómo funciona

1. **Datos:** coordenadas de las paradas y del depósito, y demanda de cada una.
2. **Distancias:** ⟦matriz por calle con búsqueda en grafo, o Haversine × factor de calle⟧. Las rutas se dibujan con **A\***.
3. **Referencias de comparación:** orden de llegada, agrupar por zonas, vecino más cercano + 2-opt y zonas + reparto óptimo + 2-opt.
4. **Algoritmo evolutivo:** algoritmo genético (cruce por orden, mutación, elitismo) arrancado con buenas soluciones; cada recorrido se convierte en rutas con el **reparto óptimo de Prins (Split)**, que respeta la capacidad; mejora 2-opt dentro de cada ruta.
5. **Validación automática:** cada solución debe visitar todas las paradas una vez y respetar la capacidad; A\* se verifica contra una búsqueda en anchura.
6. **Informe:** km, horas y costo estimado, con mapa de rutas.

## Cómo reproducirlo

- **En Colab:** abre el cuaderno con el botón de arriba y ejecuta todo.
- **En local:** Python 3.10+ y las librerías de `requirements.txt` ⟦ajusta la lista⟧.
- Semillas fijas para que cualquiera obtenga los mismos resultados.

## Usa tus propios datos

Prepara un CSV con las columnas `id, lat, lon, demanda`. **La primera fila es el depósito** (demanda 0). Cambia `CAPACIDAD` y los supuestos económicos (combustible, conductor) en la celda de parámetros, y ejecuta.

---

## Limitaciones (léelas antes de citar un número)

- ⟦Si usas coordenadas reales: la distancia por calle puede ser una aproximación; no se modelan sentidos, giros prohibidos, pendientes ni tráfico.⟧
- La distancia no es el tiempo: **no se modelan ventanas de entrega** ni tiempos de servicio distintos por cliente. Las herramientas comerciales sí lo hacen.
- El reparto por capacidad es sencillo comparado con métodos para flotas grandes.
- Los **costos son supuestos de ejemplo** (combustible, conductor, rendimiento). Para un cliente real hay que usar sus datos.
- Los 10 escenarios sintéticos usan calles cerradas al azar sobre una cuadrícula; no representan una ciudad real.
- Este trabajo **no demuestra resultados con clientes reales**; muestra el método y su medición.

## Datos y licencias

- ⟦Fuente de las coordenadas y atribución. Si usas OpenStreetMap: «© OpenStreetMap contributors», licencia ODbL.⟧
- No se incluyen datos personales ni direcciones de personas reales.

## Referencias

- Prins, C. (2004). *A simple and effective evolutionary algorithm for the vehicle routing problem.* Computers & Operations Research.
- Hart, P. E., Nilsson, N. J., & Raphael, B. (1968). *A formal basis for the heuristic determination of minimum cost paths.* IEEE Transactions on Systems Science and Cybernetics.

---

## 🤝 Trabajemos juntos (proyectos remotos)

**Prueba de ruteo con tus paradas.** Si tu negocio tiene reparto propio y hoy arma las rutas a mano, puedo probar este método con tus datos.

- **Qué necesito:** un CSV anonimizado con `id, lat, lon, demanda`, la capacidad de tus vehículos y tus costos de combustible y conductor.
- **Qué recibes:** un informe corto con los km y las horas actuales frente a los optimizados, el mapa de rutas, el ahorro estimado **con sus supuestos** y las limitaciones.
- **Plazo:** ⟦ej. 5 días hábiles⟧ · **Modalidad:** remoto · **Idioma:** español ⟦e inglés técnico básico⟧.
- **Zona horaria:** ⟦ej. México, UTC−6⟧.

También trabajo en optimización con computación evolutiva, visión artificial y análisis de datos.

**Contacto**
- LinkedIn: https://www.linkedin.com/in/camilo-flores-rodriguez
- GitHub: https://github.com/cflores23
- Correo: ⟦tu correo⟧

## Estructura del repositorio

```
├── README.md
├── ⟦caso_rutas_reparto.ipynb⟧
├── ⟦datos/ejemplo_paradas.csv⟧
├── ⟦requirements.txt⟧
└── ⟦LICENSE⟧
```

## Licencia

⟦Elige una (por ejemplo MIT) y agrega el archivo LICENSE.⟧

