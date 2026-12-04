![DataGuard](imgs/Miniatura_DataGuard.png)

## DataGuard — validación de listas de precios antes de importarlas

DataGuard valida con reglas de negocio la lista de precios que envía un proveedor **antes** de importarla al sistema de la PYME. Separa lo que se puede importar, lo que necesita decisión humana y lo que se devuelve al proveedor, con el motivo de cada fila. El archivo original nunca se modifica.

---

### Qué problema resuelve

| Situación en el Excel del proveedor | Qué hace DataGuard | Resultado |
|---|---|---|
| Producto o categoría vacíos | Aplica la regla crítica correspondiente | Fila rechazada con el motivo |
| Precio cero, negativo o con formato inválido | Parsea con `Decimal` según el locale del proveedor | Fila rechazada con el motivo |
| Categoría escrita de otra forma | Normaliza y compara contra el catálogo de la PYME | Aprobación con traza, o sugerencia sin aplicar |
| Fila exactamente duplicada | La descarta antes de validar | Conteo en el resumen y registro en la devolución |
| Un mismo producto con precios distintos | Marca conflicto crítico | Bloquea las filas implicadas; no se resuelve solo |

### Entradas

#### Excel del proveedor

Una lista de precios con tres columnas mapeadas en el YAML: `productos`, `categoria` y `precio`. La configuración define la hoja (`sheet`) y la fila de encabezado (`header_row`), porque los archivos reales suelen traer títulos en las primeras filas. Toda celda se lee como texto; los tipos se interpretan de forma explícita.

#### Catálogo de la PYME

Es la fuente de verdad para las categorías. DataGuard solo lo lee: el ciclo de vida del catálogo perteneciente al sistema de la PYME. Los alias son equivalencias curadas por personas, no correcciones automáticas.

#### Configuración del proveedor

Un YAML por proveedor define el mapeo de columnas, el locale, el catálogo y las reglas activas:

```yaml
proveedor: ejemplo
header_row: 3
sheet: ListaPrecios
column_map:
  producto: productos
  categoria: categoria
  precio: precio
locale: es_AR
catalogo: tests/fixtures/catalogo.xlsx
catalog_sheet: Catalogo
catalog_column_map:
  categoria: categoria
  alias: alias
reglas_activas:
  - PRODUCT_NON_EMPTY
  - PRICE_FORMAT
  - PRICE_POSITIVE
  - CATEGORY_NON_EMPTY
  - CATEGORY_IN_CATALOG
  - DUPLICATE_ROW
  - PRICE_CONFLICT
```

### Qué entrega

El nombre de cada archivo usa el del Excel de entrada sin extensión, con los espacios reemplazados por guiones bajos.

| Archivo | Para quién | Contenido |
|---|---|---|
| `<stem>_validos.xlsx` | PYME | Filas aprobadas, con producto normalizado y categoría canónica del catálogo |
| `<stem>_devolucion.xlsx` | PYME y proveedor | Filas sugeridas, rechazadas y duplicados descartados, con `valor_original`, `valor_sugerido`, `motivo`, `regla_id` y `score` |
| `<stem>_resultado.json` | Sistemas | Contrato completo, fila por fila, con los hallazgos anidados |
| `<stem>_resultado.csv` | Sistemas | La misma información en proyección plana de 15 columnas |

No existe un archivo separado de descartados: los duplicados se publican en la hoja de devolución con la regla `DUPLICATE_ROW`.

### Decisiones, no auto-correcciones

| Estado | Significado | Dónde aparece |
|---|---|---|
| `aprobado` | Cumple todas las reglas activas | Hoja de válidos |
| `sugerido` | Hay una corrección probable, pero no cierta | Hoja de devolución, con sugerencia y score |
| `rechazado` | Viola una regla dura | Hoja de devolución, con el motivo |

La categoría del proveedor se resuelve en esta escalera: normalización determinista → coincidencia exacta → alias del catálogo → coincidencia difusa con `WRatio ≥ 90` **y** margen de al menos 10 puntos sobre el segundo candidato → caso ambiguo con candidatos publicados → sin coincidencia. **DataGuard nunca aplica una sugerencia: la decisión final es humana.**

La higiene (espacios, mayúsculas, acentos, puntuación y valores como `N/A` o `-`) se aplica y se deja trazada en `higiene`. No se cuenta como error.

### Reglas activas

| ID | Campo | Severidad | Efecto |
|---|---|---|---|
| `PRODUCT_NON_EMPTY` | producto | CRITICAL | El producto no puede quedar vacío tras normalizar |
| `PRICE_FORMAT` | precio | CRITICAL | El precio debe ser parseable según el locale del proveedor |
| `PRICE_POSITIVE` | precio | CRITICAL | El precio debe ser mayor que cero |
| `CATEGORY_NON_EMPTY` | categoria | CRITICAL | La categoría no puede quedar vacía tras normalizar |
| `CATEGORY_IN_CATALOG` | categoria | CRITICAL o CORRECTIBLE | Bloquea si no existe en el catálogo; sugiere si el match es difuso o ambiguo |
| `DUPLICATE_ROW` | fila | WARNING | Descarta la fila exactamente duplicada y la reporta |
| `PRICE_CONFLICT` | fila | CRITICAL | Bloquea cuando un mismo producto normalizado tiene precios distintos |

### Contrato para sistemas

El Excel es la interfaz para personas; el JSON y el CSV son el contrato para sistemas. Ambos publican las mismas columnas: `fila`, `estado`, `descartada`, `producto`, `categoria`, `categoria_original`, `precio`, `higiene`, `campo`, `regla_id`, `severidad`, `valor_original`, `valor_sugerido`, `score` y `candidatos`.

En el JSON, una fila conserva sus hallazgos anidados. En el CSV, cada hallazgo ocupa una fila y el resultado es determinista: dos corridas sobre el mismo archivo producen bytes idénticos.

### Límites conocidos

- Bajo el locale `es_AR`, un precio numérico de Excel como `1234.56` llega como texto y se rechaza por agrupación de miles inválida. El formato esperado es `1.234,56`.
- Una fórmula sin recalcular se detecta y se avisa en `avisos_lectura`; no se presenta como un precio confiable.
- Un archivo inexistente o una regla desconocida termina con error; `--proveedor` es obligatorio.
- Fuera de alcance: duplicados semánticos, coincidencia difusa de nombres de producto, base de datos, interfaz gráfica y gestión del catálogo dentro de DataGuard.

### Calidad verificada

La suite cubre 36 pruebas, incluye verificación de la idempotencia de la normalización y goldens de extremo a extremo. Los archivos JSON y CSV generados desde la misma entrada son byte-idénticos entre corridas consecutivas.

### Mapa y siguiente paso

- `docs/design.md`: decisiones cerradas, modelo de dominio y contrato de reglas.
- `docs/arquitectura.md`: responsabilidad de cada módulo y sentido de las dependencias.
- `docs/summary.md`: análisis original del problema.

El siguiente paso del producto es el MVP1: una CLI terminal más visual para ejecutar la validación y revisar los hallazgos sin leer archivos a mano.

### Autor

Desarrollado por **Eric Reyes**.
