# Checklist de una app de escritorio bien hecha

Lo que una app de escritorio cuidada suele tener. Cada pieza se adapta al dominio de la app nueva o se descarta con motivo escrito. La columna "Ejemplo" muestra cómo se traduce a una app concreta (aquí, una app de aprendizaje).

## Ventanas

| Pieza | Comportamiento | Ejemplo |
|---|---|---|
| Ventana principal | 1280×820, mínimo 900×600, barra de título overlay (semáforos dentro de la sidebar), título oculto | Igual |
| Ventana de captura rápida | 640×236, sin bordes, siempre encima, fuera del dock, se oculta al perder foco (tipo Spotlight) | Capturar una nota o tarjeta |
| Icono en la barra de menús | Muestra un dato vivo como título, el próximo pendiente, captura rápida, abrir, salir. Con bandeja activa, cerrar la ventana solo la oculta | Racha del día / próximo repaso |
| Atajo global | Una combinación (por ejemplo ⌥⇧ + letra) abre o cierra la captura rápida desde cualquier app | Igual |

## Sidebar (de arriba a abajo)

1. Marca (solo texto en la fuente display, sin logo en caja ni lema) + botón plegar (⌘S). Zona arrastrable.
2. Botón "Buscar o ejecutar…" con `kbd ⌘K`.
3. Navegación principal: 5–6 pantallas con icono; contador en la que tiene pendientes.
4. Sección de entidades principales: cada una con avatar o icono, nombre y un valor en mono; clic derecho = menú contextual (Abrir, Apariencia…, datos extra).
5. "+ Nueva <entidad>".
6. Sección de archivadas solo si hay.
7. Espaciador.
8. Tarjeta de actualización (disponible → descargando con barra → lista para reiniciar).
9. Pie: Ajustes + avatar del perfil (abre Ajustes › Perfil).

Plegada: 62px, solo iconos centrados, texto como tooltip y para lectores de pantalla; ventanas angostas (<760px) se pliegan solas; la preferencia se guarda.

## Pantallas

Inicio con resumen y guía de primeros pasos · una tabla densa de registros con búsqueda (⌘F) · 2–4 pantallas propias del dominio · una página por entidad · módulos opcionales que se activan en Ajustes · Ajustes.

Patrón: título de página 24px, una sola acción primaria arriba a la derecha, tira de métricas sin iconos, secciones separadas por líneas.

## Ajustes (pestañas)

| Pestaña | Contenido |
|---|---|
| Perfil | Tu perfil, lista de perfiles (crear, renombrar, eliminar con confirmación) |
| General | Apariencia (Sistema / Claro / Oscuro + varias paletas con vista previa), Sistema (iniciar al arrancar, icono en barra) |
| Avisos | Recordatorios con hora, botón "probar aviso" |
| Módulos opcionales | Activar o desactivar páginas que no todos usan |
| Datos | Importar (CSV u otros formatos del dominio), ruta de la base de datos |
| Agentes IA | Estado conectado por agente, configuración copiable del servidor MCP |
| Actualizaciones | Versión, buscar, instalar, notas |
| Fallas y mejoras | Formulario que abre un issue (solo texto, versión y SO; nunca datos) |
| Atajos | Tabla generada del registro de comandos |

## Comandos y atajos

| Grupo | Comandos (atajo) |
|---|---|
| Navegar | Ir a pantalla 1–5 (⌘1–⌘5), Ajustes (⌘,) |
| Acciones | Nuevo (⌘N), Nuevo alterno (⇧⌘N), Captura rápida (atajo global), crear entidades, Importar (⌘I) |
| Editar | Buscar (⌘F), Deshacer último cambio (⌘Z) |
| Ver | Barra lateral (⌘S), Claro/oscuro (⇧⌘L) |
| Ventana | Paleta de comandos (⌘K) |

⌘K además entiende lenguaje corto del dominio (por ejemplo "repasar inglés 20 min" registra, "editar <entidad>" la abre), cambia perfil y tema.

## Interacción

- Nada pregunta "¿estás seguro?": todo cambio muestra un toast con "Deshacer" (6 s) y ⌘Z.
- Una sola excepción: borrar algo irreversible y completo (por ejemplo un perfil entero) pide confirmación.
- Diálogos nativos `<dialog>`; Enter guarda, Esc cierra; un atajo de menú no abre un diálogo encima de otro.
- Errores en lenguaje humano, con la siguiente acción a tomar.
- Estados vacíos con guía de primeros pasos que se marcan al cumplirse.

## Fuera de la UI

Núcleo en crate Rust compartido por la app y el servidor MCP · perfiles = una base de datos por perfil · actualizaciones firmadas desde GitHub Releases · cask de Homebrew · harness de QA que maneja la app real sobre una base de demo.
