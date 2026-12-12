# Amigos y grupo: implementación archivada

El usuario descartó la función el 2026-10-24 y borró la rama de código. La
implementación completa se conserva en `implementation.patch`, en esta misma
carpeta, por si se retoma.

## Qué contiene

Es el commit `586a8ac` ("Add Epic Games friends page and party status card"),
creado sobre `main` en `96a46d8` y exportado con `git format-patch`. Hace lo
que describe `SPEC.md`:

- Una página de amigos de Epic en Gestión de cuenta, con cuatro pestañas,
  búsqueda, acciones por fila y acciones masivas con confirmación. La lista
  está virtualizada.
- Una tarjeta de estado del grupo en `/stw-operations/party` con estado,
  reintento cada 10 s, promover, expulsar (detrás de `partyKick`),
  privacidad y "arreglar invitación".
- 20 tests en `src/lib/parsers/friends.test.ts` y `party-info.test.ts`.

El parche no menciona a GLOW ni incluye `docs/features`.

## Estado al archivarlo

- Verificado: `npm test` (62 tests), `npm run lint`, `tsc` (410 errores en
  los mismos 20 archivos que la base), `npx electron-forge package` y el
  preview de Vite con Chromium y 5.000 amigos generados (14–19 filas en el
  DOM y unos 90 ms por cambio de pestaña).
- **Sin probar contra Epic.** Los endpoints del resumen de amigos, bloquear
  y desbloquear, promover y el PATCH de privacidad salen de `fnbr`, no de
  código de Aerial que ya funcione.
- El 2026-10-24, el parche aplicaba sin conflictos sobre `main` (`af0ea86`).

## Cambios en `main` desde entonces

- La sincronización con Ciensprog 1.14.2 (PR ImPixeluwu/Aerial-Launcher#8)
  quitó `src/config/constants/feature-availability.ts`. El parche lo usa
  (`stwFeatureAvailability.partyKick`) en `src/kernel/core/party-info.ts` y
  en `src/routes/stw-operations/party/-party-status.tsx`. Al retomarlo, quita
  esas comprobaciones.
- Ciensprog 1.14 trae Friends Management (en Gestión de cuenta) y Account
  Inspector, que se solapan con la página de amigos del parche. En la 1.14.3,
  Friends Management tiene acciones por amigo, un panel por jugador y un
  buscador.
- React, Tailwind, Mantine, zod y zustand cambiaron de versión (§6 de
  `docs/features/README.md`). Habrá conflictos y errores de tipos que
  resolver.

## Cómo recuperarlo

```
git fetch origin main notes/features
git checkout -b <rama> origin/main
git show origin/notes/features:docs/features/friends-party/implementation.patch > /tmp/friends-party.patch
git am --3way /tmp/friends-party.patch
```

Si `git am` encuentra conflictos, resuélvelos y continúa con
`git am --continue`. Después repite la verificación de la §6 de
`docs/features/README.md`. Antes de abrir el PR, cambia el autor del commit
si hace falta.
