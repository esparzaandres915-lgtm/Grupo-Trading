# Bot de Telegram de BullTrade

Contesta los mensajes privados de tu cuenta, publica en tu canal, programa mensajes y publica señales, tuyas (`/senal`) o de TradingView.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/esparzaandres915-lgtm/Grupo-Trading)

## Instalarlo

1. Crea el bot en Telegram con @BotFather y guarda el token.
2. Toca el botón de arriba. Escribe el token en `BOT_TOKEN` y una contraseña inventada por ti en `CLAVE` (20 o más letras y números, sin espacios).
3. Abre `https://TU-WORKER.workers.dev/activar?clave=TU-CLAVE`. Debe decir "Listo".
4. En Telegram, envíale al bot `/start TU-CLAVE`. Él te dice qué falta.

Nunca escribas el token ni la clave en este repositorio, porque es público.

## Cambiar precios, respuestas o mensajes

Están al comienzo de `src/index.js`, en "LO QUE CONTESTA EL BOT" y "LO QUE PUBLICA SOLO".

Las imágenes que acompañan los mensajes están en `imagenes/`. Para cambiar una, sube otra con el mismo nombre.

Los precios vienen de [xaus.com](https://xaus.com/api). Las fechas de noticias son de 2027 y salen de los calendarios oficiales de BLS, BEA, la Reserva Federal y el Banco Central Europeo.

## Formato de las alertas de TradingView

El bot reconoce estos textos y les pone emojis e imagen. Una alerta puede traer varios avisos, uno debajo de otro.

```
COMPRA XAUUSD            (o VENTA)
Tipo: RETROCESO
Entrada: 100
Stop loss: 98
TP1: 101                 (hasta TP4; también "TP1 (cierra la mitad): 101" y "Objetivo final: 104")

XAUUSD: tocó TP1 en 101  (hasta TP4; también "TP1 XAUUSD en 101. Cierra la mitad (entrada 100)")

CIERRE COMPRA XAUUSD de 100: tocó el stop loss en 98. Resultado -1.00R
```

Aviso antes de la señal, y qué mandar si al final no sale:

```
AVISO XAUUSD: posible COMPRA      (o "posible VENTA", o "posible señal")
Zona: 100 a 102
Atentos hasta las 10:30 (hora Colombia)

AVISO CANCELADO XAUUSD: el precio se alejó de la zona
```

El bot maneja dos canales. Reenvíale un mensaje de cada uno y elige cuál es: el gratis recibe los mensajes diarios y el VIP, las señales. Con `/senales privado`, `/senales vip` o `/senales canal` cambias a dónde van.

El VIP recibe además el plan del oro (6:45 a. m.) y el cierre del día (5:10 p. m.), de lunes a viernes, y una alerta 30 minutos antes de los datos de Estados Unidos. Se cambian en `PROGRAMA_VIP`. Con `/bienvenida` se publica y se fija la guía de los miembros.

El resultado de cada cierre publicado cuenta en el resumen del domingo.
