# Sistema de branching

Se usa **Git Flow** simplificado.

## Ramas

| Rama | Para qué sirve | Reglas |
|---|---|---|
| `main` | Versiones entregables. Es la única rama que se evalúa. | No se trabaja directamente. Solo recibe merges desde `develop`. |
| `develop` | Integra el trabajo terminado. | Recibe las ramas `feature/...`, `fix/...` y `docs/...`. |
| `feature/<nombre>` | Una funcionalidad nueva. | Nace de `develop` y vuelve a `develop`. |
| `fix/<nombre>` | Corrección de un error. | Nace de `develop` y vuelve a `develop`. |

Ejemplos reales del repositorio: `feature/login-api`, `feature/horarios-libres`, `feature/script-base`, `fix/sesion-completa`.

## Flujo de trabajo

```bash
git checkout develop
git checkout -b feature/nombre-de-la-funcionalidad
# se trabaja y se hacen commits chicos
git checkout develop
git merge --no-ff --no-edit feature/nombre-de-la-funcionalidad
```

`--no-ff` deja siempre un commit de merge, así en el historial se ve qué rama aportó cada cambio.

Cuando una versión está lista, se pasa a `main` y se le pone un tag:

```bash
git checkout main
git merge --no-ff --no-edit develop
git tag v1.0.0
```

## Commits atómicos y prefijos

Cada commit hace un solo cambio y su mensaje dice cuál. Se usan estos prefijos:

| Prefijo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de un error |
| `docs:` | Cambios en la documentación |
| `style:` | Formato y estilos sin cambiar el comportamiento |
| `refactor:` | Cambios en el código sin alterar el comportamiento |
| `chore:` | Tareas de mantenimiento (datos, configuración) |

Ejemplos reales: `feat: rutas y componentes base`, `refactor: URL de la API en config y validacion de fecha pasada`, `chore: consultorios y matricula en los datos iniciales`.

## Tags

- `mvp-v1`: primera versión funcionando (24/11/2026).
