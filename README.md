# Tienda · Caja

Aplicación web para llevar la caja diaria de una tienda de alimentación: ventas en efectivo y tarjeta, compras a proveedores, gastos fijos e informes de rentabilidad.

**[▶ Ver demo](https://luismaarmol.github.io/tienda-caja/)**

> **Todos los datos son ficticios.** La "Tienda de Ejemplo", sus proveedores, importes y notas son inventados.

## Capturas

| Panel | Informe mensual | Historial |
|---|---|---|
| ![Panel principal con el resumen del mes y el objetivo](docs/panel.png) | ![Informe mensual con indicadores y comparativa](docs/informes.png) | ![Historial de días registrados y días pendientes](docs/historial.png) |

## Funciones principales

- **Registro diario de caja**: efectivo, tarjeta, compras a proveedores, encargos y notas.
- **Panel**: resumen del mes en curso, avance hacia el objetivo mensual, previsión de cierre y avisos de días pendientes.
- **Informes**: informe mensual con resumen ejecutivo y comparativa, resumen semanal, evolución, beneficio neto y rentabilidad.
- **Gastos fijos y variables** por categoría, que se descuentan para calcular el beneficio neto.
- **Historial** con búsqueda, días sin registrar y días de cierre.
- **Exportación** a Excel y PDF, e importación desde Excel.
- **Seguridad de los datos**: copias de seguridad, papelera y registro de actividad.
- **Roles** (administrador, editor y solo lectura) cuando se usa con datos compartidos.
- **Multitienda**: la marca (nombre, logo y colores) está separada en `brand.js`.

## Tecnologías

- HTML, CSS y JavaScript sin frameworks ni proceso de build.
- [Chart.js](https://www.chartjs.org/) para los gráficos, [SheetJS](https://sheetjs.com/) para Excel y [jsPDF](https://github.com/parallax/jsPDF) para PDF.
- `localStorage` para guardar los datos en el navegador; dentro de Claude, base de datos compartida y usuarios.
- Instalable en el móvil (manifest e iconos de app) y adaptada a móvil y escritorio.
- Publicada con GitHub Pages.

## Cómo lo construí

**Desarrollo asistido por IA.** La app la construí con **Claude** y **Claude Code**: yo definía qué necesitaba la tienda y revisaba cada cambio; la IA proponía un plan, escribía el código y lo probaba. Cada mejora se hizo en su propia rama y no entraba en `main` hasta que yo la había probado.

**Decisiones de diseño**
- **Un solo archivo y sin dependencias de build**, para que cualquiera pueda abrirla, entenderla y publicarla en minutos.
- **Dos modos de almacenamiento con la misma interfaz**: dentro de Claude usa una base de datos compartida; fuera, el navegador. Así la misma app sirve como herramienta real y como demo pública.
- **Demo que no caduca**: los datos de ejemplo se generan una vez y, al cargarlos, las fechas se adelantan por semanas completas, de modo que siempre terminan cerca de hoy sin alterar los días de la semana.
- **Pensada para el día a día de la tienda**: modo oscuro, textos claros, confirmación antes de borrar y avisos de días sin registrar.

**Qué aprendí**
- Escribir buenos requisitos y revisar planes antes de programar ahorra más tiempo que corregir después.
- Probar con clics reales, y no solo simulados, en varios navegadores (Chrome y Safari) para encontrar problemas que no se ven en el código.
- Separar la marca y los datos del código para reutilizar la misma app en distintas tiendas.

## Demo (detalles técnicos)

Fuera de Claude, si el navegador no tiene datos guardados, la app carga `demo/datos-demo.json` (datos ficticios, con las fechas adelantadas hasta hoy) y muestra el aviso "Demo con datos ficticios". El botón "Empezar de cero" lo borra todo tras pedir confirmación, y la demo no vuelve a cargarse.

Para probarla en local hace falta un servidor, porque con `file://` el navegador no deja leer el JSON:

```sh
python3 -m http.server
# y abrir http://localhost:8000
```
