# Consolidador MP RCSD

Herramienta web autónoma (un solo archivo HTML) para consolidar el inventario de materia prima **RCSD** (rollo de lámina caliente sin decapar) de Aliacer / Galvasid.

## Uso

1. Abre la herramienta (o el sitio publicado en GitHub Pages).
2. Carga los 3 archivos de Excel:
   - **INVENTARIO** — stock RCSD (pestaña `MP`)
   - **BACKORDER (BO)** — demanda (pestaña `Materia prima`)
   - **COOIS** — órdenes de producción (pestaña `Data`)
3. Presiona **Generar análisis**.

Todo el procesamiento ocurre **en tu navegador**: ningún archivo se sube a internet.

## Qué calcula

```
Disponible neto = Inventario − Programado (COOIS LIB.) − Por Programar (COOIS ABIE) − Backorder
```

Un material está en **riesgo de volverse antiguo** cuando no tiene programa, ni por-programar, ni backorder.

Resultados: KPIs, tabla con filtros/búsqueda/ordenamiento y exportación a **Excel** y **CSV**.

## Privacidad

La herramienta no contiene datos; usa [SheetJS](https://sheetjs.com) embebido para leer los Excel localmente en el navegador.
