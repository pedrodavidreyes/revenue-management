# Revenue Management

Repositorio de proyectos, herramientas y ejercicios prácticos de **Revenue Management hotelero**, enfocado en análisis de datos, optimización de ingresos y toma de decisiones comerciales.

## Proyectos

### 01. Hotel Group Displacement Analyzer

Herramienta interactiva para evaluar la conveniencia de aceptar reservaciones de grupos frente a la demanda futura de habitaciones individuales.

![Analizador de desplazamiento hotelero](./Analizador%20de%20desplazamiento%20hotelero.png)

#### Funcionalidades

- Estimación rápida y análisis diario de hasta 60 noches.
- Evaluación de inventario, ocupación pronosticada, ADR y demanda de grupos.
- Cálculo de habitaciones-noche e ingresos desplazados.
- Determinación de la tarifa de indiferencia (break-even) y del cobro mínimo total.
- Comparación del impacto esperado en ingresos.
- Guía educativa integrada, ejemplo práctico e impresión o guardado en PDF.

#### Ejemplo práctico

Para un hotel de 150 habitaciones, con 110 vendidas por noche, ocupación final pronosticada del 98% sin el grupo y ADR esperado de USD 180, se evalúa una solicitud de 30 habitaciones por noche durante dos noches a USD 140.

| Indicador | Resultado |
|---|---:|
| Habitaciones-noche desplazadas | 54 |
| Ingreso desplazado | USD 9,720 |
| Ingreso del grupo | USD 8,400 |
| Tarifa de indiferencia | USD 162 |
| Impacto estimado en ingresos | −USD 1,320 |

Bajo estos supuestos, conviene renegociar la tarifa para preservar los ingresos esperados por habitaciones.

#### Cómo utilizar la aplicación

1. Accede al [archivo HTML](./hotel_group_displacement_analyzer.html) y descárgalo mediante la opción de descarga de GitHub.
2. Abre el archivo en tu navegador.
3. Introduce los datos del hotel y de la solicitud de grupo.
4. Consulta los resultados y la guía integrada.

**Tecnologías:** HTML5, CSS y JavaScript. Los cálculos se realizan localmente en el navegador, sin instalación ni servidor.

**Alcance:** el modelo estima ingresos por habitaciones, no utilidad neta. No incorpora costos variables, comisiones, cancelaciones, ingresos complementarios ni incertidumbre del pronóstico. Su propósito es educativo y de apoyo a la toma de decisiones.

## Sobre el repositorio

Se incorporarán progresivamente nuevos proyectos de análisis de demanda, estrategias tarifarias, indicadores hoteleros y Business Intelligence.

## Autor

**Pedro David Reyes** — Hotelería, Revenue Management y Data Analytics.

[Portafolio profesional](https://pedrodavidreyes.github.io/) | [GitHub](https://github.com/pedrodavidreyes)

## Licencia

[MIT License](./LICENSE).
