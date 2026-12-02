# Evidencias del sistema: versión final

Equipo 3: Guillermo Mora, José Montesino y Pablo Pinto.

La versión final de Buk Learning, recorrida el 01-12-2026 en el servidor publicado en AWS con los datos iniciales
(dos empresas con una póliza cada una), en el orden de la presentación final: un caso por objetivo específico. Las
capturas se tomaron de forma automática mientras se recorrían los casos, y `resultado_casos_servidor.txt` resume lo
que mostró cada pantalla.

El código está en github.com/AleisGit/buk-learning (privado, commit `c825aca`). La arquitectura está en
`Evidencias_Documentacion/Arquitectura_4+1_BukLearning_Equipo3.pdf`.

## Los cinco casos

| Caso | Objetivo específico | Capturas |
|---|---|---|
| 1. Cargar | OE1: reunir pólizas, primas y siniestros en un Excel que se revisa antes de guardar | 02 y 03 |
| 2. Avisar | OE2: detectar las pólizas que suben sobre el 50 % y avisarle a la empresa a tiempo | 04 a 07 |
| 3. Simular | OE3: probar cuánto bajar los siniestros para llegar a la renovación bajo el 75 % | 08 y 09 |
| 4. Actuar | OE4: convertir la meta en tareas con responsable y fecha, que Buk y la empresa ven igual | 10 a 14 |
| 5. Renovar | OE5: registrar cómo terminó cada renovación y medir cuánta comisión se conservó | 15 a 19 |

## Archivos

| Archivo | Qué muestra |
|---|---|
| `01_empresas_iniciales.png` | Soporte: las dos empresas de los datos iniciales. |
| `02_caso1_carga_revisada.png` | La carga del Excel revisada, sin guardar: qué se va a crear y cómo cambia la cartera (de 70,0 % a 80,0 %). |
| `03_caso1_resumen_paula.png` | Paula, administradora de la empresa nueva, entra con su cuenta y ve solo Constructora Pacífico. |
| `04_caso2_alertas.png` | Alertas: las pólizas que suben, hoy y al renovar, listas para avisar. |
| `05_caso2_aviso.png` | El aviso a María, ya escrito con las cifras de POL-1001. |
| `06_caso2_resumen_maria.png` | El resumen de María, administradora de Transportes Andes SpA. |
| `07_caso2_campana_maria.png` | La campana de María con el aviso sin leer. |
| `08_caso3_simulador_inicial.png` | Simulador de POL-1001: si no hacen nada, 76 % al renovar. |
| `09_caso3_simulador_10.png` | Con 10 % menos de siniestros, POL-1001 llegaría con 68,4 %. |
| `10_caso4_plan_con_meta.png` | El plan de acción con su meta, antes de las tareas. |
| `11_caso4_plan_tareas.png` | El plan con tres tareas, cada una con responsable y fecha. |
| `12_caso4_campana_diego.png` | Diego, asistente de la empresa, recibe el aviso de su tarea. |
| `13_caso4_tarea_hecha.png` | Diego marca su tarea como hecha; no puede agregar tareas. |
| `14_caso4_planes_soporte.png` | Soporte ve el avance del plan: 1 de 3. |
| `15_caso5_registrar_renovacion.png` | Soporte registra la renovación: renovada sin alza. |
| `16_caso5_plan_cerrado.png` | El plan queda cerrado. |
| `17_caso5_renovaciones.png` | Renovaciones: 100 % renovadas y $1,3 MM de comisión conservada al año. |
| `18_caso5_campana_maria.png` | María recibe el resultado de la renovación. |
| `19_caso5_plan_maria.png` | El plan cerrado, visto por María. |
| `20_hoja_resumen_casos.png` | Todas las capturas anteriores en una sola imagen. |
| `Ejemplo_Carga_BukLearning.xlsx` | El Excel de ejemplo que se carga en el caso 1; la aplicación lo entrega en Cargar datos, «Ejemplo lleno». |
| `resultado_casos_servidor.txt` | Lo que mostró cada pantalla en el recorrido de los 5 casos. |
| `resultado_pruebas_api.txt` | Las 129 pruebas de la API, aprobadas el 02-12-2026. |

Las 15 pruebas de punta a punta (Playwright) están en `frontend/e2e` del repositorio de la aplicación y pasaron en
su última corrida, el 01-12-2026.
