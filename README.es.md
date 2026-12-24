# robo-chaveiro

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Robot Llavero](guia/assets/banner-es.jpg)](https://inematds.github.io/robo-chaveiro/guia/es/)

## Qué es

Este es un proyecto abierto para transformar una plaquita con pantalla de 1,54" en una especie de mascota de bolsillo que conversa por voz: el niño mantiene presionado un botón, habla y el dispositivo responde en voz alta, con una cara de ojos grandes en la pantalla. «Piensa» de una de estas tres maneras: mediante el ordenador de casa, directamente a través de un servicio de IA en internet (OpenRouter) o mediante el ordenador de casa, que reenvía la solicitud a ese servicio. Los padres configurarán todo desde el celular. Hoy existen el proyecto sobre el papel y el servidor doméstico, que ya funciona en un proyecto hermano; la placa y su programa todavía no.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://inematds.github.io/robo-chaveiro/guia/es/**

🎬 Video: https://www.youtube.com/watch?v=735cjrp4KiM · Short: https://youtube.com/shorts/sbQqWAy1ByE

## Más detalles

La placa es la SpotPear ESP32-S3 1,54" (probablemente «muma», versión «emo»), comprada en AliExpress el 15/11/2026 por R$ 132,14. El «cerebro» de casa es el servidor que ya funciona en
[robo-cores3-lite](https://github.com/inematds/robo-cores3-lite) (opción B): Whisper → `claude -p` mediante la suscripción → voz Chatterbox. También se diseñaron el cerebro A1 (directamente con OpenRouter) y el A2 (servidor como puente), para usarlo lejos de casa; el aviso de batería baja, el panel de los padres y cuerpos de animales con el llavero como rostro. Nada de esto está implementado y no se llamó a ninguna API.

**Estado al 15/11/2026: solo la definición. La placa está en camino; no hay firmware.**

| Para | Dónde |
|---|---|
| Qué es, la placa, seguridad, ideas | [DEFINICAO.md](DEFINICAO.md) |
| Fases y criterio de finalización | [PLANO.md](PLANO.md) |
| Reglas del proyecto | [CLAUDE.md](CLAUDE.md) |
| Retomar el trabajo | `handoffs/latest.md` (solo en la máquina local) |
| Fotos del anuncio y ficha de la placa | [referencias/](referencias/) |
| Idea para más adelante: cuerpos de muñecos y animales con el llavero como rostro | [ideias/corpos/PROPOSTAS.md](ideias/corpos/PROPOSTAS.md) |

## Cuánto cuesta

La guía y el kit son gratuitos. Tú pagas la placa (R$ 132,14 al 15/11/2026, sin saber el envío ni los impuestos) y necesitas un ordenador con tarjeta gráfica NVIDIA y la suscripción a Claude. Mediante el ordenador de casa, no se cobra por conversación. El camino por internet, todavía sobre el papel, cobraría por uso.

- **🧠 IA:** Claude escribe cada respuesta del llavero, mediante tu suscripción. Cada conversación gasta un poco del límite del plan.
- **⚙️ Programa, sin IA:** En el ordenador de casa, Whisper convierte la voz en texto y Chatterbox crea la voz. arduino-cli graba la placa. Nada de esto gasta IA de pago.
- **🔌 Servicio externo:** OpenRouter, opcional y todavía solo en el diseño. Puede cobrar por uso. Consulta el precio en el sitio oficial.

## Qué incluye el kit

Este kit te ayuda a estudiar y planificar un llavero que conversa por voz con niños, con el diseño y las pruebas ya escritos, antes de armar el tuyo. Para eso, recibes lo siguiente:

**El proyecto del llavero**

- **[Ficha de la placa (en portugués)](DEFINICAO.md)**: reúne pantalla, sonido, botones y conexiones de la placa probable, y avisa lo que todavía falta comprobar con ella en la mano.
- **[Diseño de los tres cerebros (en portugués)](DEFINICAO.md)**: compara la respuesta mediante el ordenador de casa, por internet o por los dos, con lo que exige cada camino.
- **[Diseño del panel de los padres (en portugués)](DEFINICAO.md)**: describe cómo van a funcionar nombre, horarios, tiempo por día, pausa e historial en texto. Todavía no es un programa.
- **[Reglas de batería y seguridad (en portugués)](DEFINICAO.md)**: explica el aviso de carga baja y los cuidados con el cordón, las piezas pequeñas y las conversaciones del niño.
- **[Plan por fases (en portugués)](PLANO.md)**: divide la construcción en etapas, con las pruebas que muestran cuándo está lista cada una y una lista de riesgos.

**Lo que viene incluido**

- **[Ocho ideas de cuerpo (en portugués)](ideias/corpos/PROPOSTAS.md)**: propone animales y muñecos con el llavero en la cara: material, encaje, seguridad y costo estimado. Ninguno se ha construido.
- **[Imágenes de los cuerpos](ideias/corpos)**: muestra cada idea y la familia reunida, en nueve imágenes hechas con IA. No son fotos ni moldes.
- **[Solicitud lista para la IA (en portugués)](ideias/corpos/PEDIDO-CODEX.md)**: le pide a una IA que investigue, proponga y diseñe cuerpos nuevos, ya con las reglas de seguridad para niños.
- **[Fotos y ficha de referencia](referencias)**: muestra el llavero del anuncio y el resumen en inglés de las piezas de la placa, para comparar antes de comprar.

## El proceso, de principio a fin

Leyenda: 🧠 sesión con Nei · ⚙️ comando/script · 🤖 `claude -p`

| # | Paso | Comando | Quién | ¿Existe hoy? |
|---|---|---|---|---|
| 1 | Leer la definición y responder las preguntas abiertas | `handoffs/latest.md` (solo en la máquina local) | 🧠 | sí |
| 2 | Recibir la placa y encenderla, sin activar XiaoZhi | [PLANO.md](PLANO.md), F0 | 🧠 | no: la placa está en camino |
| 3 | Comprobar el puerto de la placa | `arduino-cli board list` | ⚙️ | no probado: aún no hay placa |
| 4 | Iniciar el servidor (en el otro proyecto) | `python3 ~/projetos/robo-cores3-lite/servidor/servidor.py` | ⚙️ | sí |
| 5 | En cada turno: escribir la respuesta | `claude -p --model haiku --tools "" --strict-mcp-config --no-session-persistence …` (lo hace el servidor) | 🤖 | sí (en robo-cores3-lite) |
| 6 | Encontrar los pines de audio en los esquemas y seleccionar la placa en el compilador | [PLANO.md](PLANO.md), F1 | 🧠 | no |
| 7 | Instalar la biblioteca de pantalla (avisar a Nei antes) | por definir | ⚙️ | no |
| 8 | Escribir, compilar y cargar el firmware | `arduino-cli compile/upload --fqbn <a definir> firmware/chaveiro` | ⚙️ | no |
| 9 | Conversar en la mesa de trabajo: 5 preguntas seguidas (cerebro B) | [PLANO.md](PLANO.md), F2 | 🧠 | no |
| 10 | Grabar las frases de batería (Chatterbox local) y probar el aviso sin conexión | [PLANO.md](PLANO.md), F2b | ⚙️ 🧠 | no |
| 11 | Configurar desde el celular (nombre, Wi-Fi) y panel de la familia (límites, historial) | `python3 painel/painel.py` (por crear), puerto 8771; [PLANO.md](PLANO.md), F2c | ⚙️ 🧠 | no: solo diseño |
| 12 | Anilla, funda, personalidad infantil | [PLANO.md](PLANO.md), F3 | 🧠 | no |
| 13 | Cerebro A (A1 directo o A2 como puente), solo con autorización escrita de Nei | [PLANO.md](PLANO.md), F3b | 🧠 | no: solo diseño |
| 14 | Opcionales (cambio automático, túnel, espera, palabra de activación, guía) | [PLANO.md](PLANO.md), F4 | 🧠 | no |
| 15 | Guía PT/EN/ES en GitHub Pages | skill `projetos-landing-guia` | 🧠 | sí — [PUBLICACAO.md](PUBLICACAO.md) |
| 16 | Portal inema.club, inemabuscas y catálogo PRO | skill `atualiza-portal` | 🧠 | consultar [PUBLICACAO.md](PUBLICACAO.md) |
| 17 | Tema en el grupo INEMA.ROBOT de Telegram + MENU | skill `postar-telegram` | 🧠 | consultar [PUBLICACAO.md](PUBLICACAO.md) |
| 18 | Vídeo en el canal lives6 y en la guía | marca `<!-- VIDEO: -->` en la guía | 🧠 | consultar [PUBLICACAO.md](PUBLICACAO.md) |

El único paso con `claude -p` es el 5, que ejecuta el servidor de robo-cores3-lite mediante la suscripción, sin herramientas.

## Reglas

- Ninguna API externa sin autorización explícita de Nei. Esto incluye la nube de XiaoZhi del firmware de fábrica.
- Claude solo mediante la suscripción (`claude -p`).
- Repo público `inematds/robo-chaveiro` desde el 15/11/2026 (por orden de Nei: publicarlo en el portal, en INEMA.ROBOT y en lives6).
