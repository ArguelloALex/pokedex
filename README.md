# PokéDex — Práctica de Interfaces Móviles

| Dato | Valor |
|---|---|
| Alumno(a) | Alexis _(completar nombre completo)_ |
| Matrícula | _(completar)_ |
| Grupo | _(completar)_ |
| Institución | TESOEM |
| Repositorio | _(pegar URL pública)_ |

Aplicación Android nativa que consulta la [PokéAPI](https://pokeapi.co/docs/v2), con **Material 3**, **Material You**, filtros combinables y caché sin conexión.

---

## 1. Fase de investigación

### 1.1 Problema y objetivo
Consultar más de mil registros desde un celular requiere encontrar rápido, no descargar lo mismo varias veces y seguir funcionando con mala conexión. El objetivo es una PokéDex clara, rápida y utilizable sin internet después de la primera sincronización.

### 1.2 Usuarios y necesidades

| Perfil (supuesto de diseño) | Necesidad | Respuesta en la app |
|---|---|---|
| Jugador casual | Encontrar un Pokémon por nombre o número | Buscador |
| Jugador competitivo | Comparar tipos y estadísticas | Spinner de tipo y barras de estadísticas |
| Coleccionista | Guardar sus preferidos | Favoritos |
| Usuario con pocos datos móviles | Usar la app sin conexión | Caché en Room, HTTP e imágenes |

### 1.3 Requerimientos

**Funcionales**
- RF1. Mostrar el catálogo en cuadrícula.
- RF2. Buscar por nombre (parcial, sin distinguir acentos ni mayúsculas) o por número.
- RF3. Filtrar por tipo, generación y favoritos; ordenar por número o nombre.
- RF4. Mostrar el detalle: imagen, tipos, descripción, altura, peso, habilidades y estadísticas.
- RF5. Marcar favoritos.
- RF6. Actualizar los datos de forma automática y manual.

**No funcionales**
- RNF1. Material 3 y color dinámico (Material You en Android 12+).
- RNF2. Android 8.0 (API 26) o superior.
- RNF3. Tema claro y oscuro; vertical y horizontal.
- RNF4. Uso responsable del servidor: la política de uso de PokéAPI pide guardar en caché local los recursos solicitados.

### 1.4 Fuente de datos

| Endpoint | Uso |
|---|---|
| `GET /pokemon?limit=2000` | Catálogo (se excluyen formas alternativas, id ≥ 10000) |
| `GET /type` y `GET /type/{name}` | Tipos de cada Pokémon y llenado del Spinner |
| `GET /generation` y `GET /generation/{id}` | Generación de cada Pokémon y llenado del Spinner |
| `GET /pokemon/{id}` | Altura, peso, habilidades, estadísticas |
| `GET /pokemon-species/{id}` | Descripción en español (o inglés si no existe) |

## 2. Arquitectura

Patrón **MVVM + Repository**, con la base de datos local como fuente única de verdad.

```mermaid
flowchart TD
    UI["Vista: MainActivity / DetailActivity (XML, Material 3)"]
    VM["ViewModel: ListViewModel / DetailViewModel (StateFlow)"]
    RP["PokemonRepository"]
    DB[("Room: pokemon, favorite, detail")]
    API["Retrofit + OkHttp (caché HTTP)"]
    SRV(("PokéAPI"))
    UI -- eventos --> VM
    VM -- estado --> UI
    VM --> RP
    RP --> DB
    DB -- Flow --> RP
    RP --> API
    API --> SRV
```

| Capa | Tecnología |
|---|---|
| Lenguaje | Kotlin |
| Interfaz | Vistas XML, ViewBinding, Material Components 1.12 |
| Estado | ViewModel, coroutines, Flow |
| Datos | Room, Retrofit, Gson, OkHttp |
| Imágenes | Coil (caché en memoria y disco) |

```
app/src/main/java/mx/edu/tesoem/pokedex/
├── PokeDexApp.kt              Material You y caché de imágenes
├── data/
│   ├── PokemonRepository.kt   Sincronización y política de caché
│   ├── local/PokeDatabase.kt  Entidades y DAO de Room
│   └── remote/PokeApi.kt      Servicio Retrofit
├── domain/                    Modelos, filtros y vigencia (Kotlin puro)
└── ui/                        Activities, ViewModels y adaptador
```

**Navegación:** Lista → (tocar tarjeta) → Detalle → (regresar) → Lista.

## 3. Bocetos (sketches)
Bocetos digitales de baja fidelidad.

![Bocetos](docs/bocetos/bocetos.png)

## 4. Wireframes (esquemas estructurales)

![Wireframes](docs/wireframes/wireframes.png)

| Zona | Componente |
|---|---|
| Barra superior | `MaterialToolbar` dentro de `AppBarLayout` (se oculta al desplazar) |
| Búsqueda | `TextInputLayout` |
| Filtros | 3 `Spinner` en tarjetas delineadas y `Chip` de filtro |
| Estado | Fecha de actualización y contador de resultados |
| Contenido | `SwipeRefreshLayout` + `RecyclerView` en cuadrícula |
| Detalle | Tarjeta de imagen, botones y `LinearProgressIndicator` por estadística |

## 5. Mockups (maquetado visual)
Son diseños de referencia, no capturas de la app.

![Mockups claro](docs/mockups/mockups_claro.png)
![Mockups color dinámico y oscuro](docs/mockups/mockups_dinamico_oscuro.png)

**Guía visual:** tipografía de la escala Material 3; tarjetas con radio de 20–28 dp; color de tarjeta según el tipo principal mezclado con `colorSurface`; color de respaldo `#B3261E` cuando no hay color dinámico.

## 6. Material 3 y Material You
- Tema `Theme.Material3.DayNight.NoActionBar`.
- `DynamicColors.applyToActivitiesIfAvailable(this)` en `PokeDexApp`: en Android 12+ la app toma los colores del fondo de pantalla.
- Componentes: `MaterialToolbar`, `TextInputLayout`, `MaterialCardView`, `Chip`, `MaterialButton`, `LinearProgressIndicator`.
- Ícono adaptable con capa monocromática (íconos temáticos).

## 7. Propuestas de mejora implementadas
Propuestas propias, comparadas contra una PokéDex básica (lista que se descarga en cada apertura).

### Mejora 1 — Interfaz
| Antes | Después |
|---|---|
| Lista plana de nombres | Cuadrícula de tarjetas con imagen, número y color por tipo |
| Columnas fijas | Columnas según el ancho de pantalla |
| Colores fijos | Material You y modo oscuro |
| Pantalla en blanco ante fallos | Progreso, estado vacío, "Reintentar" y "Limpiar filtros" |

Código: `activity_main.xml`, `item_pokemon.xml`, `PokemonAdapter.kt`, `UiUtils.kt`.

### Mejora 2 — Filtrado de búsquedas y llenado del Spinner
- Los Spinner de tipo y generación **se llenan con los datos del servidor guardados en Room**, no con listas escritas a mano, y muestran el conteo de cada opción.
- Búsqueda, tipo, generación, favoritos y orden **se combinan**.
- Espera de 250 ms al escribir (*debounce*).
- El filtrado es local: no genera peticiones adicionales.
- La selección se conserva al girar la pantalla (ViewModel).

```kotlin
val matchesQuery = when {
    query.isEmpty() -> true
    number != null -> p.id == number
    else -> normalize(p.name).contains(query)
}
```

Código: `PokemonFilter.kt`, `ListViewModel.kt`, `MainActivity.kt`.

### Mejora 3 — Caché y actualización de datos
| Dato | Dónde | Vigencia |
|---|---|---|
| Catálogo | Room | 24 horas |
| Detalle | Room | 7 días |
| Respuestas HTTP | OkHttp (20 MB) | Según encabezados del servidor |
| Imágenes | Coil en disco (100 MB) | Hasta llenar el espacio |
| Favoritos | Tabla independiente | Permanente |

- Primero se muestra lo guardado; si venció, se actualiza en segundo plano.
- Deslizar hacia abajo (o "Actualizar datos") revalida con el servidor (`Cache-Control: no-cache`).
- El catálogo se reemplaza en una **transacción**, solo si la descarga terminó completa.
- Sin conexión se conserva la copia anterior y se avisa al usuario.
- Máximo 4 peticiones simultáneas de tipos y generaciones.

Código: `PokemonRepository.kt`, `PokeDatabase.kt`, `PokeApi.kt`.

## 8. Capturas de la implementación
> **Pendiente:** guardar en `docs/capturas/` las capturas del emulador o celular con estos nombres.

| Archivo | Qué mostrar |
|---|---|
| `01_lista.png` | Lista principal |
| `02_spinner.png` | Spinner de tipo abierto, con conteos |
| `03_filtros.png` | Búsqueda y filtros combinados |
| `04_detalle.png` | Detalle con estadísticas |
| `05_offline.png` | Modo avión: aviso de caché |
| `06_material_you.png` | Otro fondo de pantalla (Android 12+) |
| `07_oscuro.png` | Tema oscuro |
| `08_horizontal.png` | Pantalla horizontal |

## 9. Instalación y ejecución
1. Clonar el repositorio.
2. Abrir la carpeta en Android Studio y esperar la sincronización de Gradle (JDK 17 o superior, SDK 35).
3. Ejecutar en un emulador o dispositivo con API 26+ (API 31+ para Material You).
4. La primera apertura necesita internet.

Pruebas unitarias: `./gradlew test`

## 10. Plan de pruebas

| # | Caso | Resultado esperado | Estado |
|---|---|---|---|
| 1 | Primera apertura con internet | Se llena la lista y los Spinner | Pendiente |
| 2 | Buscar `25` | Aparece Pikachu | Pendiente |
| 3 | Tipo Planta + Gen 1 | Solo coincidencias de ambos | Pendiente |
| 4 | Marcar favorito y activar el chip | Aparece en la lista | Pendiente |
| 5 | Modo avión y reabrir | La lista se muestra desde caché | Pendiente |
| 6 | Deslizar sin conexión | Aviso "Sin conexión", sin perder datos | Pendiente |
| 7 | Girar la pantalla | Se conservan los filtros | Pendiente |

## 11. Créditos
Datos: [PokéAPI](https://pokeapi.co). Imágenes: repositorio [PokeAPI/sprites](https://github.com/PokeAPI/sprites). Pokémon y sus nombres son marcas de sus propietarios; proyecto con fines exclusivamente educativos.
