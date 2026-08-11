# Project TODO — ERT craft on paper

## Backend / Base de datos
- [x] Tabla `products` en drizzle/schema.ts (título, categoría, imagen URL, descripción, gramaje, precio opcional, timestamps)
- [x] Helpers de consulta en server/db.ts (listar, crear, actualizar, eliminar)
- [x] Procedimientos tRPC: productos.list (público), productos.create/update/delete (solo admin)
- [x] Test vitest para el router de productos (8 pruebas)
- [x] Rol admin: owner auto-rol admin en db.ts; adminProcedure en routers

## Activos visuales
- [x] Generar imágenes de papercraft para el hero y tarjetas de ejemplo
- [x] Activos generados con generate_image (URLs de /manus-storage persisten con el proyecto)

## Frontend público
- [x] Paleta de colores y tipografía premium en index.css (tema oscuro elegante) + fuentes Google en index.html
- [x] Layout global: Navbar con logo "ERT craft on paper" (Inicio, Catálogo, Sobre mí, Contacto, CTA) y Footer con redes sociales
- [x] Hero section impactante con frase del arte del papercraft y botón "Explorar Catálogo"
- [x] Catálogo interactivo con pestañas/filtros: Anime, Videojuegos / Personajes, Animales, Películas / Series, Otros
- [x] Tarjetas de producto: imagen, título, categoría, descripción, gramaje, botón "Ver detalles / Cotizar"
- [x] Modal de detalle de producto
- [x] Sección "Sobre el Papercraft" / Sobre nosotros
- [x] Sección de contacto (redes sociales + formulario de consulta)
- [x] Diseño responsive móvil/tablet/escritorio, animaciones suaves

## Panel de administración
- [x] Ruta /admin protegida solo para rol admin (mensaje denegado para usuarios comunes)
- [x] CRUD de productos: agregar, editar, eliminar con formulario (título, categoría, imagen con subida de archivo, descripción, gramaje)
- [x] Subida de imágenes a S3 con storagePut
- [x] Confirmación antes de eliminar

## Entrega
- [x] Verificar screenshots y pruebas, marcar todo.md
- [x] Guardar checkpoint y entregar al usuario con instrucciones
## Iteración 2 — Solicitud del usuario
- [x] Reemplazar el zorro del hero por una mariposa low-poly (regenerar imagen hero)
- [x] Insertar más productos de ejemplo por categoría (2-3 diseños por cada una de las 5 categorías)
- [x] Verificar visualmente el catálogo filtrado y el hero
- [x] Guardar checkpoint y entregar al usuario
## Iteración 3 — Páginas de categoría con subcategorías
- [x] Tabla `subcategories` en drizzle/schema.ts (nombre, categoría padre, orden) + campo subcategory opcional en products
- [x] Helpers en server/db.ts para CRUD de subcategorías y listado por categoría
- [x] Procedimientos tRPC: subcategorías.list (público), subcategorías.create/delete (admin)
- [x] Insertar subcategorías de ejemplo (2-3 por categoría)
- [x] Página dedicada /categoria/:slug con todos los productos de la categoría y pestañas de subcategorías
- [x] Enlaces de categoría en el catálogo de Home que abren la página dedicada
- [x] Admin: gestión de subcategorías (agregar/eliminar) y asignación de subcategoría al producto
- [x] Tests vitest para subcategorías
- [x] Verificar visualmente, checkpoint y entrega
## Iteración 4 — Tarjetas de categoría con miniatura y concepto
- [x] Definir conceptos (descripciones breves) de las 5 categorías en shared/catalog.ts
- [x] Generar/obtener una imagen miniatura representativa por categoría
- [x] Sección de categorías en Home: 5 tarjetas con imagen, título y concepto
- [x] Botón "Ver detalle" en cada tarjeta abre la página de categoría (subcategorías) en nueva pestaña
- [x] Mantener el catálogo general con filtrado "Todas" intacto
- [x] Verificar visualmente, checkpoint y entrega
## Iteración 5 — Portada tipo referencia (solo categorías)
- [x] Analizar el archivo de referencia (interfaz de categorías, estructura visual)
- [x] Rediseñar sección "Catálogo de creaciones" de la portada: solo tarjetas de categorías (sin grid de productos ni filtro)
- [x] Página de categoría robusta: mostrar productos por subcategoría y productos sin subcategoría; permitir escalar sin límite
- [x] Ajustar navbar: "Catálogo" lleva a sección de categorías de la portada
- [x] Mantener admin: agregar/editar/eliminar productos dentro de categorías
- [x] Verificar visualmente, checkpoint y entrega
## Iteración 6 — Contacto tipo referencia, Chibis, imágenes grandes, precio y WhatsApp
- [x] Rediseñar sección de contacto siguiendo la referencia (3 columnas: marca+redes, enlaces rápidos, contacto)
- [x] Agregar categoría "Chibis" en shared/catalog.ts (slug, acento, miniatura, concepto) y subcategorías de ejemplo
- [x] Tarjetas de categoría en portada: imagen principal más grande y solo 4 vistas previas
- [x] Tarjetas de producto: mostrar precio estimado (minPrice-maxPrice en S/.) y reemplazar "Ver detalles" por botón "Comprar / Cotizar" con enlace a WhatsApp
- [x] Base de datos: añadir campos de precio (minPrice/maxPrice) a products si no existen y actualizar productos de ejemplo
- [x] Número de WhatsApp configurable y botón con mensaje precargado (wa.me)
- [x] Verificar visualmente, pruebas, checkpoint y entrega
## Iteración 7 — Medidas y visor de imagen a pantalla completa
- [x] Añadir campos de medidas (heightCm, widthCm, depthCm) a la tabla products (migración SQL)
- [x] Incluir las medidas en el router de productos (zod + create/update)
- [x] Admin: campos Alto/Ancho/Profundidad (cm) en el formulario de producto (draft, payload, openEdit)
- [x] Mostrar medidas debajo de la descripción en la tarjeta de producto (ProductCard y diálogo)
- [x] Clic en la imagen del producto abre visor a pantalla completa con la imagen ampliada
- [x] Verificar visualmente, pruebas, checkpoint y entrega
## Iteración 8 — Visor pantalla completa real, zoom y gestión de categorías en admin
- [ ] Nueva tabla `categories` en la base de datos (nombre, slug, acento, concepto, imagen, orden) — opcional con lista estática como fallback
- [ ] Router tRPC de categorías: list público + create/delete admin (con limpieza de subcategorías/productos al eliminar)
- [ ] Helpers db.ts para CRUD de categorías
- [ ] Admin: sección "Categorías" con formulario (nombre, concepto, imagen subida o URL) y listado con eliminar
- [ ] Select de categoría en formulario de producto dinámico desde la base de datos
- [ ] Visor a pantalla completa: imagen ocupa toda la ventana (fullscreen API) sin panel de datos
- [ ] Zoom en visor: rueda del mouse + gestos de pellizco (pinch) en táctil, con pan/arrastre
- [ ] Tests vitest para el router de categorías
- [ ] Verificar visualmente, pruebas, checkpoint y entrega
