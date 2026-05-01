# AP Fácil Barrios – Plan de implementación (sin acceso a npm)

## Estado del workspace
- Repositorio vacío.
- No hay archivos de aplicación existentes.
- Intento de bootstrap automático con `create-next-app` bloqueado por acceso al registry (`403 Forbidden`).

## Estrategia por fases
1. **Scaffold base manual**
   - Crear estructura Next.js + TypeScript + Tailwind + App Router manualmente.
   - Configurar scripts de `npm` y archivos de configuración (`next.config`, `tsconfig`, `postcss`, `tailwind`).
2. **Modelo de dominio y persistencia**
   - Definir `prisma/schema.prisma` con entidades pedidas (Country, Quote, Customer, InsuredPerson, Payment, Policy, Document, ApiLog, ProductMapping).
   - Crear cliente Prisma y seed demo para country.
3. **Capa backend modular**
   - Crear `src/lib/sancor/*` con interfaces, cliente auth, API client configurable por env y modo mock/real.
   - Crear `quoteService`, `paymentService`, `issuanceService`, `documentService`, `productMapping`.
4. **API interna**
   - Exponer endpoints requeridos (`/api/health`, `/api/quote`, `/api/payment/*`, `/api/issue`, `/api/policy/*`, `/api/catalog/*`).
   - Validar inputs con Zod y loguear en ApiLog sanitizado.
5. **Frontend mobile-first (flujo completo)**
   - Home con 3 cards.
   - Configurador con sliders + debounce + preview/caché.
   - Wizard de datos (tomador/asegurado), resumen, pago, emisión y descarga de documento.
6. **Documentación y operación**
   - `.env.example`, `README.md`, `ARCHITECTURE.md`, `DEPLOYMENT.md`, `SANCOR_QUESTIONS.md`.
7. **Verificación local**
   - `npm run lint`, `npm run build`, smoke test de flujo mock.

## Bloqueo actual
No es posible descargar dependencias desde npm en este entorno por política de red/seguridad (403). Sin paquetes no se puede dejar una app funcional ejecutable localmente.

## Siguiente acción recomendada
- Reintentar en un entorno con acceso al registry (o con lockfile/vendor interno).
- En cuanto esté disponible npm, ejecutar la implementación por fases anteriores.
