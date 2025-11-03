# 🎮 Pokédex Interactiva - Integración API

## 📋 Descripción General

**Pokédex Interactiva** es una aplicación web moderna que utiliza la **PokeAPI** (API REST pública) para mostrar información detallada sobre Pokémon. La aplicación permite buscar Pokémon por nombre o ID, filtrar por tipo, y acceder a estadísticas completas, alturas, pesos y clasificación de tipos. La interfaz está diseñada con un esquema de colores rojo moderno y gradientes atractivos.

### Resumen Técnico (3-4 líneas)
Este proyecto integra la **PokeAPI (https://pokeapi.co/api/v2)** mediante solicitudes **HTTP GET** usando `fetch()` con **async/await**. Los datos se procesan en JavaScript vanilla y se insertan dinámicamente en el DOM utilizando `innerHTML` con template literals. La aplicación incluye autocompletado local, búsqueda en tiempo real, manejo de errores robusto y una interfaz responsiva con animaciones CSS modernas.

---

## 🚀 Características Principales

✅ **Búsqueda por nombre o ID** - Encuentra cualquier Pokémon rápidamente  
✅ **Autocompletado inteligente** - Sugerencias mientras escribes  
✅ **Filtrado por tipo** - Obtén Pokémon de tipos específicos (Fuego, Agua, Eléctrico)  
✅ **Pokémon aleatorio** - Descubre nuevos Pokémon al azar  
✅ **Estadísticas completas** - HP, Ataque, Defensa, Velocidad, etc.  
✅ **Interfaz responsiva** - Funciona en móvil, tablet y desktop  
✅ **Animaciones suaves** - Transiciones y efectos visuales modernos  
✅ **Manejo de errores** - Mensajes claros si algo falla  

---

## 📁 Estructura del Proyecto

```
apis/
├── index.html          # Archivo principal con HTML, CSS y JavaScript
├── fondo.jpg           # Imagen de fondo personalizada
└── README.md           # Este archivo
```

---

## 🔍 Explicación del Código JavaScript

### 1️⃣ **Dónde haces la solicitud (Fetch API)**

```javascript
// URL base de la API
const API_BASE_URL = 'https://pokeapi.co/api/v2';

// Función principal que realiza la solicitud
async function fetchPokemonData(pokemonNameOrId) {
    try {
        const searchTerm = pokemonNameOrId.toLowerCase().trim();
        
        // 🔴 AQUÍ: Realizamos la solicitud HTTP GET
        const response = await fetch(`${API_BASE_URL}/pokemon/${searchTerm}`);
        
        if (!response.ok) {
            throw new Error(`Error en la solicitud: ${response.status}`);
        }
        
        // Continuamos con el procesamiento...
    } catch (error) {
        console.error('Error:', error);
    }
}
```

**Explicación:**
- Usamos `fetch()` para hacer una solicitud **GET** a la API de Pokémon
- La URL se construye dinámicamente: `https://pokeapi.co/api/v2/pokemon/{nombre_o_id}`
- `await` espera a que la promesa se resuelva antes de continuar
- Validamos `response.ok` para asegurar que la solicitud fue exitosa (status 200-299)

---

### 2️⃣ **Cómo procesas la respuesta**

```javascript
async function fetchPokemonData(pokemonNameOrId) {
    try {
        const response = await fetch(`${API_BASE_URL}/pokemon/${searchTerm}`);
        
        if (!response.ok) throw new Error(`Error: ${response.status}`);
        
        // 🔴 AQUÍ: Procesamos la respuesta
        const pokemonData = await response.json();
        
        // Extraemos los datos que necesitamos
        const name = pokemonData.name;
        const id = pokemonData.id;
        const imageUrl = pokemonData.sprites.other['official-artwork'].front_default;
        const types = pokemonData.types.map(t => t.type.name);
        const height = (pokemonData.height / 10).toFixed(1); // Convertir a metros
        const weight = (pokemonData.weight / 10).toFixed(1); // Convertir a kg
        
        const stats = {
            hp: pokemonData.stats[0].base_stat,
            attack: pokemonData.stats[1].base_stat,
            defense: pokemonData.stats[2].base_stat,
            spAtk: pokemonData.stats[3].base_stat,
            spDef: pokemonData.stats[4].base_stat,
            speed: pokemonData.stats[5].base_stat
        };
        
        // Pasamos los datos a la siguiente función
        displayPokemonData(pokemonData);
        
    } catch (error) {
        handleError(error);
    }
}
```

**Explicación:**
- `await response.json()` convierte la respuesta en un objeto JavaScript
- Extraemos propiedades específicas del objeto JSON
- Convertimos unidades (altura y peso de decímetros/hectogramos a unidades métricas)
- Mapeamos el array de estadísticas a un objeto con nombres descriptivos
- Los datos se pasan a la función `displayPokemonData()` para ser mostrados

---

### 3️⃣ **Cómo insertas los datos en el DOM**

```javascript
function displayPokemonData(data) {
    const name = data.name;
    const id = data.id;
    const imageUrl = data.sprites.other['official-artwork'].front_default;
    const types = data.types.map(t => t.type.name);
    
    // Crear badges para los tipos
    const typeBadgesHTML = types.map(type => 
        `<span class="type-badge type-${type.toLowerCase()}">${type}</span>`
    ).join('');
    
    // 🔴 AQUÍ: Creamos HTML dinámico con template literals
    const htmlContent = `
        <img src="${imageUrl}" alt="${name}" class="pokemon-image">
        
        <div class="pokemon-info">
            <div class="pokemon-id">#${String(id).padStart(4, '0')}</div>
            <div class="pokemon-name">${name}</div>
            
            <div class="type-badges">
                ${typeBadgesHTML}
            </div>
            
            <div class="pokemon-stats">
                <div class="stat-item">
                    <span class="stat-label">HP</span>
                    <span class="stat-value">${stats.hp}</span>
                </div>
                <!-- Más estadísticas... -->
            </div>
        </div>
    `;
    
    // 🔴 AQUÍ: Insertamos el HTML en el DOM
    pokemonContainer.innerHTML = htmlContent;
}
```

**Explicación:**
- Utilizamos **template literals** (backticks y `${}`) para crear HTML dinámico
- El método `innerHTML` reemplaza el contenido anterior con el nuevo HTML
- Creamos elementos visuales (badges, estadísticas) usando bucles `map()`
- Todo se inserta en el contenedor con ID `#pokemonContainer`

**Ventajas de esta aproximación:**
- ✅ Código limpio y legible
- ✅ Fácil de mantener
- ✅ Renderización rápida
- ✅ Reusable para múltiples Pokémon

---

### 4️⃣ **Qué sucede si ocurre un error**

```javascript
async function fetchPokemonData(pokemonNameOrId) {
    try {
        // ... solicitud y procesamiento
        
    } catch (error) {
        // 🔴 AQUÍ: Manejo de errores
        console.error('Error al obtener datos del Pokémon:', error);
        
        // Mostrar mensaje de error al usuario
        if (error.message.includes('404')) {
            showError(`Pokémon "${pokemonNameOrId}" no encontrado.`);
        } else {
            showError('No se pudo cargar. Verifica tu conexión a internet.');
        }
        
        // Mostrar contenedor vacío
        pokemonContainer.innerHTML = '<p>No se cargó información</p>';
        
    } finally {
        // Se ejecuta SIEMPRE, haya error o no
        showLoading(false);
    }
}

function showError(message) {
    errorMessage.textContent = message;
    errorMessage.style.display = 'block';
}
```

**Explicación:**
- **try**: Contiene el código que puede fallar
- **catch**: Captura cualquier error (red, JSON inválido, 404, etc.)
- **finally**: Se ejecuta siempre, incluso si hay error (para ocultar el indicador de carga)
- Mostramos un **mensaje amigable** al usuario en lugar de errores técnicos
- Diferenciamos entre tipos de error (Pokémon no encontrado vs. problemas de conexión)

---

## 📊 Flujo Completo de la Aplicación

```
┌─────────────────────────────────────┐
│  Usuario escribe en el input        │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ filterPokemones() busca localmente  │
│ (sin hacer solicitud a la API)      │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ Mostrar sugerencias en lista        │
└──────────────┬──────────────────────┘
               │
     ┌─────────┴──────────┐
     │                    │
     ▼                    ▼
  Click o Enter    searchPokemon()
     │                    │
     └─────────┬──────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ showLoading(true)                   │
│ Mostrar spinner de carga            │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ fetch(`${API_BASE_URL}/pokemon/...`)│
│ Solicitud HTTP GET a la API         │
└──────────────┬──────────────────────┘
               │
        ┌──────┴──────┐
        │             │
        ▼             ▼
    Exitosa      Error (catch)
        │             │
        ▼             ▼
   response.json() showError()
        │             │
        ▼             ▼
 displayPokemonData() Mostrar mensaje
        │             │
        ▼             ▼
 innerHTML += ...  innerHTML = "Error"
        │             │
        └──────┬──────┘
               │
               ▼
        showLoading(false)
               │
               ▼
    ✅ Pokémon mostrado
```

---

## 🛠️ Funciones Principales Explicadas

### `fetchPokemonData(pokemonNameOrId)`
Función principal que realiza la solicitud a la API y maneja todo el flujo.

### `displayPokemonData(data)`
Toma los datos del Pokémon y crea el HTML dinámico para mostrarlo.

### `fetchRandomPokemon()`
Selecciona un Pokémon al azar de la lista local (sin hacer solicitud).

### `fetchPokemonByType(type)`
Solicita todos los Pokémon de un tipo específico y elige uno al azar.

### `filtrarPokemones(textoBusqueda)`
Busca en la lista local de Pokémon (búsqueda de cliente, muy rápida).

### `cargarTodosPokemones()`
Carga la lista completa de 1025 Pokémon una sola vez al inicio.

---

## 🎨 Esquema de Colores

El proyecto utiliza un **esquema rojo moderno**:

- **Rojo principal**: `#e74c3c` - Utilizado en títulos, botones y acentos
- **Rojo oscuro**: `#c0392b` - Utilizado en gradientes
- **Blanco**: `#ffffff` - Fondo de secciones
- **Gris**: `#666`, `#999` - Texto secundario

---

## 🌐 API Utilizada

### PokeAPI v2
- **URL Base**: `https://pokeapi.co/api/v2`
- **Documentación**: https://pokeapi.co/
- **Métodos utilizados**:
  - `GET /pokemon/{id|name}` - Obtener datos de un Pokémon específico
  - `GET /type/{type_name}` - Obtener Pokémon de un tipo específico
  - `GET /pokemon?limit=1025` - Obtener lista de todos los Pokémon

### Ejemplo de respuesta:
```json
{
  "id": 25,
  "name": "pikachu",
  "height": 4,
  "weight": 60,
  "types": [
    {
      "slot": 1,
      "type": {
        "name": "electric"
      }
    }
  ],
  "stats": [
    { "stat": { "name": "hp" }, "base_stat": 35 },
    { "stat": { "name": "attack" }, "base_stat": 55 },
    ...
  ],
  "sprites": {
    "other": {
      "official-artwork": {
        "front_default": "https://..."
      }
    }
  }
}
```

---

## 💻 Cómo Usar

### 1. **Abrir la aplicación**
Abre `index.html` en tu navegador web.

### 2. **Buscar un Pokémon por nombre**
- Escribe en el input (ej: "pikachu", "dragonite")
- Presiona Enter o haz clic en "🔍 Buscar"
- Verás las sugerencias mientras escribes

### 3. **Buscar por ID**
- Escribe el número (ej: "25" para Pikachu)
- Las sugerencias aparecerán automáticamente

### 4. **Obtener un Pokémon aleatorio**
- Haz clic en "🎲 Aleatorio"

### 5. **Filtrar por tipo**
- Haz clic en uno de los botones de tipo:
  - 🔥 Tipo Fuego
  - 💧 Tipo Agua
  - ⚡ Tipo Eléctrico

### 6. **Limpiar datos**
- Haz clic en "🗑️ Limpiar" para volver al estado inicial

---


## 🐛 Manejo de Errores

La aplicación maneja los siguientes casos:

| Error | Solución |
|-------|----------|
| **Pokémon no encontrado (404)** | Mensaje: "Pokémon no encontrado" |
| **Error de conexión** | Mensaje: "Verifica tu conexión a internet" |
| **Campo vacío** | Mensaje: "Por favor ingresa un nombre o ID" |
| **Respuesta inválida** | Mensaje amigable sin detalles técnicos |

---

## 📸 Capturas de Pantalla

### Contexto 1️⃣: Estado Inicial (Sin Pokémon)
**Descripción**: La aplicación al cargar por primera vez, sin ningún Pokémon seleccionado.

- ✅ Encabezado: "🎮 Pokédex Interactiva"
- ✅ Campo de búsqueda vacío
- ✅ Mensaje central: "Presiona un botón para cargar tu primer Pokémon"
- ✅ 5 botones disponibles: Aleatorio, Tipo Fuego, Tipo Agua, Tipo Eléctrico, Limpiar
- ✅ Fondo rojo con gradiente y imagen de Pokémon opaca de fondo
- ✅ Interfaz limpia y lista para usar

![Estado Inicial - Pokédex sin Pokémon](./context1.PNG)

---

### Contexto 2️⃣: Pokémon Aleatorio Cargado
**Descripción**: Después de hacer clic en el botón "🎲 Aleatorio", se carga un Pokémon aleatorio (en este caso, Cryogonal #0615).

- ✅ Imagen grande del Pokémon (Cryogonal) centrada
- ✅ ID formateado: **#0615**
- ✅ Nombre en rojo grande: **CRYOGONAL**
- ✅ Badge de tipo: **Ice** (en color cian)
- ✅ Tabla de estadísticas:
   - **HP** (Puntos de Salud): 80
  - **ATK** (Ataque): 50
  - **DEF** (Defensa): 50
  - **SP.ATK** (Ataque Especial): 105
  - **SP.DEF** (Defensa Especial): 135
  - **ALT** (Altura): 1.1m
  - **PESO** (Peso): 148.0kg
- ✅ Mensaje de éxito verde: "¡cryogonal cargado exitosamente!"
- ✅ Todos los botones funcionales para hacer nuevas búsquedas

![Pokémon Aleatorio - Cryogonal](./context2.png)

---

### Contexto 3️⃣: Búsqueda por Nombre con Autocompletado
**Descripción**: Usuario escribiendo "Pik" en el campo de búsqueda, mostrando las sugerencias inteligentes mientras escribe.

- ✅ Campo de búsqueda con texto: **"Pik"**
- ✅ Lista desplegable de sugerencias aparece automáticamente:
  - **pikachu** #25
  - **pikipek** #731
- ✅ Sugerencias resaltadas en color rojo
- ✅ Aún muestra el Pokémon anterior (Cryogonal) mientras escribes
- ✅ El usuario puede hacer clic en cualquier sugerencia para cargar ese Pokémon
- ✅ Sistema de autocompletado muy rápido (búsqueda local, sin solicitudes a API)

![Búsqueda por Nombre - Autocompletado](./context3.png)

---

### Características Visuales Principales

La interfaz utiliza un **esquema de colores rojo moderno** con:
- 🔴 **Rojo principal (#e74c3c)**: Títulos, botones, acentos
- 🔴 **Rojo oscuro (#c0392b)**: Gradientes de fondo
- ⚪ **Blanco**: Fondos de secciones
- 🎨 **Colores de tipo de Pokémon**: Cada tipo tiene su color específico

---

### Estados Funcionales

| Estado | Indicador | Acción |
|--------|-----------|--------|
| **Inicial** | Mensaje de bienvenida | Presiona un botón |
| **Cargando** | Spinner giratorio | Esperando datos de API |
| **Éxito** | Fondo verde | Pokémon cargado ✅ |
| **Error** | Fondo rojo | Algo salió mal ❌ |
| **Buscando** | Sugerencias aparecen | Escribe en el input |

---
### Flujo de Usuario Típico

```
Contexto 1 (Inicio)
    ↓
Usuario hace clic en "Aleatorio"
    ↓
⏳ Spinner giratorio (Cargando...)
    ↓
Contexto 2 (Pokémon cargado - Cryogonal #0615)
    ↓
Usuario escribe "Pik" en búsqueda
    ↓
Contexto 3 (Sugerencias aparecen)
    ↓
Usuario hace clic en "pikachu #25"
    ↓
⏳ Nueva solicitud a API (fetch Pikachu)
    ↓
Se carga Pikachu #0025 con datos
    ↓
Vuelta a estado similar a Contexto 2
    ↓
Usuario puede hacer nueva búsqueda
```




