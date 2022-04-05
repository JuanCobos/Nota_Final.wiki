### Generar una nota final.
## Identificación

| Campo| Información|
| -----| ---- |
| Nombre | Generar Nota Final |
| Descripción | Generar una nota final con 4 notas (primera: 25%, la segunda: 35%,la tercera: 15% y la cuarta: 25%)  y los datos del estudiante (código y nombre). |
| Datos entrada| Código del estudiante, nombre del estudiante y las 4 notas (Obligatorio). |
| Datos salida| Nota final![](assets/Nota_Final.png) |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Nota_Final](https://user-images.githubusercontent.com/99378761/160440357-ede4024c-191f-4c0a-bcd6-8018c291cdf6.png)
| Autor | Cobos - 29/03/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Generar nota"| 3. Validar que los datos no estén vacíos  |
| | 4. Generar el mensaje de la nota final. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de generar nota final|
