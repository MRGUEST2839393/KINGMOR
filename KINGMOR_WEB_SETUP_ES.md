# KINGMOR — versión web independiente

Esta versión usa el proyecto KINGMOR como única base. Conserva el servidor, las rutas y las funciones originales del proyecto, y aplica un tema visual monocromático negro, blanco y gris con bordes gruesos, sombras tipo cómic y detalles CSS dibujados. No depende de imágenes decorativas para el diseño.

## Requisitos
- Node.js 18 o superior
- PostgreSQL cuando se habiliten las funciones que lo requieren
- Variables de entorno para Discord OAuth y el bot, configuradas como secretos en el proveedor de hosting (no publiques tokens ni secretos)

## Instalar y ejecutar
```bash
npm install
npm start
```

Para revisar las pruebas:
```bash
npm test
```

Consulta `README.md`, `SECURITY.md` y `APPLY_SERVER_LIMITS.md` antes de desplegar. Las credenciales de Discord, la URL de base de datos y los secretos internos deben configurarse en el panel de variables del hosting, nunca dentro del código público.
