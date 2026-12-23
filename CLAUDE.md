# CLAUDE.md: frontend

Las reglas de negocio, historias, arquitectura y convenciones de todo el sistema están en el repo hermano `project-docs`: lee su `CLAUDE.md` primero y trabaja una historia por rama y PR (flujo y definición de hecho allí).

Lo propio de este repo:
- El access token vive **solo en memoria**; nunca en `localStorage` ni `sessionStorage`. El refresh token es una cookie `HttpOnly` que maneja el navegador: el código no la lee ni guarda el `refreshToken` del JSON.
- Todas las llamadas a la API son del mismo origen (`/api/...`); en producción nginx las reenvía al gateway y en desarrollo lo hace el proxy de Vite.
- `npm test` ejecuta una sola pasada con cobertura (80 % de líneas, 70 % de ramas); la red se simula con MSW, nunca se llama a un servicio real.
