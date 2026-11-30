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

```sql
alter table `portfolioproyect-505419.cleandata.tablaSucia` 
rename column string_field_0 to Transaction_ID,
rename column string_field_1 to Item,
rename column string_field_2 to Quantity,
rename column string_field_3 to Price_Per_Unit,
rename column string_field_4 to Total_Spent,
rename column string_field_5 to Payment_Method,
rename column string_field_6 to Location,
rename column string_field_7 to Transaction_Date;

DELETE FROM `portfolioproyect-505419.cleandata.tablaSucia`
WHERE Transaction_ID = "Transaction_ID";

CREATE OR REPLACE TABLE `portfolioproyect-505419.cleandata.tablaSuciaCopia` AS 
SELECT *
FROM `portfolioproyect-505419.cleandata.tablaSucia`;

```

------
2. Validación de Identificador Único.

Se verificó que Transaction_ID no presentara duplicados.

Esta validación permitió utilizar cada fila como una transacción única durante todo el proceso de limpieza.

```sql
SELECT 
      COUNTIF(Transaction_ID IS NULL OR Transaction_ID IN ("ERROR","UNKNOWN")),
      COUNTIF(Item IS NULL OR Item IN ("ERROR","UNKNOWN")),
      COUNTIF(Quantity IS NULL OR Quantity IN ("ERROR","UNKNOWN")),
      COUNTIF(Price_Per_Unit IS NULL OR Price_Per_Unit IN ("ERROR","UNKNOWN")),
      COUNTIF(Total_Spent IS NULL OR Total_Spent IN  ("ERROR","UNKNOWN")),
      COUNTIF(Payment_Method IS NULL OR Payment_Method IN ("ERROR","UNKNOWN")),
      COUNTIF(Location IS NULL OR Location IN ("ERROR","UNKNOWN")),
      COUNTIF(Transaction_Date IS NULL OR Transaction_Date IN ("ERROR","UNKNOWN"))
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia` ;

SELECT 
      Transaction_ID,   
      count(Transaction_ID) as conteo
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
group by Transaction_ID
having conteo > 1;

SELECT 
      Item,   
      count(*) as conteo
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
GROUP BY Item;
```

------------
3. Recuperación de Variables Numéricas

Se identificó una relación matemática exacta entre las variables:


✅Gracias a esta regla fue posible recuperar información faltante sin utilizar estimaciones estadísticas.


Total_Spent = Quantity × Price_Per_Unit
 


Quantity = Total_Spent ÷ Price_Per_Unit



Price_Per_Unit = Total_Spent ÷ Quantity
 

Las imputaciones fueron ejecutadas únicamente cuando existía información suficiente para reconstruir el valor de forma exacta.
-
```sql
SELECT 
      Quantity,
      Price_Per_Unit,
      Total_Spent,
      COALESCE(SAFE_CAST(Total_Spent as float64), SAFE_MULTIPLY(safe_cast(Quantity as int64), safe_cast(Price_Per_Unit as float64 ))) AS Total_Spent_Cleaned
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`;

SELECT 
      Quantity,
      COALESCE(SAFE_CAST(Quantity AS INT64), SAFE_DIVIDE(safe_cast(Total_Spent_Cleaned as FLOAT64), safe_cast(Price_Per_Unit as float64 ))) AS Quantity_Cleaned,
      Price_Per_Unit,
      Total_Spent_Cleaned
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`;

