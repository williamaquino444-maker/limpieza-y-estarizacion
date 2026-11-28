🧹 Retail Sales Data Cleaning Project (BigQuery)
--
📌 Descripción del Proyecto
--
Este proyecto consiste en la limpieza, validación y estandarización de un conjunto de datos de transacciones retail compuesto por 10.000 registros.

El objetivo fue transformar un dataset con problemas de calidad de datos en una fuente confiable para análisis posteriores sobre ventas, comportamiento de productos, métodos de pago y tendencias temporales.

Durante el proceso se identificaron y corrigieron valores nulos, registros inválidos, errores de carga, formatos inconsistentes y datos imposibles de recuperar.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🎯 Objetivos
Identificar problemas de calidad de datos.

Estandarizar la estructura del dataset.

Recuperar información faltante mediante reglas de negocio.

Validar la consistencia de las transacciones.

Minimizar la pérdida de información.

Generar un dataset preparado para análisis y visualización.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🛠 Tecnologías Utilizadas

Google BigQuery,
SQL,
Data Cleaning,
Data Validation,
Data Quality Assessment

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📊 Problemas Detectados

Durante la exploración inicial se identificaron los siguientes problemas:

Columnas con nombres genéricos generados durante la importación.

Encabezado importado incorrectamente como un registro.

Valores NULL.

Registros etiquetados como "ERROR" y "UNKNOWN".

Fechas almacenadas como texto.

Variables numéricas incompletas.

Información categórica inconsistente.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
🔍 Estado Inicial del Dataset

Variable	Registros Problemáticos

Item	969

Quantity	479

Price_Per_Unit	533

Total_Spent	502

Payment_Method	3178

Location	3961

Transaction_Date	460

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
✅ Proceso de Limpieza

1. Estandarización de Estructura

Se renombraron todas las columnas utilizando nombres descriptivos orientados al negocio:

Transaction_ID

Item

Quantity

Price_Per_Unit

Total_Spent

Payment_Method

Location

Transaction_Date

✅ Además, se eliminó el encabezado importado como registro y se generó una copia de respaldo para preservar la tabla original.

------
2. Validación de Identificador Único.

Se verificó que Transaction_ID no presentara duplicados.

Esta validación permitió utilizar cada fila como una transacción única durante todo el proceso de limpieza.

------------
3. Recuperación de Variables Numéricas

Se identificó una relación matemática exacta entre las variables:


✅Gracias a esta regla fue posible recuperar información faltante sin utilizar estimaciones estadísticas.


Total_Spent = Quantity × Price_Per_Unit
 


Quantity = Total_Spent ÷ Price_Per_Unit



Price_Per_Unit = Total_Spent ÷ Quantity
 

Las imputaciones fueron ejecutadas únicamente cuando existía información suficiente para reconstruir el valor de forma exacta.
-
----------
4. Recuperación de Productos

La columna Item contenía registros:

NULL

ERROR

UNKNOWN

✅Durante el análisis se detectó que algunos productos tenían precios unitarios únicos:

Producto	Precio

Salad	5.0

Coffee	2.0

Tea	1.5

Cookie	1.0

✅Esto permitió recuperar numerosos registros mediante la relación entre producto y precio.

Se evitó imputar productos cuando varios artículos compartían el mismo precio para no introducir clasificaciones erróneas y por eso se creo un nuevo clasificado donde reune los  nulos identificandolo con el valor unitario.
--
----------
5. Tratamiento de Fechas

La variable Transaction_Date era crítica para futuros análisis temporales.

Se detectaron:

Fechas válidas

Valores NULL

Valores ERROR

Valores UNKNOWN

--------------------
Después de validar la información:
--

✅ 95,4% de las fechas fueron consideradas válidas.

⚠️ 4,6% presentaban problemas de calidad.

Se analizaron posibles patrones con:

Item

Payment_Method
Locatio
n

No se encontraron relaciones que permitieran una imputación fiable, por lo que se decidió eliminar dichos registros para evitar sesgos.

---------------------------
6. Estandarización de Variables Categóricas

Los valores nulos de:
Payment_Method
Location


fueron reemplazados por:
SIN REGISTRO

permitiendo conservar las transacciones sin alterar la información disponible.

-----------------------
📈 Registros Eliminados

Motivo	Registros

Fechas inválidas o inexistentes	460

Productos no identificables	6

Variables numéricas irrecuperables	20

Total eliminado	486
--------------

📊 Resultado Final
--
Métrica	Valor

Registros iniciales	10.000

Registros finales	9.514

Registros eliminados	486

Porcentaje conservado	95,14%

------------------------------------------------------------
💡 Principales Decisiones de Negocio
Se priorizó la recuperación de datos mediante relaciones matemáticas verificables.
No se utilizaron medias, medianas ni imputaciones arbitrarias.
Los registros sólo fueron eliminados cuando no existía evidencia suficiente para reconstruir la información.
Se evitó introducir sesgos en las variables temporales mediante la eliminación controlada de fechas inválidas.

📚 Aprendizajes
--
Durante este proyecto reforcé conceptos clave de calidad de datos:

Identificación y tratamiento de datos faltantes.

Diferencia entre valores NULL y errores de captura.

Validación de reglas de negocio.

Imputación basada en relaciones matemáticas.

Toma de decisiones para minimizar sesgos.

Documentación de procesos de limpieza para proyectos analíticos.

----------------------------------------------------------
✅ Resultado
--
Se obtuvo un dataset limpio, consistente y preparado para análisis exploratorio, visualización y generación de indicadores de negocio, conservando el 95,14% de los registros originales y garantizando la trazabilidad de todas las transformaciones realizadas.

Autor: William Aquino

Herramientas: SQL | Google BigQuery | Data Cleaning | Data Quality Analysis
