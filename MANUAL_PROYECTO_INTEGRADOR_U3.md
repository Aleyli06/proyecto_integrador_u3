# MANUAL DE DESARROLLO
# CRUD DE TAREAS CON VUE.JS Y VUETIFY

---

## PORTADA

**Proyecto Integrador - Unidad 3**

**CRUD de Tareas - Desarrollo Web con Vue.js**

**Autor:** Aleyli Vazquez Aragon  
**Matrícula:** 22680317  
**Institución:** [Nombre de la Institución]  
**Fecha:** Noviembre 2025

---

## ÍNDICE

1. [Introducción](#introducción)
2. [Desarrollo](#desarrollo)
   - 2.1 [Desarrollo de Interfaz Gráfica](#21-desarrollo-de-interfaz-gráfica)
   - 2.2 [Instalación y Configuración de Wireframe Base](#22-instalación-y-configuración-de-wireframe-base)
   - 2.3 [Configuración de Rutas](#23-configuración-de-rutas)
   - 2.4 [Lista de Tareas](#24-lista-de-tareas)
   - 2.5 [Alta de Tarea](#25-alta-de-tarea)
   - 2.6 [Eliminación de Tarea](#26-eliminación-de-tarea)
   - 2.7 [Modificación de Tarea](#27-modificación-de-tarea)
   - 2.8 [Build y Despliegue en Netlify](#28-build-y-despliegue-en-netlify)
3. [Conclusión](#conclusión)
4. [Bibliografía](#bibliografía)

---

## 1. INTRODUCCIÓN

El presente manual documenta el proceso completo de desarrollo de una aplicación web CRUD (Create, Read, Update, Delete) para la gestión de tareas, implementada con Vue.js 2 y el framework de componentes Vuetify. Este proyecto integrador corresponde a la Unidad 3 del curso de Desarrollo Web.

### Objetivos del Proyecto

- Implementar una aplicación web funcional con operaciones CRUD completas
- Utilizar Vue.js como framework JavaScript progresivo
- Aplicar Vuetify para la construcción de una interfaz Material Design
- Configurar un sistema de enrutamiento con Vue Router
- Desplegar la aplicación en un servicio de hosting (Netlify)

### Tecnologías Utilizadas

- **Vue.js 2.6.14**: Framework progresivo de JavaScript
- **Vuetify 2.6.0**: Framework de componentes Material Design
- **Vue Router 3.5.1**: Sistema de enrutamiento oficial de Vue
- **Vuex 3.6.2**: Gestión de estado centralizada
- **Vue CLI 5.0.0**: Herramienta de scaffolding y build

---

## 2. DESARROLLO

### 2.1 Desarrollo de Interfaz Gráfica

La interfaz gráfica se diseñó siguiendo los principios de Material Design mediante Vuetify, garantizando una experiencia de usuario moderna y responsive.

#### Estructura Base de la Aplicación

El archivo `App.vue` contiene la estructura principal de la aplicación, que incluye:

**Componentes principales:**
1. **Navigation Drawer**: Menú lateral desplegable
2. **App Bar**: Barra de navegación superior
3. **Main Content Area**: Área de contenido principal con router-view

**Código de App.vue:**

```vue
<template>
  <v-app id="inspire">
    <v-navigation-drawer
      v-model="drawer"
      app
    >
      <v-list-item>
        <v-list-item-content>
          <v-list-item-title class="text-h6">
            Application
          </v-list-item-title>
          <v-list-item-subtitle>
            subtext
          </v-list-item-subtitle>
        </v-list-item-content>
      </v-list-item>

      <v-divider></v-divider>

      <v-list dense nav>
        <v-list-item
          v-for="item in items"
          :key="item.title"
          :to="item.to"
          link
        >
          <v-list-item-icon>
            <v-icon>{{ item.icon }}</v-icon>
          </v-list-item-icon>
          <v-list-item-content>
            <v-list-item-title>{{ item.title }}</v-list-item-title>
          </v-list-item-content>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar app>
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
      <v-toolbar-title>Aleyli Vazquez Aragon 22680317</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <router-view></router-view>
    </v-main>
  </v-app>
</template>

<script>
export default {
  data: () => ({
    drawer: null,
    items: [
      { title: 'Dashboard', icon: 'mdi-view-dashboard', to: '/' },
      { title: 'Photos', icon: 'mdi-image', to: '/photos' },
      { title: 'About', icon: 'mdi-help-box', to: '/about' },
      { title: 'pagina1', icon: 'mdi-help-box', to: '/pagina1' }
    ],
  }),
}
</script>
```

#### Características de la Interfaz

- **Diseño Responsive**: Se adapta a diferentes tamaños de pantalla
- **Material Design Icons**: Utiliza MDI para iconografía consistente
- **Navegación Intuitiva**: Menu drawer con enlaces claros
- **Toolbar Personalizado**: Identifica al autor del proyecto

---

### 2.2 Instalación y Configuración de Wireframe Base

#### Instalación del Proyecto

1. **Crear proyecto Vue con CLI:**
```bash
vue create desarrollo-web
```

2. **Seleccionar características:**
   - Babel
   - Router
   - Vuex
   - CSS Pre-processors (Sass/SCSS)

3. **Instalar Vuetify:**
```bash
vue add vuetify
```

#### Configuración de package.json

```json
{
  "name": "desarrollo-web",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "serve": "vue-cli-service serve",
    "build": "vue-cli-service build"
  },
  "dependencies": {
    "core-js": "^3.8.3",
    "vue": "^2.6.14",
    "vue-router": "^3.5.1",
    "vuetify": "^2.6.0",
    "vuex": "^3.6.2"
  },
  "devDependencies": {
    "@vue/cli-plugin-babel": "~5.0.0",
    "@vue/cli-plugin-router": "~5.0.0",
    "@vue/cli-plugin-vuex": "~5.0.0",
    "@vue/cli-service": "~5.0.0",
    "sass": "^1.32.7",
    "sass-loader": "^12.0.0",
    "vue-cli-plugin-vuetify": "^2.5.8",
    "vue-template-compiler": "^2.6.14",
    "vuetify-loader": "^1.7.0"
  }
}
```

#### Comandos de Desarrollo

**Instalación de dependencias:**
```bash
npm install
```

**Servidor de desarrollo:**
```bash
npm run serve
```

**Build de producción:**
```bash
npm run build
```

---

### 2.3 Configuración de Rutas

Vue Router permite la navegación entre diferentes vistas sin recargar la página (SPA - Single Page Application).

#### Archivo router/index.js

```javascript
import Vue from 'vue'
import VueRouter from 'vue-router'
import HomeView from '../views/HomeView.vue'

Vue.use(VueRouter)

const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/about',
    name: 'about',
    component: () => import('../views/AboutView.vue')
  },
  {
    path: '/pagina1',
    name: 'pagina1',
    component: () => import('../views/pagina1vue.vue')
  }
]

const router = new VueRouter({
  mode: 'history',
  base: process.env.BASE_URL,
  routes
})

export default router
```

#### Características de Enrutamiento

- **Mode History**: URLs limpias sin hash (#)
- **Lazy Loading**: Carga perezosa de componentes para optimización
- **Code Splitting**: Chunks separados por ruta

---

### 2.4 Lista de Tareas

La vista principal (`HomeView.vue`) muestra la lista completa de tareas con su estado actual.

#### Estructura de Datos

```javascript
data() {
  return {
    tareas: [
      { id: 1, titulo: "Levantarse", hecho: false },
      { id: 2, titulo: "Desayunar", hecho: false },
      { id: 3, titulo: "Ir a la escuela", hecho: false }
    ],
    nuevoTituloTarea: '',
    editandoId: null
  }
}
```

#### Template de Lista

```vue
<v-list flat>
  <div 
    v-for="tarea in tareas"
    :key="tarea.id"
  >
    <v-list-item 
      @click="TareaHecho(tarea.id)"
      :class="{ 'red lighten-5' : tarea.hecho }"
    >
      <template v-slot:default>
        <v-list-item-action>
          <v-checkbox
            :input-value="tarea.hecho"
            color="primary"
          ></v-checkbox>
        </v-list-item-action>

        <v-list-item-content>
          <v-list-item-title
            :class="{'text-decoration-line-through': tarea.hecho}"
          >
            {{ tarea.titulo }}
          </v-list-item-title>
        </v-list-item-content>

        <v-list-item-action>
          <v-btn 
            icon
            @click.stop="BorrarTarea(tarea.id)"
          >
            <v-icon color="red lighten-1">mdi-delete</v-icon>
          </v-btn>
        </v-list-item-action>

        <v-list-item-action>
          <v-btn 
            icon
            @click.stop="EditarTarea(tarea.id)"
          >
            <v-icon color="blue lighten-1">mdi-pencil</v-icon>
          </v-btn>
        </v-list-item-action>
      </template>
    </v-list-item>
  </div>
</v-list>
```

#### Funcionalidad de Marcado

```javascript
TareaHecho(id) {
  const tarea = this.tareas.find(t => t.id === id)
  if (tarea) tarea.hecho = !tarea.hecho
}
```

**Características:**
- Toggle del estado de completado
- Cambio visual inmediato (clase CSS condicional)
- Tachado de texto para tareas completadas

---

### 2.5 Alta de Tarea

El componente de entrada permite agregar nuevas tareas a la lista.

#### Campo de Entrada

```vue
<v-text-field
  v-model="nuevoTituloTarea"
  @click:append="agregarTarea"
  @keyup.enter="agregarTarea"
  class="pa-3"
  outlined
  hide-details
  clearable
  :label="editandoId ? 'Editando tarea' : 'Nueva tarea'"
  :append-icon="editandoId ? 'mdi-content-save' : 'mdi-plus'"
></v-text-field>
```

#### Método de Agregar

```javascript
agregarTarea() {
  if (!this.nuevoTituloTarea.trim()) return

  // Si estamos editando una tarea, actualiza su título
  if (this.editandoId !== null) {
    const tarea = this.tareas.find(t => t.id === this.editandoId)
    if (tarea) tarea.titulo = this.nuevoTituloTarea.trim()
    this.editandoId = null
    this.nuevoTituloTarea = ''
    return
  }

  // Si no, agrega una nueva tarea
  const nTarea = {
    id: Date.now(),
    titulo: this.nuevoTituloTarea.trim(),
    hecho: false
  }

  this.tareas.push(nTarea)
  this.nuevoTituloTarea = ''
}
```

**Características:**
- Validación de entrada (no permite espacios vacíos)
- Generación de ID único con timestamp
- Limpieza automática del campo después de agregar
- Soporte para Enter key

---

### 2.6 Eliminación de Tarea

La funcionalidad de eliminar permite remover tareas de la lista con confirmación.

#### Método de Eliminación

```javascript
BorrarTarea(id) {
  if (confirm("Deseas eliminar el registro?")) {
    this.tareas = this.tareas.filter(t => t.id !== id)
  }
}
```

#### Botón de Eliminación

```vue
<v-btn 
  icon
  @click.stop="BorrarTarea(tarea.id)"
>
  <v-icon color="red lighten-1">mdi-delete</v-icon>
</v-btn>
```

**Características:**
- Confirmación antes de eliminar (previene eliminaciones accidentales)
- Uso de filter para crear un nuevo array sin la tarea eliminada
- Event modifier `.stop` para prevenir propagación del click
- Icono visual claro (mdi-delete en rojo)

---

### 2.7 Modificación de Tarea

La edición de tareas permite modificar el título de una tarea existente.

#### Método de Edición

```javascript
EditarTarea(id) {
  const tarea = this.tareas.find(t => t.id === id)
  if (tarea) {
    this.nuevoTituloTarea = tarea.titulo
    this.editandoId = id
  }
}
```

#### Flujo de Edición

1. **Activar modo edición**: Click en icono de lápiz
2. **Cargar datos**: El título de la tarea se carga en el campo de entrada
3. **Modificar**: Usuario edita el texto
4. **Guardar**: Click en icono de guardar o Enter
5. **Actualizar**: El método `agregarTarea` detecta el modo edición y actualiza

```javascript
// Dentro de agregarTarea()
if (this.editandoId !== null) {
  const tarea = this.tareas.find(t => t.id === this.editandoId)
  if (tarea) tarea.titulo = this.nuevoTituloTarea.trim()
  this.editandoId = null
  this.nuevoTituloTarea = ''
  return
}
```

#### Botón de Edición

```vue
<v-btn 
  icon
  @click.stop="EditarTarea(tarea.id)"
>
  <v-icon color="blue lighten-1">mdi-pencil</v-icon>
</v-btn>
```

**Características:**
- Reutiliza el campo de entrada principal
- Feedback visual (cambio de label e icono)
- No crea duplicados
- Cancela fácilmente limpiando el campo

---

### 2.8 Build y Despliegue en Netlify

#### Proceso de Build

**1. Construir la aplicación para producción:**
```bash
npm run build
```

Este comando genera una carpeta `dist/` con los archivos optimizados:
- HTML minificado
- CSS compilado y optimizado
- JavaScript transpilado y minificado
- Assets optimizados

**2. Estructura del directorio dist:**
```
dist/
├── css/
├── js/
├── img/
├── favicon.ico
└── index.html
```

#### Configuración de Build

**Archivo vue.config.js (si es necesario):**
```javascript
module.exports = {
  publicPath: process.env.NODE_ENV === 'production'
    ? '/'
    : '/',
  outputDir: 'dist',
  assetsDir: 'assets',
}
```

#### Despliegue en Netlify

**Opción 1: Despliegue Manual (Drag & Drop)**

1. Ir a [https://app.netlify.com/](https://app.netlify.com/)
2. Iniciar sesión o crear cuenta
3. Click en "Add new site" → "Deploy manually"
4. Arrastrar la carpeta `dist/` al área de despliegue
5. Esperar a que termine el proceso
6. Netlify asigna una URL automática (ej: `random-name-123.netlify.app`)

**Opción 2: Despliegue desde GitHub**

1. Subir código a GitHub
2. En Netlify: "Add new site" → "Import an existing project"
3. Conectar con GitHub y seleccionar el repositorio
4. Configurar build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
5. Click en "Deploy site"

**Configuración para Vue Router (History Mode):**

Crear archivo `netlify.toml` en la raíz del proyecto:

```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

Este archivo asegura que todas las rutas sean manejadas correctamente por Vue Router.

#### Configuración de Dominio Personalizado (Opcional)

1. En el dashboard de Netlify, ir a "Domain settings"
2. Click en "Add custom domain"
3. Ingresar el dominio deseado
4. Configurar DNS según las instrucciones

#### Monitoreo y Actualizaciones

**Actualizaciones automáticas:**
- Con GitHub conectado, cada push a la rama principal dispara un nuevo deploy
- Los deploys fallidos no afectan la versión en producción
- Historial completo de deploys disponible

**Logs de build:**
- Accesibles desde el dashboard
- Ayudan a diagnosticar problemas
- Muestran tiempo de build y errores

---

## 3. CONCLUSIÓN

El desarrollo de este proyecto CRUD de tareas ha permitido aplicar conocimientos fundamentales de desarrollo web moderno utilizando Vue.js y Vuetify. Se implementaron exitosamente las cuatro operaciones básicas de gestión de datos:

### Logros Alcanzados

1. **Interfaz de Usuario Moderna**: Implementación de Material Design a través de Vuetify, proporcionando una experiencia visual atractiva y funcional.

2. **Funcionalidad CRUD Completa**:
   - **Create**: Agregar nuevas tareas con validación
   - **Read**: Visualizar lista de tareas con estado
   - **Update**: Editar tareas existentes
   - **Delete**: Eliminar tareas con confirmación

3. **Enrutamiento Dinámico**: Configuración de múltiples vistas con Vue Router utilizando modo history y lazy loading.

4. **Despliegue Exitoso**: Aplicación disponible en línea a través de Netlify con configuración optimizada.

### Aprendizajes Clave

- **Vue.js**: Comprensión de componentes, directivas, eventos y reactividad
- **Gestión de Estado**: Manejo de datos locales con data() y methods
- **Material Design**: Implementación de principios de diseño con Vuetify
- **DevOps Básico**: Proceso de build y despliegue continuo

### Posibles Mejoras Futuras

1. Implementar persistencia de datos con LocalStorage o base de datos
2. Agregar autenticación de usuarios
3. Incluir filtros y búsqueda de tareas
4. Agregar categorías o etiquetas a las tareas
5. Implementar fechas de vencimiento y notificaciones
6. Migrar a Vue 3 con Composition API
7. Agregar pruebas unitarias y e2e

Este proyecto sienta las bases para aplicaciones web más complejas y demuestra la viabilidad de las tecnologías modernas de frontend para crear soluciones prácticas y escalables.

---

## 4. BIBLIOGRAFÍA

Vue.js. (2023). *Introduction — Vue.js*. https://v2.vuejs.org/v2/guide/

Vuetify. (2023). *Introduction — Vuetify*. https://v2.vuetifyjs.com/en/introduction/why-vuetify/

Vue Router. (2023). *Getting Started | Vue Router*. https://v3.router.vuejs.org/guide/

Netlify. (2023). *Netlify Documentation*. https://docs.netlify.com/

Mozilla Developer Network. (2023). *JavaScript | MDN*. https://developer.mozilla.org/en-US/docs/Web/JavaScript

Vue CLI. (2023). *Vue CLI | Guide*. https://cli.vuejs.org/guide/

Material Design. (2023). *Introduction - Material Design*. https://m2.material.io/design/introduction

GitHub. (2023). *GitHub Docs*. https://docs.github.com/

W3C. (2023). *HTML: HyperText Markup Language*. https://www.w3.org/html/

ECMA International. (2023). *ECMAScript Language Specification*. https://www.ecma-international.org/publications-and-standards/standards/ecma-262/

---

**Nota:** Este manual fue elaborado con fines educativos como parte del Proyecto Integrador de la Unidad 3. El código fuente completo está disponible en: https://github.com/Aleyli06/proyecto_integrador_u3
