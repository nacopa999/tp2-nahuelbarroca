# Editor de CSV

Aplicación de terminal creada con JavaScript, React e Ink para visualizar, navegar, editar, ordenar y guardar archivos CSV.

## Requisitos

- Node.js
- npm

## Instalación

```bash
npm install
```

## Ejecución

```bash
npm start
```

También se puede abrir un archivo desde el inicio:

```bash
node --import tsx edit.jsx empleados.csv
```

También es posible guardar los cambios realizados desde la aplicación presionando `G` e indicando el nombre del archivo de destino.

## Controles

- Flechas: navegar entre celdas.
- `Enter`: editar la celda seleccionada.
- `A`: abrir un archivo.
- `G`: guardar el archivo.
- `<`: ordenar la columna ascendentemente.
- `>`: ordenar la columna descendentemente.
- `Esc`: cancelar una acción o salir.
