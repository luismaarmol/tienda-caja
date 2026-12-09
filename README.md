# Tienda · Caja

App de registro de caja diario para una tienda de alimentación.

> Esta versión **no contiene datos reales**: usa una tienda ficticia ("Tienda de Ejemplo") y arranca vacía.
> Los datos de prueba están en `demo/` (todos inventados).

## Cómo funciona
- `index.html` + `brand.js` (marca de la tienda), iconos y `manifest.json`.
- Guarda los datos en el propio navegador (localStorage).
- La misma app sirve para varias tiendas: solo cambia la marca.

## Uso
Abrir `index.html` en el navegador.

## Demo (GitHub Pages)
Fuera de Claude, si el navegador no tiene datos guardados, la app carga `demo/datos-demo.json` (datos ficticios, con las fechas adelantadas hasta hoy) y muestra el aviso "Demo con datos ficticios". El botón "Empezar de cero" lo borra todo. Para probarla en local hace falta un servidor (`python3 -m http.server`), porque con `file://` no se puede leer el JSON.
