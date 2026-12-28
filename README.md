# BikeCare

![CI](https://github.com/KFPympex/BikeCare/actions/workflows/ci.yml/badge.svg)

PWA en español para dar mantenimiento a tu bicicleta, con un asistente de IA. El servidor usa Node sin framework y la
interfaz es JavaScript sin librerías.

## Funciones

- Guías de mantenimiento con recordatorios por kilómetros y por tiempo.
- **BikeAI:** responde dudas de mecánica usando los datos de tu bicicleta (modelo de Groq).
- Diagnóstico de fallas, checklist, herramientas e historial.
- Se instala en el dispositivo, con notificaciones push opcionales.
- Widget para Windows 11: ver [WIDGET-README.md](WIDGET-README.md).

## Instalación

Requiere Node 18 o superior.

```shell
npm install
cp .env.example .env           # y escribe tu GROQ_API_KEY
npm start                      # http://localhost:3000
```

Sin `GROQ_API_KEY` funciona todo menos BikeAI. Las demás variables están explicadas en `.env.example`.

## Pruebas

```shell
npm test
npm run test:coverage
```

GitHub Actions las ejecuta en cada push y pull request.

## API

| Método | Ruta | Qué hace |
| -- | -- | -- |
| GET | `/api/health` | Estado del servidor y modelo en uso |
| POST | `/api/chat` | Pregunta a BikeAI |
| GET | `/api/push/key` | Clave pública de las notificaciones |
| POST | `/api/push/subscribe` | Registra un dispositivo |
| POST | `/api/push/unsubscribe` | Da de baja un dispositivo |
| POST | `/api/push/send` | Envía un aviso. Requiere `Authorization: Bearer <PUSH_ADMIN_TOKEN>` |

## Estructura

```text
server.js         Servidor, API y archivos estáticos
push-service.js   Suscripciones y envío de notificaciones
public/           La PWA (app.js, data.js, reminders.js, sw.js)
tests/            Pruebas con Jest
```

## Seguridad

- La clave de Groq solo está en el servidor; el navegador nunca la recibe.
- `/api/chat` limita las peticiones por IP para proteger la cuota.
- `.env` y `data/` (suscripciones) no se suben al repositorio.
