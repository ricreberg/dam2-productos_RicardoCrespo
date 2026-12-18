# Actividad 4 · Angular y API REST

Práctica de Desarrollo de Interfaces (2.º DAM).

- **Autor:** Ricardo Crespo
- **Repositorio:** dam2-productos_RicardoCrespo
- **Rama de trabajo:** desarrollo

## Aplicación publicada

https://dam2-productos-ricardo-crespo.vercel.app/productos

## Objetivo

Consumir una API REST desde Ionic y Angular con componentes standalone,
separando el modelo, el servicio HTTP y las páginas.

## Funcionamiento

- Inicio con acceso al catálogo y a la página About.
- Consulta de productos de DummyJSON mediante HttpClient.
- Tabla con miniaturas, categoría, marca, precio, valoración, stock y dimensiones.
- Cálculo del valor del stock aplicando el porcentaje de descuento.
- Paginación de diez productos mediante los parámetros limit y skip.
- Indicador de carga, mensaje de error y botón para reintentar la consulta.
- About con una reseña de la empresa ficticia y enlace al perfil de GitHub.

## Estructura

- src/app/models/product.model.ts: interfaces de productos y respuesta de la API.
- src/app/services/product.service.ts: consulta HTTP.
- src/app/pages/: Inicio, Productos y About.
- src/app/app.config.ts: configuración de proveedores, incluido HttpClient.
- src/app/app.routes.ts: navegación.

## Tecnologías

Ionic 9, Angular 22, TypeScript, RxJS, SCSS y API REST (DummyJSON).

## Ejecución local

Requisitos: Node.js y npm. Se necesita conexión a Internet para consultar la API.

```bash
npm ci
npm start
```

Abre la dirección indicada por la terminal y entra en Productos.

## Compilación

```bash
npm run build
```
