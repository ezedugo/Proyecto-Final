# Proyecto final: Bank Marketing

## Pregunta
¿Qué tipo de clientes y qué forma de contactarlos se asocian con más ventas?

## Dataset
Moro, S., Rita, P. y Cortez, P. (2014). Bank Marketing. UCI Machine Learning Repository.
https://doi.org/10.24432/C5K306. Licencia CC BY 4.0.

## Cómo correr el notebook
1. Instalar las librerías: `pip install pandas matplotlib seaborn ipykernel`
2. Abrir `notebook.ipynb` y ejecutar todas las celdas.

## Dataset
- **Qué representa:** campañas de marketing telefónico de un banco de Portugal para vender plazos fijos. Cada fila es un cliente, con sus datos y su último llamado.
- **Período:** mayo de 2008 a noviembre de 2010.
- **Registros:** 45.211 clientes y 17 columnas (43.193 después de la limpieza).
- **Archivo:** `data/bank-full.csv`
- **Fuente:** Moro, S., Rita, P. y Cortez, P. (2014). Bank Marketing. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- **Licencia:** CC BY 4.0

### Variables principales
| Columna | Qué significa |
|---|---|
| `age`, `job`, `marital`, `education` | Edad, trabajo, estado civil y nivel de estudios |
| `default` | Si tiene un crédito impago |
| `balance` | Saldo promedio anual, en euros |
| `housing` / `loan` | Si tiene crédito hipotecario / préstamo personal |
| `contact` | Medio de contacto: celular, fijo o desconocido |
| `day`, `month` | Día y mes del último llamado |
| `duration` | Duración del último llamado, en segundos |
| `campaign` | Cantidad de contactos en esta campaña |
| `pdays` | Días desde el último contacto de una campaña anterior (-1 = no hubo) |
| `previous` | Cantidad de contactos antes de esta campaña |
| `poutcome` | Resultado de la campaña anterior |
| `y` | Si contrató el plazo fijo (variable a analizar) |

## Limitaciones a saber:
- **No hay columnas de año** Los meses se mezclan entre 2008, 2009 y 2010, por lo que no se puede mostrar una evolución en el tiempo.
- **Otro contexto** Coincide con la crisis financiera de 2008 y es de otro país y de otra época, por lo que es dificil trasladarlo a los métodos actuales y a la Argentina.
## Presentación
Las slides de la presentación están en `presentacion.pdf`.