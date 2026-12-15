<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Logotipo de Simple Chat Hub">
</p>

# Simple Chat Hub

**Pregunta una vez. Contrasta varias IA.**

[Sitio web](https://chathub.aipilot.cc/?lang=es) · [Preguntas frecuentes](https://chathub.aipilot.cc/faq?lang=es) · [Comentarios](https://chathub.aipilot.cc/feedback?lang=es) · [Historial de cambios](https://chathub.aipilot.cc/changelog?lang=es)

[English](README.md) · [简体中文](README_CN.md) · [繁體中文](README_TW.md) · **[Español](README_ES.md)** · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT_BR.md) · [日本語](README_JA.md) · [한국어](README_KO.md)

Simple Chat Hub reúne en paralelo, en una sola ventana, las webs de ChatGPT, Gemini, Claude, DeepSeek, Doubao, Kimi y otras plataformas de IA. Escribe tu pregunta una vez en la entrada común y todas las plataformas responden. Después usa Resumir respuestas: una IA lee todas las respuestas y te dice en qué coinciden, en qué difieren y cuál es la conclusión.

Usa la web de cada plataforma y las cuentas en las que ya has iniciado sesión. No necesitas clave API ni cuenta de Simple Chat Hub.

![Simple Chat Hub con ChatGPT, Gemini y DeepSeek respondiendo la misma pregunta de viaje en paralelo, y ChatGPT resumiendo las respuestas en la columna de resumen](screenshots/workspace-writing-es.png)

Interfaz real del producto

## Formas de usarlo

- **Aprender un concepto nuevo.** Lee varias explicaciones y ejemplos en paralelo y sigue preguntando donde mejor lo expliquen.
- **Investigar y revisar material.** Entrega el mismo material a varias IA y usa Resumir respuestas para ver en qué coinciden y qué falta por comprobar.
- **Resolver un problema técnico.** Compara distintos enfoques y profundiza en uno.

## Funciones

- **Una pregunta, respuestas en paralelo.** Envía la misma pregunta a todas las plataformas del espacio actual; las respuestas aparecen en paralelo en las páginas de cada plataforma. Adjunta archivos seleccionándolos, pegándolos o arrastrándolos.
- **Resumir respuestas.** Elige una plataforma para combinar todas las respuestas en una conclusión, las coincidencias, las discrepancias y lo que conviene tener en cuenta. Compara de forma anónima y sigue preguntando en el resumen.
- **Seguimiento por separado.** Cada plataforma conserva su propio contexto, así que puedes seguir preguntando en cualquiera de ellas.
- **Espacios por tarea.** Guarda combinaciones de plataformas para aprender, investigar o programar y cambia entre ellas con atajos. Hasta 8 columnas, varias pestañas por columna y ancho ajustable.
- **Biblioteca y optimización de prompts.** Inserta instrucciones guardadas con un clic y reescribe tu idea con más claridad.
- **Capturas largas.** Guarda una conversación completa de una plataforma como imagen larga para leerla en el ordenador o el móvil.
- **Conversaciones guardadas.** Guarda los enlaces de las conversaciones actuales, la distribución y el último resumen, y vuelve a abrirlos con un clic.
- **Enlaces de inicio.** Abre Hub con una pregunta desde Alfred, Raycast u otro lanzador, y envíala automáticamente o solo rellénala.
- **Más detalles.** Más de 30 plataformas de IA de todo el mundo integradas, además de webs personalizadas. Atajos configurables, temas claro y oscuro y 10 idiomas de interfaz.

## App de escritorio

Las mismas funciones que la extensión, y además:

- **Atajo global:** pulsa ⌥⇧Space (Alt+Shift+Space en Windows y Linux) desde cualquier aplicación para mostrarla u ocultarla.
- **Ventana propia:** sin pestañas del navegador; al cerrar la ventana, queda en espera en la barra de menús o en la bandeja del sistema.
- **Carga e inicio de sesión** La aplicación de escritorio abre cada sitio directamente, por lo que la carga y el inicio de sesión suelen ser más fiables.

