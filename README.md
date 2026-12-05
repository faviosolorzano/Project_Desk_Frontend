# Project Desk · Frontend (web)

Interfaz web del sistema de gestión de tareas y proyectos **Project Desk** (DAWA · Laboratorio N.º 16).
La API (Express) está en su propio repositorio.

**Tecnologías:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · lucide-react · recharts · @dnd-kit/core

## Cómo se comunica con la API

```
Navegador → Next.js (servidor) → fetch con "Authorization: Bearer <token>" → Express → PostgreSQL
```

- Las páginas se arman en el **servidor de Next.js** (Server Components) y piden los datos a la API con `lib/api.ts → pedirApi()`.
- Los formularios usan **Server Actions** (`app/acciones/`), que también se ejecutan en el servidor.
- El token JWT se guarda en una **cookie HttpOnly**: el JavaScript del navegador no puede leerlo y el navegador nunca llama directo a Express.
- `proxy.ts` envía al login a quien entra sin sesión.

## Instalación y ejecución

Requiere Node.js 22.9 o superior y la API encendida.

```bash
npm install
```

1. (Opcional) Si la API no está en `http://localhost:4000`, copia `.env.example` como `.env.local` y cambia `API_URL`.
2. Inicia la web:
   ```bash
   npm run dev
   ```
3. Abre http://localhost:3000

### Usuarios de prueba (clave `Demo12345`)

`admin@projectdesk.com` (ADMIN) · `lider@projectdesk.com` (LIDER) · `maria@projectdesk.com` y `carlos@projectdesk.com` (MIEMBRO)

## Pantallas

| Pantalla | Quién la ve | Qué tiene |
|---|---|---|
| Panel | Todos | Indicadores, tareas por estado, avance por proyecto, próximas a vencer, carga por integrante |
| Proyectos | Todos | Proyectos con su avance, filtrados por estado. ADMIN y LÍDER crean proyectos |
| Módulo del proyecto | Miembros | Encabezado con el avance y pestañas **Tablero** (Kanban), **Equipo y progreso** y **Actividad** |
| Mis tareas | Todos | Tareas propias agrupadas por urgencia |
| Etiquetas | ADMIN y LÍDER | CRUD de etiquetas |
| Usuarios | ADMIN | Rol y activación de cuentas |
| Mi perfil | Todos | Nombre y contraseña |

## Estilo visual

Project Desk usa una **interfaz de productividad en tema claro**. El fondo gris frío y las tarjetas blancas dan jerarquía a los proyectos, al tablero Kanban y a los indicadores. El índigo destaca las acciones principales, como **Nuevo proyecto** y **Crear cuenta**, y señala la sección activa en la navegación.

| Color | Referencia | Uso en la interfaz |
|---|---|---|
| Slate | `#F3F8FE` · `#D1D7E1` · `#21242B` | Fondo general, bordes y texto principal. |
| Indigo | `#3646CF` | Botones principales, navegación activa y acento de marca. |
| Sky | `#4C93C9` | Trabajo en curso y barras de avance parcial. |
| Sage | `#6F8A6B` | Tareas hechas, proyectos finalizados y avance completo. |
| Amber | `#E0A23B` | Prioridad media y avisos de plazo. |
| Crimson | `#C13B3A` | Prioridad alta, vencimientos, errores y acciones destructivas. |
| Coral | `#E2664C` | Acento secundario para administración, actividad de miembros y etiquetas. |

Los valores de la tabla representan cada familia. Los componentes aplican tonos claros u oscuros de la misma escala según el fondo y el texto. Los estados también se muestran con nombres en las insignias, y las barras de avance se acompañan de porcentajes o recuentos.

- **Tipografía e iconos.** Inter para la interfaz y Lucide para las acciones e indicadores.
- **Componentes.** Tarjetas blancas, bordes discretos, esquinas redondeadas y botones compartidos. La navegación superior se adapta a pantallas pequeñas.
- **Mantenimiento.** Las escalas están en [`app/globals.css`](app/globals.css), las variantes de botón en [`estilosBoton.ts`](components/ui/estilosBoton.ts) y los colores de estados, prioridades y roles en [`lib/formato.ts`](lib/formato.ts).

Referencia cromática. [Paletas de Volkan](https://x.com/volkanakielle/status/2127090722142892328)

## Estructura

| Carpeta | Contenido |
|---|---|
| `app/(publico)/` | Login y registro |
| `app/(app)/` | Páginas con sesión (barra superior) |
| `app/acciones/` | Server Actions que llaman a la API |
| `components/` | Componentes de la interfaz (`ui/` son los reutilizables) |
| `lib/` | Conexión con la API, sesión, tipos y formatos |

## Variable de entorno

| Variable | Uso |
|---|---|
| `API_URL` | URL de la API sin `/api` (por defecto `http://localhost:4000`). Solo la usa el servidor de Next.js |

## Tareas y reglas del equipo

Las tareas de cada integrante y las reglas obligatorias para trabajar en este repositorio están en [`ROADMAP.md`](ROADMAP.md).
