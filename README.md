# LaboratorioII
#  Informe de Ventas Regionales – Power BI

Este proyecto presenta un modelo analítico desarrollado en Power BI para evaluar el rendimiento de ventas por región, sucursal y empleado. Se utilizan datos provenientes de múltiples fuentes, organizados bajo un modelo en estrella que permite análisis rápidos, claros y escalables.

---

## 🛠️ Proceso ETL

El proceso ETL (Extract, Transform, Load) incluyó:

### **1. Extracción**
- Tablas originales: `transactions`, `employees`, `branch`.
- Cargadas directamente en Power BI Desktop.

### **2. Transformación**
- Limpieza de datos (tipos incorrectos, espacios, duplicados).
- Conversión de fechas al formato correcto.
- Normalización de columnas.
- Creación de la tabla de calendario mediante DAX para habilitar análisis temporales.
- Creación de medidas DAX para métricas de negocio (ventas, empleados, desempeño por sucursal).

### **3. Carga**
- Estructura final en un modelo en estrella.
- Relaciones optimizadas entre tablas:
  - `transactions` → tabla de hechos
  - `employees`, `branch`, `calendar` → tablas de dimensiones

---

##  Modelo de Datos

El modelo está estructurado bajo un **esquema estrella**, permitiendo:

- Navegación clara por dimensiones (Fecha, Ciudad, Sucursal, Empleados)
- Reducción de redundancia
- Mejor rendimiento en consultas DAX
- Mayor claridad para visualizaciones

Relaciones principales:

| Tabla | Tipo | Relación principal |
|------|------|--------------------|
| `transactions` | Hechos | EmployeeID, BranchID, Date |
| `employees` | Dimensión | EmployeeID |
| `branch` | Dimensión | BranchID |
| `calendar` | Dimensión | Date |

---

##  Visualizaciones Incluidas

El dashboard contiene:

- Ventas totales y promedio
- Ventas por sucursal / región
- Cantidad de empleados por ciudad
- Ventas por empleado
- Línea temporal de ventas usando `Calendar`
- Mapa geográfico de sucursales
- Botón para limpiar filtros

---

## Medidas DAX Principales

```DAX
Total Sales =
SUM(transactions[TotalAmount])

Total Transactions =
COUNT(transactions[TransactionID])

Average Sale =
DIVIDE([Total Sales], [Total Transactions])

Employees Count =
DISTINCTCOUNT(employees[EmployeeID])
