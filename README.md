# Tienda de impresoras

**Comercio electrónico para explorar impresoras, gestionar un carrito y administrar productos y pedidos.**

Proyecto web con una tienda pública y un panel administrativo. Reúne catálogo, marcas, categorías, cuentas de usuario, pedidos y generación de recibos PDF.

## Funcionalidades

- Catálogo con filtros, marcas, categorías y fichas de producto.
- Galería, especificaciones, reseñas y disponibilidad de stock.
- Carrito y flujo de checkout.
- Registro e inicio de sesión de clientes.
- Administración de productos, imágenes, marcas, categorías y pedidos.
- Recibos PDF e integraciones configurables de correo y pagos.

Las integraciones externas requieren sus propias credenciales y configuración.

## Stack

| Capa | Tecnología |
| --- | --- |
| Aplicación | Next.js 16 · React 19 · TypeScript |
| Interfaz | Tailwind CSS · componentes de interfaz · Zustand |
| Datos | PostgreSQL en Neon · Prisma 7 |
| Autenticación | Auth.js / NextAuth |
| Documentos | React PDF |
| Servicios opcionales | Vercel Blob · Resend · PayPal |

## Ejecutar en desarrollo

Necesitas Node.js 22 o superior, npm y una base PostgreSQL de desarrollo en Neon.

```powershell
git clone https://github.com/ediviewpoint/tienda-impresoras.git
cd tienda-impresoras
npm ci
Copy-Item .env.example .env
```

Configura `.env` antes de continuar:

| Variable | Uso |
| --- | --- |
| `DATABASE_URL` | Conexión PostgreSQL compatible con el adaptador Neon de `lib/db.ts` |
| `AUTH_SECRET` | Secreto de autenticación propio del entorno |
| `ADMIN_EMAIL` | Correo autorizado para la administración |
| `NEXT_PUBLIC_SITE_URL` | Origen de la aplicación |

El resto de opciones está documentado en [`.env.example`](.env.example). Aunque la plantilla conserva una referencia antigua a SQLite, el esquema y el adaptador actuales utilizan **PostgreSQL / Neon**.

En una base de desarrollo nueva:

```powershell
npx prisma generate
npx prisma migrate deploy
npm run dev
```

Abre <http://localhost:3000>. El seed es opcional: revisa `prisma/seed.ts` y ejecútalo únicamente sobre una base de prueba con `npm run db:seed`.

## Estructura

- `app/`: tienda, cuentas, administración y rutas API.
- `components/`: interfaz, catálogo, checkout y documentos PDF.
- `lib/`: acceso a datos y utilidades compartidas.
- `prisma/`: esquema, migraciones y datos iniciales.
- `auth.ts`: configuración de autenticación.

## Verificación disponible

```bash
npm run lint
npm run build
```

Para revisar los datos en desarrollo: `npm run db:studio`. Las pruebas de pagos y correo deben realizarse con cuentas de sandbox y datos sintéticos.
