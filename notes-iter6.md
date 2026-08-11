# Notas Iteración 6 — Estado de cambios

## Referencia de diseño (gemini-code-1786256324464.html)
- Contacto tipo referencia: footer/contacto con 3 columnas: marca+redes (WhatsApp/IG/FB), enlaces rápidos, contacto con CTA.
- Tarjeta de producto tipo referencia: imagen aspect-video, badge de precio "S/. 25.00 - S/. 45.00" arriba a la derecha, título, descripción, "Gramaje recomendado: X", botón naranja "Comprar / Cotizar" que abre wa.me/51999999999?text=Hola,%20estoy%20interesado%20en%20cotizar%20el%20modelo%20papercraft:%20{TÍTULO}.
- Navegación referencia: Inicio, Catálogo (#categorias), Sobre mí / El Arte, Contacto. Logo con cubo naranja, nombre "ERT craft on paper".
- Categoría extra en referencia: "Chibis" (icono fa-face-smile).

## Hecho
- [x] shared/catalog.ts: CATEGORIES incluye "Chibis" (posición 5), CATEGORY_SLUG Chibis="chibis", CATEGORY_ACCENT #f2c078, CATEGORY_THUMBNAIL Chibis=/manus-storage/ert-anime-girl_e5e29db3.png, CATEGORY_CONCEPT chibis definido, WHATSAPP_NUMBER="51999999999" exportado.
- [x] drizzle/schema.ts: CATEGORIES incluye Chibis; products tiene minPrice varchar(16) y maxPrice varchar(16).
- [x] Migración aplicada (ALTER TABLE products ADD minPrice, maxPrice).
- [x] Precios de ejemplo actualizados por categoría; subcategorías Chibis insertadas (Anime Chibi, Videojuego Chibi, Chibi Mascotas).
- [x] routers.ts ya usa CATEGORY_ENUM desde drizzle/schema CATEGORIES (auto-ampliado).

## Progreso (actualizado)
- [x] routers.ts: minPrice/maxPrice en productInput y update (hecho).
- [x] ProductCard.tsx: reescrito con badge de precio "S/. min - S/. max" arriba derecha y botón "Comprar / Cotizar" (enlace wa.me con mensaje precargado del título).
- [x] Category.tsx: quitada prop onDetails obsoleta.
- [x] Home.tsx: contactos a 3 columnas (marca+redes, enlaces rápidos, formulario+CTA WhatsApp); tarjetas categoría con imagen grande aspect-16/10 y 4 previews.
- [x] MessageCircle importado.

## Pendiente
- [ ] server/db.ts + routers: exponer minPrice/maxPrice en create/update (ver productInput zod en routers.ts línea 30-38).
- [ ] client/src/pages/Admin.tsx: selects usan CATEGORIES de @shared/catalog → auto Chibis; añadir campos minPrice/maxPrice al formulario (líneas 361-367 y ~600-606); estado del form línea 43-54.
- [ ] client/src/components/ProductCard.tsx: badge de precio S/. min-max; reemplazar "Ver detalles" por botón "Comprar / Cotizar" → https://wa.me/{WHATSAPP_NUMBER}?text=...
- [ ] Home.tsx sección catálogo: imagen de tarjeta de categoría más grande (aspect actual 4/3 en icono → hacer imagen hero de tarjeta más grande) y vistas previas de 5 → 4 imágenes.
- [ ] Rediseñar sección contacto Home.tsx tipo referencia (3 columnas: marca/descripción+redes, navegación, contacto con mensaje CTA).
- [ ] SiteLayout.tsx: navbar enlace "Catálogo" href="#catalogo" ya correcto.
- [ ] ProductDialog.tsx: añadir botón Comprar/Cotizar a WhatsApp también.
- [ ] Tests: server/products.test.ts necesita actualización si el input cambió (verificar).

## Archivos clave
- Home.tsx: sección catálogo líneas ~112-230 (tarjetas grid cols-5 gap-2, previews.length 5)
- ProductCard.tsx: mostrar imagen, categoría, descripción, gramaje; botón Ver detalles (onDetails)
- SiteLayout.tsx: SOCIAL_LINKS + openSocial exportados; navbar con enlaces Inicio/Catálogo(#catalogo)/Sobre mí(#sobre)/Contacto(#contacto)
- Admin.tsx: formulario producto (título, categoría, descripción, imagen upload, gramaje, subcategoría)
## Estado final (iteración 6, casi completa)
- Todo frontend y backend listo y verificado (12 tests OK, tsc sin errores).
- Portada verificada: 6 tarjetas de categoría con imagen grande 16/10 y 4 previews; contacto a 3 columnas con CTA WhatsApp.
- Categoría Chibis creada, subcategorías Anime Chibi/Videojuego Chibi/Chibi Mascotas (ids 60001-60003), 3 productos de ejemplo Chibis insertados (verificados en /categoria/chibis con filtros funcionando).
- Nota: los productos Chibis de ejemplo usan imágenes del dragón/globo/chica de academia como placeholders (los IDs reales de imágenes chibi propias no existen aún). El usuario deberá subir fotos reales de sus chibis desde el admin.
- Miniatura Chibis: /manus-storage/ert-cat-chibis_c549fbbb.png (reservada, generándose en background).
- WhatsApp: WHATSAPP_NUMBER = "51999999999" en shared/catalog.ts — PENDIENTE informar al usuario para poner su número real.
- Falta: guardar checkpoint y entregar al usuario.
## Estado iteración 7 (medidas + visor pantalla completa)
Completado: (1) campos heightCm/widthCm/depthCm añadidos al schema, migración 0004 aplicada; (2) zod de create/update en routers.ts actualizado con los 3 campos; (3) 5 productos de ejemplo actualizados con medidas 15x12x8 cm; (4) ProductCard.tsx: badge de medidas "Alto X · Ancho X · Profundidad X cm" con icono Ruler debajo de la descripción, clic en imagen abre visor fullscreen (fondo negro/90, z-50, cierre por botón/overlay, imagen object-contain max-h 90vh, título abajo, icono Maximize2 en hover); (5) Admin.tsx: draft/payload/openEdit/EMPTY_DRAFT actualizados y 3 inputs en UI (Alto/Ancho/Profundidad cm) tras el input de precio máximo.
Pendiente: verificar tsc y tests, screenshots de portada/categoría/admin (modal imagen + medidas), marcar todo.md iteración 7, checkpoint y entrega.
## Estado iteración 8 (visor fullscreen + zoom + gestión de categorías)
Solicitud del usuario: (1) visor de imagen en pantalla completa REAL del dispositivo (no solo overlay con cuadro de datos) — usar Fullscreen API; (2) zoom con rueda del mouse y pinch-to-zoom en táctil dentro del visor; (3) panel admin: gestión de CATEGORÍAS (agregar/eliminar a futuro), select dinámico en formulario de productos.
Completado hasta ahora: tabla `categories` añadida a drizzle/schema.ts (name, slug único, concept, thumbnailUrl, accent default amber, sortOrder, timestamps) con tipos Category/InsertCategory.
Pendiente: generar migración 0005 y aplicarla; helpers db.ts (listCategories/createCategory/deleteCategory con limpieza de subcategorías y productos); router tRPC categories (list público, create/delete admin con adminProcedure, zod: name/slug/concept/thumbnailUrl/accent); Admin.tsx sección "Categorías" + select dinámico en formulario productos (category debe seguir siendo string del enum estático CATEGORIES del schema — OJO: la columna category de products es varchar, así que nuevas categorías dinámicas son aceptables en DB; para el select usar array combinado: CATEGORIES estáticas + dinámicas de DB); ProductCard/visor: Fullscreen API sobre contenedor img, zoom con wheel (factor 1-8), pinch con Touches (distancia entre 2 dedos), pan con drag; cerrar con Escape; probar en escritorio y móvil (375x812); tests vitest categorías; checkpoint y entrega.
Referencias de archivos clave: client/src/components/ProductCard.tsx (visor actual con imageOpen), client/src/pages/Admin.tsx (sección Subcategorías como modelo para la nueva sección Categorías; draft tipo ProductDraft), client/src/pages/Category.tsx, client/src/pages/Home.tsx (CATEGORIES_MAP, tarjetas de categoría usan images por categoría — hay que verificar impacto de categorías dinámicas en portada; al menos el fallback con CATEGORIES estáticas debe seguir funcionando), shared/catalog.ts (CATEGORIES_SLUGS, CONCEPTS, CATEGORY_IMAGES, WHATSAPP_NUMBER), server/routers.ts, server/db.ts.
