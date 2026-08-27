# Modulo-8 - Modelo de datos con relaciones activas y tabla de medidas core en DAX

## Autor
* **Nombre:** Paula Sierra
---

## Contenido del Entregable
- Modelo de Datos: Esquema en estrella con relaciones activas 1:N y dirección de filtro única.

- Tabla Calendario (Dim_Fechas): Generada mediante DAX (CALENDAR), con columnas de apoyo (Año, Mes, Trimestre) y marcada formalmente como tabla de tiempo. Orden cronológico configurado.

- Librería de Medidas (_Medidas):

  * Total Ventas (Agregación básica)
  * Ventas Online (Uso de CALCULATE)
  * Ventas YTD (Inteligencia temporal)
  * Ventas LY (Comparativa anual paralela)
  * % Crecimiento Anual (Optimizado con VAR y DIVIDE)

-  Validación: Matriz de control que comprueba el correcto funcionamiento de los acumulados YTD, los valores LY en blanco para 2023 y el cálculo porcentual.

## Archivo Principal
Sierra_Paula_Checkpoint2.pbix
