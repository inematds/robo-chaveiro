# robo-chaveiro

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Robô Chaveiro](guia/assets/banner.jpg)](https://inematds.github.io/robo-chaveiro/guia/)

## O que é

Este é um projeto aberto para transformar uma plaquinha com tela de 1,54" numa espécie de bichinho de bolso que
conversa por voz: a criança segura um botão, fala, e ele responde em voz alta, com um rosto de olhos grandes na
tela. Ele "pensa" de um de três jeitos: pelo computador de casa, direto num serviço de IA na internet (OpenRouter),
ou pelo computador de casa repassando para esse serviço. Os pais vão configurar tudo pelo celular. Hoje existe o
projeto no papel e o servidor de casa, que já funciona num projeto irmão; a placa e o programa dela ainda não.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/robo-chaveiro/guia/**

🎬 Vídeo: https://www.youtube.com/watch?v=735cjrp4KiM · Short: https://youtube.com/shorts/sbQqWAy1ByE

## Mais detalhes

A placa é a SpotPear ESP32-S3 1,54" (provável "muma", versão "emo"), comprada no AliExpress em 15/11/2026 por
R$ 132,14. O "cérebro" de casa é o servidor que já funciona no
[robo-cores3-lite](https://github.com/inematds/robo-cores3-lite) (opção B): Whisper → `claude -p` pela
assinatura → voz Chatterbox. Desenhados também: cérebro A1 (direto no OpenRouter) e A2 (servidor como ponte),
para usar longe de casa, o aviso de bateria acabando, o painel dos pais e corpos de bicho com o chaveiro como
rosto. Nada disso está implementado, e nenhuma API foi chamada.

**Estado em 15/11/2026: só a definição. Placa a caminho, nenhum firmware.**

| Para | Onde |
|---|---|
| O que é, a placa, segurança, ideias | [DEFINICAO.md](DEFINICAO.md) |
| Fases e critério de pronto | [PLANO.md](PLANO.md) |
| Regras do projeto | [CLAUDE.md](CLAUDE.md) |
| Retomar o trabalho | `handoffs/latest.md` (só na máquina local) |
| Fotos do anúncio e ficha da placa | [referencias/](referencias/) |
| Ideia para depois: corpos de boneco e bicho com o chaveiro como rosto | [ideias/corpos/PROPOSTAS.md](ideias/corpos/PROPOSTAS.md) |

## Quanto custa

O guia e o kit são gratuitos. Você paga a placa (R$ 132,14 em 15/11/2026, sem saber frete e imposto) e precisa de um PC com placa NVIDIA e da assinatura do Claude. Pelo PC de casa, não há cobrança por conversa. O caminho pela internet, ainda no papel, cobraria por uso.

- **🧠 IA:** O Claude escreve cada resposta do chaveiro, pela sua assinatura. Cada conversa gasta um pouco do limite do plano.
- **⚙️ Programa, sem IA:** No PC de casa, o Whisper transforma a fala em texto e o Chatterbox cria a voz. O arduino-cli grava a placa. Nada disso gasta IA paga.
- **🔌 Serviço externo:** OpenRouter, opcional e ainda só no desenho. Pode cobrar por uso. Confira o preço no site oficial.

## O que vem no kit

Este kit serve para você estudar e planejar um chaveiro que conversa por voz com crianças, com o desenho e os testes já escritos, antes de montar o seu. Para isso, você recebe:

**O projeto do chaveiro**

- **[Ficha da placa](DEFINICAO.md)**: reúne tela, som, botões e ligações da placa provável, e avisa o que ainda falta conferir com ela na mão.
- **[Desenho dos três cérebros](DEFINICAO.md)**: compara a resposta pelo computador de casa, pela internet ou pelos dois, com o que cada caminho exige.
- **[Desenho do painel dos pais](DEFINICAO.md)**: descreve como vão funcionar nome, horários, tempo por dia, pausa e histórico em texto. Ainda não é um programa.
- **[Regras de bateria e segurança](DEFINICAO.md)**: explica o aviso de carga acabando e os cuidados com cordão, peças pequenas e conversas da criança.
- **[Plano por fases](PLANO.md)**: divide a construção em etapas, com os testes que mostram quando cada uma está pronta e uma lista de riscos.

**O que vem junto**

- **[Oito ideias de corpo](ideias/corpos/PROPOSTAS.md)**: propõe bichos e bonecos com o chaveiro no rosto: material, encaixe, segurança e custo estimado. Nenhum foi construído.
- **[Imagens dos corpos](ideias/corpos)**: mostra cada ideia e a família reunida, em nove imagens feitas por IA. Não são fotos nem moldes.
- **[Pedido pronto para a IA](ideias/corpos/PEDIDO-CODEX.md)**: pede a uma IA que pesquise, proponha e desenhe corpos novos, já com as regras de segurança para crianças.
- **[Fotos e ficha de referência](referencias)**: mostra o chaveiro do anúncio e o resumo em inglês das peças da placa, para comparar antes de comprar.

## O processo, do início ao fim

Legenda: 🧠 sessão com o Nei · ⚙️ comando/script · 🤖 `claude -p`

| # | Passo | Comando | Quem | Existe hoje? |
|---|---|---|---|---|
| 1 | Ler a definição e responder as perguntas abertas | `handoffs/latest.md` (só na máquina local) | 🧠 | sim |
| 2 | Receber a placa e ligar, sem ativar o XiaoZhi | [PLANO.md](PLANO.md), F0 | 🧠 | não: placa a caminho |
| 3 | Ver a porta da placa | `arduino-cli board list` | ⚙️ | não testado: sem placa |
| 4 | Subir o servidor (no outro projeto) | `python3 ~/projetos/robo-cores3-lite/servidor/servidor.py` | ⚙️ | sim |
| 5 | Dentro de cada turno: escrever a resposta | `claude -p --model haiku --tools "" --strict-mcp-config --no-session-persistence …` (feito pelo servidor) | 🤖 | sim (no robo-cores3-lite) |
| 6 | Achar pinos de áudio nos esquemas e escolher a placa no compilador | [PLANO.md](PLANO.md), F1 | 🧠 | não |
| 7 | Instalar biblioteca de tela (avisar o Nei antes) | a definir | ⚙️ | não |
| 8 | Escrever, compilar e gravar o firmware | `arduino-cli compile/upload --fqbn <a definir> firmware/chaveiro` | ⚙️ | não |
| 9 | Conversar na bancada: 5 perguntas seguidas (cérebro B) | [PLANO.md](PLANO.md), F2 | 🧠 | não |
| 10 | Gravar as frases de bateria (Chatterbox local) e testar o aviso sem rede | [PLANO.md](PLANO.md), F2b | ⚙️ 🧠 | não |
| 11 | Configurar pelo celular (nome, Wi-Fi) e painel da família (limites, histórico) | `python3 painel/painel.py` (a criar), porta 8771; [PLANO.md](PLANO.md), F2c | ⚙️ 🧠 | não: só desenho |
| 12 | Argola, capinha, persona de criança | [PLANO.md](PLANO.md), F3 | 🧠 | não |
| 13 | Cérebro A (A1 direto ou A2 ponte), só com autorização escrita do Nei | [PLANO.md](PLANO.md), F3b | 🧠 | não: só desenho |
| 14 | Opcionais (troca automática, túnel, espera, palavra de ativação, guia) | [PLANO.md](PLANO.md), F4 | 🧠 | não |
| 15 | Guia PT/EN/ES no GitHub Pages | skill `projetos-landing-guia` | 🧠 | sim — [PUBLICACAO.md](PUBLICACAO.md) |
| 16 | Portal inema.club, inemabuscas e catálogo PRO | skill `atualiza-portal` | 🧠 | ver [PUBLICACAO.md](PUBLICACAO.md) |
| 17 | Tópico no grupo INEMA.ROBOT do Telegram + MENU | skill `postar-telegram` | 🧠 | ver [PUBLICACAO.md](PUBLICACAO.md) |
| 18 | Vídeo no canal lives6 e no guia | marca `<!-- VIDEO: -->` no guia | 🧠 | ver [PUBLICACAO.md](PUBLICACAO.md) |

O único passo com `claude -p` é o 5, feito pelo servidor do robo-cores3-lite, pela assinatura, sem ferramentas.

## Regras

- Nenhuma API externa sem autorização explícita do Nei. Isso inclui a nuvem do XiaoZhi do firmware de fábrica.
- Claude só pela assinatura (`claude -p`).
- Repo público `inematds/robo-chaveiro` desde 15/11/2026 (ordem do Nei: publicar no portal, no INEMA.ROBOT e no lives6).
