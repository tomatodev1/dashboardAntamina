# Dashboard Antamina — Alerta Temprana

Dashboard estático de alertas tempranas de conflicto social para las 4 UGTs de ANTAMINA en Áncash.

## Arquitectura

```
repo ML (c:\proyectos\ML alertas) → export_dashboard/ (CSV + modelo_meta.json)pp
      → scripts/export_sheet_antamina.py --desde-carpeta → data/data.json → index.html
```

El Google Sheet sigue soportado como fuente alternativa (sin `--desde-carpeta`),
pero ya no es necesario: el script lee el paquete del modelo directamente.

## Flujo semanal

1. Copiar al repo ML (`c:\proyectos\ML alertas\src\data\`) los archivos nuevos:
   `dataIncidentes.xlsx`, `dataFormulario.xlsx` y los reportes de Antamina.
2. Desde `c:\proyectos\ML alertas`: `powershell -ExecutionPolicy Bypass -File actualizar_dashboard.ps1`
   (reentrena, exporta y valida el paquete, y regenera `data/data.json`).
3. Desde esta carpeta:
   `git add data/data.json && git commit -m "scoring YYYY-MM-DD" && git push`

### Corte entre semana (puntaje provisional)

En el repo ML: `python export_dashboard.py --actualizar-fuentes --fecha-corte YYYY-MM-DD --semana-en-curso`.
Luego, aquí: `python scripts/export_sheet_antamina.py --desde-carpeta "C:/proyectos/ML alertas/export_dashboard"`.

## Avisos manuales

`data/avisos.json` guarda hechos que el modelo no incluye. Se ven en el detalle de la UGT (`ugt`) y en las próximas fechas críticas (`fecha_critica`). Cada aviso se oculta solo:
- `semana_modelo`: se ve mientras el scoring siga en esa semana.
- `vigente_hasta`: se ve hasta esa fecha.

No cambian la probabilidad del modelo.

`ugt_calendario` asigna la zona solo en las fechas críticas. Revisarlo en cada actualización semanal.

## Complemento de noticias

`data/complemento.json` agrega a la tabla de eventos y a los actores noticias que el modelo no usa: reclamos, denuncias, convocatorias.
Se seleccionan a mano desde `FRM01_Formulario_informacion`. No se cuentan como protestas ni cambian la probabilidad.
Los eventos de Llata (Huánuco) se muestran en Huallanca.

## Configuración

- **Modelo:** v2 (reentrenado 2026-12-16) · Logistic Regression · horizonte 30 días · `y_30`
- **Umbrales:** ALTO ≥ 80% · MEDIO 63–79% · BAJO < 63% (se leen de `modelo_meta.json`)
- **Semana:** se identifica por su domingo de cierre (`YYYY-MM-DD`)
- **Google Sheet ID (fuente alternativa):** `1MynxHolQszQYAoGn9V6XhpelN7ru2AxybzqUtp6soPg`

## UGTs

| ID | Nombre | Provincia |
|---|---|---|
| `mina_san_marcos` | Mina San Marcos | Huari, Áncash |
| `huallanca` | Huallanca | Bolognesi, Áncash |
| `huarmey` | Huarmey | Huarmey, Áncash |
| `valle_fortaleza` | Valle Fortaleza | Recuay / Bolognesi, Áncash |
