# Sistema de Control de Inventario FEFO

Panel web para controlar inventario, precios y alertas de caducidad usando el método **FEFO** (*First Expired, First Out*: primero en caducar, primero en salir).

## Características

- 121 productos de abarrotes precargados, ordenados por fecha de vencimiento más próxima.
- Fecha de corte configurable para recalcular los días restantes.
- Indicadores (KPI): total de productos, próximos a caducar, vencidos, vigentes, valor en riesgo y valor total del stock.
- Estados de alerta:
  - 🟢 **Vigente**: más de 30 días.
  - ⚠️ **Próximo a caducar**: 30 días o menos.
  - 🚨 **Vencido**: fecha de vencimiento ya pasada.
- Búsqueda por producto o marca y filtros por estado.
- Entradas y salidas de stock (+/-), alta y eliminación de productos.
- Exportación a CSV.
- Los cambios se guardan en el navegador (LocalStorage).

## Estructura

```
inventario-fefo/
├── index.html          # Aplicación completa (HTML + CSS + JS en un solo archivo)
├── data/
│   ├── inventario.json # Datos en JSON
│   └── inventario.csv  # Datos en CSV
├── README.md
└── .gitignore
```

## Uso

No necesita instalación. Abre `index.html` en tu navegador.

Para publicarlo con **GitHub Pages**: *Settings → Pages → Branch: `main` / carpeta `/ (root)`*.

## Actualizar los datos iniciales

Los productos iniciales están en `index.html`, en la constante `INITIAL_DATA`. Cada producto tiene este formato:

```json
{ "id": 1, "name": "Producto (presentación)", "price": 0.55, "stock": 50, "expiry": "2027-04-15" }
```

## Subir a GitHub

```bash
git init
git add .
git commit -m "Primer commit: panel de inventario FEFO"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/inventario-fefo.git
git push -u origin main
```
