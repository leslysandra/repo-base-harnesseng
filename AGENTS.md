# Reglas del Proyecto (AGENTS.md)

## Stack y Arquitectura
- Código fuente en `src/` y pruebas unitarias en `tests/`.
- Mantén funciones pequeñas y con tipado explícito. No agregues dependencias externas sin pedir confirmación.

## Entorno y Verificación (Obligatorio)
- Nunca ejecutes instalaciones ni pruebas directamente en la máquina host.
- Para correr los tests, ejecuta siempre: `docker compose exec api pytest` (o `docker compose run --rm api pytest` si el contenedor no está levantado).
- Toda funcionalidad nueva o bugfix debe incluir su prueba correspondiente y pasar los tests antes de dar la tarea por terminada.

## Qué NO hacer
- No leas ni modifiques carpetas ignoradas (`node_modules/`, `.venv/`, `dist/`, `.git/`).
- No borres tests existentes para hacer pasar una verificación.
