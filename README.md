# Bot de Telegram de BullTrade

Contesta los mensajes privados de tu cuenta, publica en tu canal y pasa las señales de TradingView.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/esparzaandres915-lgtm/Grupo-Trading)

## Instalarlo

1. Crea el bot en Telegram con @BotFather y guarda el token.
2. Toca el botón de arriba. Escribe el token en `BOT_TOKEN` y una contraseña inventada por ti en `CLAVE` (20 o más letras y números, sin espacios).
3. Abre la dirección de tu Worker, que termina en `.workers.dev`, pega tu clave y toca **Encender**.
4. Toca **Abrir mi bot en Telegram** y luego **Iniciar**. El bot te dice qué falta.

Nunca escribas el token ni la clave en este repositorio, porque es público.

## Cambiar precios, respuestas o mensajes

Están al comienzo de `src/index.js`, en "LO QUE CONTESTA EL BOT" y "LO QUE PUBLICA SOLO".
