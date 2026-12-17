# Votación con QR

Crea una encuesta, enseña el código QR y la gente vota desde el móvil. La votación dura el tiempo elegido (2 minutos por defecto) con fuegos artificiales y confeti, y al final se anuncia la opción ganadora.

Los votos se comparten entre móviles a través de [ntfy.sh](https://ntfy.sh), un servicio público y gratuito: cada encuesta usa un canal con nombre aleatorio. Los mensajes se guardan unas 12 horas.

El código QR se genera con [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT, Kazuhiko Arase).
