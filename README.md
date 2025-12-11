# 📊 Análisis de Ventas – Droguería Monteverde
## Proyecto Final – Power BI

# 📝 Descripción del Proyecto

Este proyecto presenta un análisis de ventas desarrollado en Power BI, utilizando datos sintéticos pertenecientes a una droguería ficticia con seis sucursales distribuidas en tres provincias de Argentina.
El objetivo principal es construir un dashboard interactivo que permita entender el rendimiento comercial, detectar tendencias y aportar recomendaciones de negocio basadas en datos.

# 📐 Estructura del Modelo (Copo de Nieve)

El informe se basa en un modelo que centraliza las métricas en la tabla de hechos de Ventas, la cual se relaciona con múltiples tablas de dimensión, formando un esquema en copo de nieve.
A continuación, se detalla la función de cada tabla:

| Tabla | Tipo | Función en el Modelo |
| :--- | :--- | :--- |
| **`Ventas`** | Hecho | Contiene todas las transacciones: cantidad vendida, fecha, producto, cliente, numero factura y vendedor. Es la tabla central del modelo. |
| **`Productos`** | Dimensión | Detalles de cada producto (nombre, categoría, tipo, precio, stock y PrecioReal). |
| **`Categorias`** | Dimensión | Detalle de las 4 categorías de productos. |
| **`Clientes`** | Dimensión | Información de los clientes y su ciudad asociada. |
| **`Ciudades`** | Dimensión | Lista de ciudades donde opera la droguería. Es puente entre clientes y provincias. |
| **`Provincias`** | Dimensión | Nivel superior de la jerarquía geográfica. Permite analizar ventas por provincia. |
| **`Vendedores`** | Dimensión | Información de los vendedores. |
| **`Calendario`** | Dimensión | Tabla de fechas con: día, mes, año, trimestre y nombre de mes. Permite análisis temporales e inteligencia de tiempo. |

## 🛠️ Requisitos
Para poder abrir y trabajar con este archivo, es necesario tener instalado:
1.  **Power BI Desktop**: Software gratuito de Microsoft.

## 👩‍💻 Autor
**Cecilia Patricia Maidana**

