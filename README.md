<p align="center">
  <img src="img/banner.png" alt="MiniMix: tu X-TOUCH MINI convertido en una mesa de volumen para el PC" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Camach0F/minimix-releases/releases/latest/download/MiniMix-Setup.exe">
    <img src="img/descargar.png" alt="Descargar MiniMix para Windows" width="300">
  </a>
  <br>
  <sub><b>De momento, solo para Windows</b> (10 u 11 de 64 bits) · Descarga gratuita · Se actualiza sola</sub>
  <br><br>
  <a href="https://camach0f.github.io/minimix-releases/">Página web</a> ·
  <a href="https://github.com/Camach0F/minimix-releases/releases">Versiones</a> ·
  <a href="#instalación">Instalación</a> ·
  <a href="#conectar-discord">Discord</a>
</p>

---

**MiniMix** convierte el Behringer X-TOUCH MINI en una mesa de volumen para Windows: cada encoder controla una app, un canal de audio o Discord, y las luces del aparato muestran cómo está cada uno.

## Qué hace

| | |
|---|---|
| 🎚️ **Volumen por app** | Una sola app o varias en el mismo encoder. |
| 🎧 **Canales de audio** | Cualquier salida o entrada de Windows, incluidos canales virtuales como los de SteelSeries Sonar. |
| 💬 **Discord** | Volumen de micrófono y de salida, silenciar y ensordecer. |
| 🔘 **Botones a tu gusto** | Silenciar, play/pausa, abrir apps, pulsar teclas, ejecutar comandos o cambiar la salida. Con nombre e icono propios. |
| 🧠 **Recuerda los volúmenes** | Al encender el PC los repone y las luces quedan como estaban. |
| 📏 **Fader de mesa** | De -∞ a +10: el 0 es el 80 % del volumen y el +10 el 100 %. |
| 🗂️ **Dos capas** | La A y la B del aparato, cada una con sus asignaciones. |

## Capturas

<p align="center">
  <img src="img/ventana.png" alt="Ventana principal con los encoders, los botones, el fader y el editor" width="100%">
  <br><sub>La ventana refleja el aparato y deja cambiar cualquier control.</sub>
</p>

<p align="center">
  <img src="img/botones.png" alt="Editor de un botón con el selector de iconos" width="100%">
  <br><sub>Cada botón tiene su acción, su nombre y su icono.</sub>
</p>

<p align="center">
  <img src="img/indicador.png" alt="Indicador de volumen en pantalla" width="320">
  <br><sub>Un indicador discreto, abajo en el centro, al tocar la mesa.</sub>
</p>

## Instalación

1. Descarga **MiniMix-Setup.exe** y ábrelo. Se instala solo para tu usuario, sin permisos de administrador.
2. El instalador no está firmado. Si aparece «Windows protegió su PC», pulsa **Más información** y **Ejecutar de todas formas**.
3. Conecta el X-TOUCH MINI por USB y cierra otros programas que lo usen.
4. Marca **Abrir al iniciar sesión** para que arranque con Windows. Al cerrar la ventana sigue funcionando junto al reloj.

## Conectar Discord

1. En [discord.com/developers](https://discord.com/developers/applications), crea o abre tu aplicación.
2. En **OAuth2**, añade `http://localhost` en **Redirects** y guarda.
3. En MiniMix pulsa **Discord…**, escribe el Client ID y el Client Secret y pulsa **Conectar**.

## Privacidad

MiniMix no graba audio ni envía estadísticas. Se conecta a GitHub para buscar actualizaciones y, si la configuras, a Discord. El acceso a Discord se guarda cifrado en tu PC.

---

<sub>Proyecto independiente, sin relación con Behringer, Microsoft, Discord ni SteelSeries. Las marcas son de sus dueños.</sub>