[Descargar la app de escritorio (Windows / macOS / Linux)](https://chathub.aipilot.cc/?lang=es#download)

## Instalación

**App de escritorio** · Windows / macOS / Linux

[Descargar app](https://chathub.aipilot.cc/?lang=es#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

Los instaladores de macOS y Windows aún no están firmados con un certificado de desarrollador, y la versión de macOS tampoco ha sido notarizada por Apple. Al instalar o abrir la aplicación por primera vez, el sistema puede indicar que no puede verificar al desarrollador o al editor. Obtén los instaladores en la página oficial de descargas o en GitHub Releases de este proyecto. En macOS, abre el archivo DMG y mueve la app a Aplicaciones. Si se bloquea al abrirla por primera vez, asegúrate de confiar en el origen de la descarga y abre Ajustes del Sistema → Privacidad y seguridad. Desplázate hasta Seguridad y elige Abrir igualmente; confirma la apertura y autentícate si se solicita.

Instala la extensión desde la tienda oficial de tu navegador:

- [Chrome Web Store](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

Para instalarla sin conexión, descarga un paquete desde la [lista de archivos del repositorio](https://github.com/jackyr/simple-chat-hub-extension): `.crx.zip` para Chrome / Edge o `.xpi.zip` para Firefox. Descomprime el archivo antes de instalarlo. La instalación manual depende de las restricciones del navegador y del sistema operativo; se recomienda usar las tiendas oficiales.

## Primeros pasos

1. Tras instalarla, haz clic en el icono de Simple Chat Hub de la barra de herramientas del navegador (fíjalo para tenerlo a mano).
2. Inicia sesión en las plataformas que necesites desde sus columnas. Si una plataforma no permite iniciar sesión en su columna, haz clic en el icono de aviso de su pestaña, inicia sesión en una pestaña nueva y vuelve.
3. Pregunta desde la entrada común y lee las respuestas en paralelo; cuando quieras una conclusión, abre Resumir respuestas en la barra lateral.

La extensión es gratuita. Cada plataforma establece sus cuentas, suscripciones, límites de uso y requisitos de red. El rellenado y el envío automáticos dependen de la web de cada plataforma; tras un rediseño puede ser necesario enviar manualmente durante un tiempo mientras lo adaptamos mediante actualizaciones de configuración. El envío de adjuntos también depende de la plataforma. Los resúmenes los genera la plataforma que elijas, así que verifica las conclusiones importantes.

## Abrir Hub desde Alfred u otro lanzador

1. Sitúa el cursor sobre el espacio deseado en la barra lateral y elige **Copiar enlace de inicio** en su menú.
2. Pega el enlace en la acción de URL del lanzador. Ya incluye la dirección de Hub de tu instalación y las plataformas seleccionadas.
3. Configura el lanzador para sustituir `{query}` por la pregunta, codificada como URL una sola vez, y abrir una **pestaña nueva** en el navegador y perfil donde está instalada la extensión.
4. El enlace copiado incluye `send=1` para enviar la pregunta cuando las plataformas estén listas. Elimina `send=1` para rellenar el campo compartido sin enviarla.

Usa el enlace que hayas copiado: las direcciones de las extensiones varían según el navegador, el perfil y el método de instalación. Consulta las [preguntas frecuentes del sitio web](https://chathub.aipilot.cc/faq?lang=es#launch-link) para obtener más ayuda.

## Plataformas

Incluye ChatGPT, Gemini, Claude, DeepSeek, Copilot, Grok, Perplexity, Qwen, Kimi, Doubao, Yuanbao, Mistral, Meta y Z.ai, entre otras plataformas. También puedes añadir sitios personalizados en Configuración.

La extensión admite actualmente todas las plataformas integradas. Los ajustes de privacidad del navegador y los cambios en las reglas de acceso de cada sitio pueden afectar a la carga y al inicio de sesión.

[Ver todas las plataformas compatibles y los problemas conocidos](https://chathub.aipilot.cc/platforms?lang=es)

## Datos y privacidad

Tus datos personales, incluidos espacios, entradas de la biblioteca de prompts y enlaces a conversaciones guardadas, se almacenan localmente. Las preguntas y los archivos adjuntos se envían a las plataformas de IA que elijas.

Resumir respuestas lee localmente las respuestas de las plataformas y las envía directamente a la plataforma que elijas para resumir, nunca a través de los servidores de Simple Chat Hub.

Usamos Google Analytics para recopilar de forma anónima estadísticas básicas de uso de la interfaz (como clics en botones y atajos de teclado) y de errores, para mejorar el producto.

Al optimizar un prompt, el texto que introduces se envía a los servidores de Simple Chat Hub para su procesamiento. No recopilamos ni almacenamos este texto.

[¿Quién recibe las respuestas para el resumen?](https://chathub.aipilot.cc/faq?lang=es#summary) · [¿Qué datos recopila SCH?](https://chathub.aipilot.cc/faq?lang=es#privacy)

## Comentarios

Informa de problemas o propón mejoras mediante la [página de comentarios](https://chathub.aipilot.cc/feedback?lang=es) o [GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues). Al informar de un error, incluye la plataforma, el navegador, la versión de la extensión y los pasos para reproducirlo.

## Donaciones

Desarrollar y mantener la extensión requiere esfuerzo. Si te gusta o te resulta útil, ¡invítame a un café!

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | WeChat                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="WeChat"> |

## Donantes

¡Gracias a quienes apoyan el proyecto! Vuestro apoyo ayuda a mantenerlo en marcha.

[Ver la lista de donantes](DONORS.md)
