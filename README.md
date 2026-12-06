
# Sistema de Gestión de Mercado Mayorista

Aplicación web para la gestión y consulta de información de un mercado mayorista. El frontend ofrece una interfaz diferenciada para visitantes, clientes, socios comerciales y administradores, conectándose con una API REST para consultar y gestionar los datos del sistema.

El proyecto está desarrollado con React, TypeScript y Material UI, utilizando Vite como herramienta de desarrollo y compilación.

## 📸 Capturas de pantalla

### Página principal

Portal público para explorar el mercado, consultar productos y acceder a las distintas secciones de la plataforma.

![Página principal](docs/screenshots/pagina-principal.png)

### Panel de administración

Interfaz de gestión y supervisión de la actividad del mercado, con indicadores, información de puestos, cuotas, pagos, usuarios e incidencias.

![Dashboard de administración](docs/screenshots/dashboard-admin.png)

### Panel del socio

Espacio privado para que los socios consulten sus puestos, cuotas, productos, incidencias y credencial QR.

![Dashboard del socio](docs/screenshots/dashboard-socio.png)

---

## ✨ Funcionalidades

### 🌐 Portal público y clientes

- Página principal con información general del mercado.
- Consulta del catálogo de productos y sus precios.
- Búsqueda de productos y filtrado por categorías.
- Visualización de ofertas y comparación de precios.
- Mapa interactivo para consultar la distribución de los puestos por bloques.
- Consulta del perfil de cada puesto y sus productos.
- Registro e inicio de sesión de clientes.
- Acceso al perfil del usuario.
- Sección de contacto.

### 🛠️ Administración

Panel privado para la gestión y supervisión del mercado.

- **Usuarios y roles:** administración de usuarios y gestión de roles.
- **Puestos comerciales:** registro, edición, consulta y gestión de estados de los puestos.
- **Categorías:** administración de categorías de puestos y productos.
- **Productos:** gestión del catálogo de productos.
- **Cuotas y pagos:** consulta y gestión de cuotas, pagos, historial y operaciones masivas.
- **Incidencias:** seguimiento, cambio de estado y asignación de responsables.
- **Credenciales QR:** gestión de credenciales QR.
- **Reportes:** consulta de información sobre morosidad, incidencias, ocupación del mercado y productos.

### 🧑‍💼 Panel del socio

Espacio privado destinado a los comerciantes registrados.

- Consulta de sus puestos asignados.
- Seguimiento de cuotas y estados de pago.
- Consulta y gestión de productos asociados a sus puestos.
- Control de visibilidad de productos en el directorio público.
- Registro y seguimiento de incidencias.
- Consulta de su credencial QR.

### 🔐 Autenticación y control de acceso

- Inicio de sesión para usuarios de la intranet y clientes.
- Registro de clientes.
- Recuperación y restablecimiento de contraseñas.
- Protección de rutas privadas.
- Control de acceso según el perfil del usuario.
- Gestión de sesión mediante tokens JWT.
- Detección de sesiones expiradas y cierre de sesión.

---

## 🧰 Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| React 18 | Construcción de interfaces |
| TypeScript | Tipado estático |
| Vite 5 | Desarrollo y compilación |
| Material UI 7 | Componentes y diseño visual |
| React Router 7 | Navegación y rutas |
| Axios | Comunicación con la API REST |
| React QR Code | Representación de credenciales QR |
| ESLint | Análisis estático del código |

---

## 🏗️ Estructura del proyecto

```text
src/
├── api/
│   ├── admin/          # Servicios de administración
│   ├── auth/           # Autenticación
│   ├── cliente/        # Servicios de clientes
│   ├── public/         # Consultas públicas
│   └── socio/          # Servicios del socio
│
├── app/
│   ├── guards/         # Protección de rutas
│   ├── listeners/      # Eventos de sesión
│   └── routes/         # Configuración de rutas
│
├── auth/               # Contexto y gestión de sesión
├── components/         # Componentes compartidos
├── features/
│   ├── admin/          # Módulo de administración
│   ├── auth/           # Pantallas de autenticación
│   ├── socio/          # Módulo del socio
│   └── store/          # Portal público
│
├── layouts/
│   ├── dashboard/      # Diseños de paneles privados
│   └── store/          # Diseño del portal público
│
└── main.tsx            # Punto de entrada
```

---

## ⚙️ Requisitos previos

- Node.js 18 o superior.
- npm.
- Git.
- Backend del sistema disponible para las operaciones que requieren conexión con el servidor.

## 🚀 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/jesuslink1/GestionMercadoMayorista-Front.git
```

### 2. Entrar en el proyecto

```bash
cd GestionMercadoMayorista-Front
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Configurar la conexión con el backend

Crear un archivo `.env.local` en la raíz del proyecto:

```env
VITE_API_BASE_URL=http://localhost:8080
```

La dirección debe corresponder a la URL donde se encuentre ejecutándose el backend.

### 5. Iniciar el entorno de desarrollo

```bash
npm run dev
```

Vite mostrará la dirección local para abrir la aplicación en el navegador.

---

## 🏗️ Compilación y calidad del código

Generar la versión de producción:

```bash
npm run build
```

Ejecutar el análisis de ESLint:

```bash
npm run lint
```

Previsualizar la compilación:

```bash
npm run preview
```

---

## 🔗 Repositorios relacionados

Este frontend forma parte del proyecto Sistema de Gestión de Mercado Mayorista y trabaja junto con su backend.

- **Frontend:** [GestionMercadoMayorista-Front](https://github.com/jesuslink1/GestionMercadoMayorista-Front)
- **Backend:** [GestionMercadoMayorista](https://github.com/jesuslink1/GestionMercadoMayorista)

---

## 📝 Notas

- El frontend necesita conectarse al backend para utilizar las operaciones que dependen de datos del servidor.
- La URL de la API se configura mediante la variable `VITE_API_BASE_URL`.
- No incluir credenciales, tokens ni archivos de entorno privados en el repositorio.
- Las capturas de pantalla se encuentran en `docs/screenshots/`.