SELECT 
      Quantity_Cleaned,
      Price_Per_Unit,
      COALESCE(safe_cast(Price_Per_Unit as float64 ), SAFE_DIVIDE(Total_Spent_Cleaned,Quantity_Cleaned )) AS Price_Per_Unit_Cleaned,
      Total_Spent_Cleaned
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`;




create or replace table `portfolioproyect-505419.cleandata.tablaSuciaCopia` AS
SELECT 
        Transaction_ID,
        Item,
        COALESCE(SAFE_CAST(Quantity AS INT64), SAFE_DIVIDE(safe_cast(Total_Spent_Cleaned as FLOAT64),
        COALESCE(safe_cast(Price_Per_Unit as float64 ), SAFE_DIVIDE(Total_Spent_Cleaned,Quantity_Cleaned )) AS Price_Per_Unit_Cleaned,
        COALESCE(SAFE_CAST(Total_Spent as float64), SAFE_MULTIPLY(safe_cast(Quantity as int64), safe_cast(Price_Per_Unit as float64 ))) AS Total_Spent_Cleaned,
        Payment_Method,
        Location,
        Transaction_Date
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`;
```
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
```sql
with tablaPrecio as 
(
SELECT 
      any_value(Item) AS ItemR,
      Price_Per_Unit_Cleaned AS PRECIO
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
where Item in ("Coffee","Cookie","Salad","Tea") and
      Price_Per_Unit_Cleaned is not null
group by Item, Price_Per_Unit_Cleaned
order by Price_Per_Unit_Cleaned desc
)
select 
        O.Item,
        R.ItemR,
        CASE 
        WHEN O.Item IN ("ERROR","UNKNOWN") THEN R.ItemR
        WHEN O.Item IS NULL THEN R.ItemR
        ELSE O.Item
        END AS Item_cleaned
from `portfolioproyect-505419.cleandata.tablaSuciaCopia` O
LEFT JOIN tablaPrecio R ON
O.Price_Per_Unit_Cleaned = R.PRECIO;

create or replace table `portfolioproyect-505419.cleandata.tablaSuciaCopia` AS

with tablaPrecio as 
(
SELECT 
      any_value(Item) AS ItemR,
      Price_Per_Unit_Cleaned AS PRECIO
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
where Item in ("Coffee","Cookie","Salad","Tea") and
      Price_Per_Unit_Cleaned is not null
group by Item, Price_Per_Unit_Cleaned
order by Price_Per_Unit_Cleaned desc
)
select 
        O.*,
        CASE 
        WHEN O.Item IN ("ERROR","UNKNOWN") THEN R.ItemR
        WHEN O.Item IS NULL THEN R.ItemR
        ELSE O.Item
        END AS Item_cleaned
from `portfolioproyect-505419.cleandata.tablaSuciaCopia` O
LEFT JOIN tablaPrecio R ON
O.Price_Per_Unit_Cleaned = R.PRECIO;

```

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

Location

No se encontraron relaciones que permitieran una imputación fiable, por lo que se decidió eliminar dichos registros para evitar sesgos.
```sql
SELECT
    Payment_Method,
    COUNT(*) AS cantidad
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
WHERE Transaction_Date IS NULL OR Transaction_Date IN ("UNKNOWN", "ERROR")
GROUP BY Payment_Method
ORDER BY cantidad DESC;

SELECT
    Location,
    COUNT(*) AS cantidad
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
WHERE Transaction_Date IS NULL OR Transaction_Date IN ("UNKNOWN", "ERROR")
GROUP BY Location
ORDER BY cantidad DESC;

SELECT
    Item,
    COUNT(*) AS cantidad
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
WHERE Transaction_Date IS NULL OR Transaction_Date IN ("UNKNOWN", "ERROR")
GROUP BY Item
ORDER BY cantidad DESC;
```
---------------------------
6. Estandarización de Variables Categóricas

Los valores nulos de:
Payment_Method y
Location


fueron reemplazados por:
SIN REGISTRO

permitiendo conservar las transacciones sin alterar la información disponible.
```sql
--------------------------------
CREATE OR REPLACE TABLE `portfolioproyect-505419.cleandata.tablaSuciafinal` AS
SELECT *
FROM `portfolioproyect-505419.cleandata.tablaSuciaCopia`
WHERE SAFE_CAST(Transaction_Date AS DATE) IS NOT NULL;


UPDATE  `portfolioproyect-505419.cleandata.tablaSuciafinal` 
SET Payment_Method = "SIN REGISTRO"
WHERE Payment_Method IS NULL;

UPDATE  `portfolioproyect-505419.cleandata.tablaSuciafinal` 
SET Location = "SIN REGISTRO"
WHERE Location IS NULL;

delete  `portfolioproyect-505419.cleandata.tablaSuciafinal` 
WHERE Quantity IS NULL OR Price_Per_Unit IS NULL or Total_Spent is null
```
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

El dataset utilizado es de Kaggle: Cafe Sales - Dirty Data for Cleaning Training
