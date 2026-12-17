# Los Premios · votación con QR

Crea una encuesta, enseña el código QR y la gente vota desde el móvil. La votación dura el tiempo elegido (2 minutos por defecto) con fuegos artificiales y confeti, y al final se anuncia la opción ganadora.

Los votos se comparten entre móviles a través de [ntfy.sh](https://ntfy.sh), un servicio público y gratuito: cada encuesta usa un canal con nombre aleatorio. Los mensajes se guardan unas 12 horas.

El código QR se genera con [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT, Kazuhiko Arase).

## Créditos de los GIFs (Wikimedia Commons)

- `gifs/fuegos1.gif`: [Feuerwerks-gif.gif](https://commons.wikimedia.org/wiki/File:Feuerwerks-gif.gif), LZ6387, CC BY-SA 3.0
- `gifs/fuegos2.gif`: [Fuochi d'artificio.gif](https://commons.wikimedia.org/wiki/File:Fuochi_d%27artificio.gif), Cemg, CC BY-SA 3.0 (reducido)
- `gifs/fuegos3.gif`: [Porto (44737107710).gif](https://commons.wikimedia.org/wiki/File:Porto_(44737107710).gif), Sergei Gussev, CC BY 2.0
- `gifs/gato.gif`: [Animatedkitty.gif](https://commons.wikimedia.org/wiki/File:Animatedkitty.gif), Miranda, CC BY-SA 3.0

Los mensajes van por dos vías a la vez para que no se pierdan: ntfy.sh y un broker MQTT público (broker.emqx.io). La librería MQTT es [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.16.1 (MIT).
