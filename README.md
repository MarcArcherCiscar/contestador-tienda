# Contestador para tiendas online

Tus clientes llaman, preguntan por su pedido y el contestador les dice cómo va. Si hace falta una persona, le pasa la llamada con los datos delante.

**[Escuchar un ejemplo](https://contestador-tienda.marcarcher.dev)**

[![Una tienda de noche con el teléfono en el mostrador](portada.jpg)](https://contestador-tienda.marcarcher.dev)

## Qué hay en este repositorio

La web de presentación, ya compilada. Reproduce dos llamadas de ejemplo, grabadas con voces sintéticas y pedidos inventados:

- **Una llamada normal:** el cliente pregunta por su pedido y se entera de que le llega hoy.
- **Una con un problema:** el pedido tiene una incidencia y la llamada pasa a una persona.

El código del contestador no está aquí. Funciona como prototipo, con llamadas desde el navegador y una tienda de prueba. Para usarlo en una tienda real hay que conectarlo a sus pedidos y a un número de teléfono.

## Cómo funciona el contestador

| Paso | Herramienta |
|---|---|
| Lleva la voz en tiempo real | LiveKit |
| Detecta cuándo has terminado de hablar | Silero VAD |
| Pasa la voz a texto | Whisper |
| Entiende qué quiere quien llama | Qwen3 |
| Busca el pedido y decide la respuesta | TypeScript |
| Pasa la respuesta a voz | Qwen3-TTS |

- **La IA no redacta las respuestas.** Solo identifica qué quiere el cliente. El estado del pedido sale de los datos de la tienda.
- **Protege los pedidos.** Deben coincidir el número de pedido y el código postal. Si no coinciden, no dice cuál falla.
- **Avisa de que es automático** al descolgar.
- **Se le puede interrumpir.** Si el cliente habla, se calla y escucha.

La tienda en 3D está hecha con [three.js](https://threejs.org) y la letra es [Red Hat Display](https://github.com/RedHatOfficial/RedHatFont).

## Contacto

Soy Marc Archer, desarrollador. Si quieres algo así en tu tienda, escríbeme a [hola@marcarcher.dev](mailto:hola@marcarcher.dev).
