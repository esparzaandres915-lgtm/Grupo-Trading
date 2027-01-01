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

Los resultados de inflación, empleo, PIB y tasas se leen de las páginas de esos mismos organismos y se publican solos en el VIP. El texto es fijo, no lo escribe la IA. Si el bot no entiende una cifra, no la publica y le avisa al dueño. `/noticias` muestra lo último de cada fuente, solo al dueño.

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

## Canal gratis y VIP

Reenvíale al bot un mensaje de cada canal y elige cuál es. Si es un grupo, agrégalo y escribe ahí `/conectar`. Con `/canales` ves si puede publicar en los dos.

- `/gratis`, `/vip` o `/ambos` y tu idea: la redacta y la publica ahí. Sin comando, te la muestra y eliges con un botón.
- `/programar vip mañana 6 pm ...`: igual, a una hora.
- `/senal compra oro 100 sl 98 tp 101 102`: te la muestra primero y eliges a dónde sale.
- `/senales privado`, `vip`, `gratis` o `ambos`: a dónde van las alertas de TradingView.

Lo que sale solo en cada uno está en `PROGRAMA` y `PROGRAMA_VIP`. Los textos del VIP, en `MENSAJES_VIP`, y las promociones del gratis, en `PROMOS`. Con `/bienvenida` se publica y se fija la guía de los miembros.

## Chats privados

Quien escribe VELA recibe el catálogo, la guía en PDF (`guia/`, o la que le mandes al bot) y un mensaje con botones. Lo que contesta cada botón está en `MENU_CLIENTE`. Pruébalo con `/probar vela`.

El resultado de cada cierre publicado cuenta en el resumen del domingo.
