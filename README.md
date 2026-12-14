# 🏠 Dashboard de Análisis Comercial Inmobiliario 2023–2024 | Andes Capital Real Estate

Dashboard ejecutivo en **Power BI** para analizar el desempeño comercial de una empresa inmobiliaria: ventas, clientes, propiedades, crecimiento en el tiempo y recurrencia de clientes mediante análisis de cohortes.

> 📌 *Andes Capital Real Estate es una empresa ficticia. Proyecto educativo desarrollado en el bootcamp de Data Analytics de TripleTen.*

---

## 🎯 Objetivo

Construir un dashboard interactivo que permita responder:

- ¿Cuál es el ingreso total, cuántas propiedades se vendieron y cuál es el ticket promedio?
- ¿Qué tipo de propiedad, canal de venta y segmento de cliente generan más ingresos?
- ¿Cómo evolucionan las ventas en el tiempo y el negocio crece año contra año?
- ¿Los clientes vuelven a comprar después de su primera compra?

---

## 🧰 Herramientas

- **Power BI Desktop**: Power Query, modelo estrella, DAX (CALCULATE, inteligencia de tiempo) y visualización
- **Jupyter Notebook**: documentación del proyecto
- **Excel/CSV**: fuente de datos

---

## 📊 Dashboard

### 1️⃣ Overview Ejecutivo
![Overview Ejecutivo](overview.jpeg)

### 2️⃣ Análisis Comercial
![Análisis Comercial](comercial.jpeg)

### 3️⃣ Análisis de Cohortes
![Análisis de Cohortes](cohortes.jpeg)

---

## 🛠️ Análisis y proceso

1. **Limpieza de datos (Power Query):** validación de tipos, nulos y duplicados; corrección de configuración regional en `porcentaje_comision`.
2. **Tabla calendario `dim_fecha`:** creada con `CALENDAR` + `ADDCOLUMNS`, con rango dinámico y marcada como tabla de fechas.
3. **Modelo estrella:** `hecho_ventas_propiedades` relacionada 1:* con `dim_clientes`, `dim_propiedades` y `dim_fecha`.
4. **Medidas DAX:** base, participación con `CALCULATE`, inteligencia de tiempo y columnas de cohortes.
5. **Dashboard:** 3 páginas con títulos que comunican el hallazgo principal.

### Medidas DAX destacadas

```DAX
Ingreso Total = SUM ( hecho_ventas_propiedades[precio_venta] )

% Participación Canal =
DIVIDE (
    [Ingreso Total],
    CALCULATE ( [Ingreso Total], ALL ( hecho_ventas_propiedades[canal_venta] ) )
)

Ingreso YTD = TOTALYTD ( [Ingreso Total], dim_fecha[Date] )

Crecimiento YoY =
VAR UltimoAnio = MAX ( dim_fecha[Año] )
VAR Actual = CALCULATE ( [Ingreso Total], dim_fecha[Año] = UltimoAnio )
VAR Anterior = CALCULATE ( [Ingreso Total], dim_fecha[Año] = UltimoAnio - 1 )
RETURN DIVIDE ( Actual - Anterior, Anterior )

Primera Compra =
CALCULATE (
    MIN ( hecho_ventas_propiedades[fecha_venta] ),
    ALLEXCEPT ( hecho_ventas_propiedades, hecho_ventas_propiedades[id_cliente] )
)
```

---

## 💡 Resultados

| Métrica | Valor |
|---|---|
| Ingreso Total | $6.012.502.170 |
| Cantidad de Ventas | 8.500 |
| Ticket Promedio | $707.353 |
| Comisión Total | $200.627.166 |
| Crecimiento YoY (2024 vs 2023) | +11,1 % |

- **Casa** es el tipo de propiedad con más ingresos (37 %), **Departamento** el más vendido (5.105 ventas) pero con el ticket más bajo, y **Comercial** el de mayor ticket ($1,8 M).
- **Ciudad de México** genera el 54 % de los ingresos, aunque **Bogotá** tiene más ventas.
- El canal **Corredor** concentra el 73 % de los ingresos.
- Los clientes de **primera vez** aportan el 63 % de los ingresos.
- Las ventas muestran **estacionalidad**, con picos en marzo–abril y septiembre–noviembre.
- El **77 %** de los clientes realizó más de una compra; las cohortes de 2023 son las más fieles (85 % de recompra frente a 52 % en 2024), y 2023-03 y 2023-04 son las que más ventas e ingresos generan.

---

## 🚀 Recomendaciones

- Priorizar la comercialización de **Casa** y **Comercial**, que generan más ingreso por venta.
- Fortalecer el canal **Directo** para reducir la dependencia de corredores.
- Desarrollar los segmentos **Inversionista** y **Alto patrimonio**.
- Reforzar el **seguimiento posventa** para impulsar la segunda compra en las cohortes recientes.

---

## 📁 Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `proyecto10_adriana_cruz.pbix` | Dashboard de Power BI |
| `S11_Estudiante_Proyecto_InmobiliarioGrupoAndes.ipynb` | Notebook con la documentación del proyecto |
| `overview.jpeg`, `comercial.jpeg`, `cohortes.jpeg` | Capturas del dashboard |
| `README.md` | Este documento |

---

## 📂 Datasets

| Tabla | Filas | Descripción |
|---|---|---|
| `hecho_ventas_propiedades` | 8.500 | Transacciones de venta |
| `dim_clientes` | 3.500 | Información y segmentación de clientes |
| `dim_propiedades` | 8.000 | Características de las propiedades |
| `dim_fecha` | 731 | Tabla calendario creada en DAX |

---

## 👩‍💻 Autora

**Adriana Cruz Rivera**
Analista de BI y Control de Gestión | Power BI · SQL · Python · Excel avanzado
[LinkedIn](https://www.linkedin.com/in/adrianacruzrivera) · [GitHub](https://github.com/adrianacruzrivera-max)
