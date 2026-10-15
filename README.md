<h1 align="center">EffectCraft</h1>

<p align="center">
  <b>Motion graphics e efeitos visuais: uma reimplementação clean-room e de código aberto do Adobe After Effects, refeita em Rust puro.</b>
</p>

<p align="center">
  Um compositor gratuito e de código aberto no espírito do After Effects: composições, camadas,
  quadros-chave, 306 efeitos, estilos de camada, expressões, câmeras e luzes 3D e uma fila de renderização, nativo no macOS,
  Windows e Linux, e no navegador. Novo, evoluindo rápido e já utilizável.
</p>

<p align="center">
  <img alt="Status: novo e evoluindo rápido" src="https://img.shields.io/badge/status-young%20and%20moving%20fast-e0368f?style=flat-square">
  <img alt="Escrito em Rust" src="https://img.shields.io/badge/rust-1.95%2B-b0206c?style=flat-square&logo=rust&logoColor=white">
  <img alt="Licença: MIT OU Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-555?style=flat-square">
</p>

> [!NOTE]
> **Cópia privada** de [storytold/effectcraft](https://github.com/storytold/effectcraft), com o README traduzido para o português. O projeto original é mantido pela equipe ArtCraft.

<p align="center">
  <a href="https://getartcraft.com/apps/effectcraft"><b>EffectCraft no getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Todos os Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/effectcraft-hero.png" alt="Janela principal do EffectCraft: a composição animada de demonstração no painel Composição, o painel Projeto, uma Linha do Tempo com camadas de texto, forma e sólido, e o painel Propriedades mostrando as configurações de transformação, fonte e parágrafo da camada de texto selecionada" width="100%">
</p>

> [!NOTE]
> **A ArtCraft é uma comunidade de artistas de todos os tipos.** Digital, generativa, música,
> games &mdash; se você cria coisas, você é um de nós. **[Venha dar um oi no Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#o-que-é-o-effectcraft">O que é</a> ·
  <a href="#animação">Animação</a> ·
  <a href="#efeitos">Efeitos</a> ·
  <a href="#3d">3D</a> ·
  <a href="#exportação">Exportação</a> ·
  <a href="#feito-para-agentes">Agentes</a> ·
  <a href="#primeiros-passos">Primeiros passos</a> ·
  <a href="#onde-estamos">Status</a> ·
  <a href="#como-é-feito">Como é feito</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#os-crafting-apps">Os Crafting Apps</a> ·
  <a href="#licença-e-créditos">Licença</a>
</p>

## O que é o EffectCraft

O EffectCraft serve para títulos animados, motion graphics e composição: o tipo de coisa
para a qual as pessoas usam o After Effects. Você monta uma composição com camadas (sólidos, formas,
texto, vídeo, outras composições), anima as propriedades com quadros-chave, empilha efeitos
nelas e renderiza o resultado.

O objetivo é ser familiar para quem já usou o After Effects, com os mesmos painéis (Projeto,
Composição, Linha do Tempo, Controles de Efeito, Efeitos e Predefinições) e o mesmo comportamento de quadros-chave, e
ir além em alguns pontos que importam para nós:

- **Importação e exportação de Lottie embutidas**, para que as animações vão direto para a web e para apps
  sem plug-in.
- **Um arquivo de projeto que você consegue ler.** Os projetos são JSON versionado (`.ecproj`), então as diferenças ficam limpas
  no controle de versão.
- **Tudo é programável.** Todo item de menu, arraste na linha do tempo e edição de propriedade passa por um único
  registro de comandos, então as mesmas ações podem ser feitas pela linha de comando, por um canal de controle
  JSON e por um servidor MCP para agentes.
- **Sem FFmpeg.** A decodificação e a codificação de vídeo e áudio são em Rust puro: os codecs do FilmCraft e
  os codificadores próprios do EffectCraft para VP9, AV1, HEVC e Opus.

## Animação

Os painéis, menus e atalhos seguem o After Effects, então sua memória muscular continua valendo:
Projeto, Composição, Linha do Tempo, Controles de Efeito, Propriedades, Efeitos e Predefinições, Caractere,
Parágrafo, Alinhar, Informações, Visualização, Áudio e a Fila de Renderização, encaixados como você espera. Arraste
vídeos, composições e efeitos entre eles: para o visualizador da composição, onde caem sob o ponteiro,
ou para a Linha do Tempo, entre camadas e no tempo que você apontar.

- **Camadas de todo tipo:** sólidos, formas, texto, vídeo, composições aninhadas, nulos,
  camadas de ajuste, câmeras e luzes; parentesco, foscos de faixa, os 38 modos de mesclagem, desfoque de movimento.
- **Quadros-chave que se comportam igual:** linear, Bézier, retenção, Bézier automático e contínuo, quadros-chave
  itinerantes, Easy Ease (F9), caixas Velocidade do Quadro-chave e Interpolação, copiar e colar no tempo
  atual, e um **Editor de Gráficos** com gráficos de valor e velocidade e alças arrastáveis.
- **Tempo:** remapeamento de tempo, alongamento de tempo, inverter tempo, congelar quadro, área de trabalho, marcadores, tempo
  exato ao quadro em qualquer taxa de quadros, incluindo 29,97 drop-frame.
- **Formas e máscaras:** camadas de forma com aparar demarcadores, repetidores, cantos arredondados, deslocamento, zigue-zague,
  torcer, oscilar, mesclar demarcadores e traçados em gradiente; máscaras desenhadas com a caneta, com modos,
  difusão, expansão e edição de vértices no visualizador.
- **Texto:** texto de ponto e de parágrafo com shaping de verdade em qualquer fonte instalada na sua máquina, os
  painéis Caractere e Parágrafo e animadores de texto com seletores de intervalo.
- **Expressões:** JavaScript com o modelo de objetos do After Effects (`wiggle`, `loopOut`,
  `thisComp.layer("…")`, matemática vetorial em arrays), um editor embutido e o pick-whip.
- **A linha do tempo que você conhece:** expanda as camadas para Transformar, máscaras, efeitos e o resto; arraste
  linhas para reordenar camadas; renomeie com Enter ou clique duplo; os atalhos de propriedade (A, P, S,
  R, T, M, F, E, L, U e seus duplos AA, PP, SS, RR, TT, MM, FF, EE, LL, UU), Shift para
  adicionar propriedades, Alt+Shift+A/P/S/R/T para criar quadro-chave no tempo atual, Ctrl+` para expandir as camadas selecionadas.
- **Ferramentas de Marionete:** pinos de Posição, Avançado, Dobra, Rigidez e Sobreposição em uma malha gerada a partir da
  camada, gravação de pinos em tempo real, alças de girar/escalar, pinos controlados por (ou que carregam) nulos para
  rigging, e follow-through para cabelo e tecido.

<p align="center">
  <img src="docs/images/effectcraft-graph-editor.png" alt="O Editor de Gráficos mostrando uma curva de valor suavizada para o Início do Intervalo de um animador de texto, com a barra de botões do editor para retenção, linear, Bézier automático e Easy Ease" width="100%">
</p>

## Efeitos

306 efeitos (todos os 298 do After Effects, e mais) em todas as categorias, cada um com os nomes, a ordem e os
padrões dos parâmetros: desfoque e nitidez, canal, correção de cor (Curvas, Níveis, Matiz/Saturação, Cor
Lumetri…), distorção (Deformar, Protuberância, Deslocamento Turbulento, CC Power Pin…), gerar (Ruído Fractal,
Rampa de Gradiente, Traçado, Escrever, Espectro de Áudio…), chaveamento, fosco, ruído e granulação, perspectiva,
**simulação** (CC Particle World, CC Rainfall, Estilhaçar, Dança de Cartões, Cáusticas, Mundo de Ondas…),
estilizar (Brilho, CC Glass…), **tempo** (Eco, Posterizar Tempo, Timewarp, Deslocamento de Tempo…),
**áudio** (Reverb, EQ Paramétrico, Delay, Mixer Estéreo…), texto, transições, utilitários e controles de
expressão. Os nove **Estilos de Camada** (Sombra Projetada, Brilho Interno/Externo, Chanfro e Entalhe, Cetim,
sobreposições, Traçado) com Luz Global. A visualização toca o áudio em sincronia, com medidores e formas de onda.

<p align="center">
  <img src="docs/images/effectcraft-effects.png" alt="Uma explosão do CC Particle World com Brilho e o painel Controles de Efeito listando os parâmetros do sistema de partículas" width="100%">
</p>

## 3D

O 3D clássico do jeito do After Effects: camadas 3D com orientação e opções de material,
**câmeras** de um e dois nós com profundidade de campo, **luzes** (paralela, spot, pontual, ambiente)
com sombras suaves por ray tracing, camadas que se cruzam corretamente, ferramentas de câmera de órbita, pan e dolly,
e as visualizações Frente, Topo, Esquerda e Personalizada.

<p align="center">
  <img src="docs/images/effectcraft-3d.png" alt="A demonstração 3D Showcase na Visualização Personalizada 1: cartões que se cruzam iluminados por uma luz spot com sombras suaves sobre um piso quadriculado, com o frustum da câmera e a luz desenhados em wireframe" width="100%">
</p>

## Exportação

Uma Fila de Renderização como a do After Effects, com Configurações de Renderização e Módulos de Saída: MP4 **H.264** e
MOV **ProRes** (de Proxy a 4444 XQ com alfa) com áudio, MP4 **HEVC** (Main / Main 10) e **AV1**,
**WebM** (VP9 com quadros inter e alfa, ou AV1; áudio Opus), sequências PNG, JPEG, TIFF e EXR de 32 bits, GIF animado e WAV/AIFF. Renderização
de campos com pulldown 3:2, substituições de efeito/solo/guia/profundidade, corte, região de interesse e
redimensionamento, modelos de Configurações de Renderização e Módulo de Saída com padrões, ações pós-renderização, transbordo de
armazenamento e logs de renderização. A mesma fila roda pela linha de comando. Todos os codificadores são em Rust
puro (H.264, ProRes e AAC do FilmCraft; VP9, AV1, HEVC e Opus do próprio EffectCraft); não há
FFmpeg por dentro.

O **Lottie** funciona nos dois sentidos: Arquivo ▸ Exportar ▸ Lottie JSON… grava uma composição (pré-composições, camadas de forma,
sólido, imagem, texto e nulo, quadros-chave suavizados e espaciais, máscaras, foscos de faixa, modos de
mesclagem, remapeamento de tempo e, opcionalmente, expressões) como `.json` ou `.lottie`, e lista o que o Lottie
não consegue expressar; Arquivo ▸ Importar ▸ Lottie… abre um como nova composição.

<p align="center">
  <img src="docs/images/effectcraft-render-queue.png" alt="O painel Fila de Renderização com duas composições na fila" width="100%">
</p>

## Feito para agentes

Tudo o que você faz por um menu é um comando com id, e os agentes alcançam todos
eles:

- **Servidor MCP:** `effectcraft-cli mcp` fala o Model Context Protocol via stdio, sem interface
  ou ligado ao app em execução (`--bridge 9877`). As ferramentas cobrem comandos, a árvore de projeto e
  propriedades, quadros-chave e quadros renderizados. Este repositório já vem com um [`.mcp.json`](.mcp.json) pronto.
- **Linha de comando:** chamadas únicas com saída JSON, por exemplo
  `effectcraft-cli set Main '#1' transform/position '[100,360]' --time 0 main.ecproj --save`
  ou `effectcraft-cli render --comp Main --out main.mp4`, ou
  `effectcraft-cli exec file.exportLottie '{"comp":"Main","path":"main.json"}' main.ecproj`.
- **Canal de controle:** `effectcraft --control 9877` aceita linhas JSON para executar comandos, inspecionar
  e clicar em qualquer widget pelo id de automação e tirar capturas de tela.

Veja [docs/agents.md](docs/agents.md) e [docs/control-protocol.md](docs/control-protocol.md).

## Primeiros passos

Os instaladores de cada versão estão na página de [Releases](https://github.com/storytold/effectcraft/releases):
um app universal para macOS; MSIs e zips portáteis para Windows x64, x86 e ARM64; AppImage, Flatpak,
deb, rpm e tar.gz para Linux x86_64 e aarch64, além de um tar.gz riscv64; um tarball FreeBSD x86_64; e a
build web. [Downloads](#downloads) lista todos os arquivos. A build Windows ARM64 roda nativamente no
Windows em ARM, sem emulação x64. A CI instala esse MSI em hardware Windows 11 ARM64, verifica
se os dois programas são ARM64 e roda a ferramenta de linha de comando lá, mas ainda não abre a janela do app
nem roda a suíte de testes nativamente em ARM64, então relate qualquer comportamento diferente.

No Gentoo, o [overlay ::snakebyte](https://github.com/switch87/snakebyte-overlay) da comunidade empacota
a release Linux como `media-video/effectcraft-bin` (não é mantido pela equipe do EffectCraft):

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'media-video/effectcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/effectcraft
emerge --ask media-video/effectcraft-bin
```

Para compilar você mesmo, é preciso [Rust](https://rustup.rs/) 1.95 ou mais recente.

```sh
git clone https://github.com/storytold/effectcraft
cd effectcraft
cargo run --release -p effectcraft          # o app (adicione `-- --demo` para abrir o projeto de demonstração)
cargo run --release -p effectcraft-cli -- render --out intro.mp4    # renderiza a demonstração sem interface
cargo xtask web --serve 8765                # a build de navegador em http://127.0.0.1:8765/ (docs/web.md)
```

Começando agora? [docs/footage.md](docs/footage.md) explica como importar vídeos e sequências de imagens e
como usar Interpretar Gravação.

Para trabalhar no código: `cargo test --workspace`, e `cargo xtask ci` antes de todo commit (formatação, lints,
testes, camadas, atribuição de recursos e a build WebAssembly). Veja [CONTRIBUTING.md](CONTRIBUTING.md),
[docs/architecture.md](docs/architecture.md) e [docs/testing.md](docs/testing.md).

## Onde estamos

O EffectCraft é novo: o primeiro commit foi em 1º de outubro de 2026. Quase todos os recursos do After Effects
existem, incluindo todos os efeitos, mas existir não é o mesmo que se comportar exatamente como o After
Effects, e ainda não medimos isso. Hoje ele é um bom lugar para experimentar e para nos contar
o que quebra. Ainda não substitui o After Effects em trabalhos para clientes. Em particular:

- **Projetos do After Effects não abrem.** Os projetos são salvos como `.ecproj`, JSON versionado e legível,
  mas o EffectCraft não abre arquivos `.aep` / `.aepx`, e plug-ins do After Effects não rodam.
- **O comportamento ainda difere do After Effects em alguns pontos.** Nada compara automaticamente nossas renderizações com
  as do After Effects ainda, então relate as diferenças.
- **O macOS é a plataforma mais testada.** Usuários de Linux e Windows encontraram bugs básicos de
  interação, que estamos corrigindo primeiro.
- **Os modelos treinados são novos.** O Pincel de Rotoscopia pode usar o MobileSAM (um download opcional de 40 MB em
  Configurações ▸ Pincel de Rotoscopia) e o rastreamento de rosto pode usar o MediaPipe Face Landmarker do Google (um download opcional
  de 3,8 MB em Configurações ▸ Rastreamento de Rosto). Nenhum dos dois foi comparado com o After Effects ainda.

O EffectCraft está em **alpha**: cerca de 91% dos recursos do After Effects existem, e estimamos que ele esteja
a cerca de 45% do caminho para substituir o After Effects em trabalho profissional. O [ROADMAP](ROADMAP.md)
tem o plano, [docs/target-app-parity.md](docs/target-app-parity.md), a medição, e
[docs/gaps.md](docs/gaps.md), todas as deficiências conhecidas. A build web ([docs/web.md](docs/web.md)) roda o app completo no navegador.
[Relatos de bugs](https://github.com/storytold/effectcraft/issues) são a coisa mais útil que você pode
nos enviar agora.

## Como é feito

- **Motor em primeiro lugar.** Uma pilha de crates pequenos com separação estrita em camadas. A interface (egui) fica
  no topo, e nada abaixo depende dela.
- **Clean room.** Trabalhamos a partir da documentação pública do After Effects e de como ele se comporta, nunca
  a partir de arquivos, ícones, predefinições ou código da Adobe. Nenhum código é copiado de projetos GPL. As regras completas
  estão em [AGENTS.md](AGENTS.md).
- **Privado por padrão.** Sem telemetria e sem acesso à rede, a menos que você peça.
- **Uma família.** O EffectCraft compartilha o modelo de tempo e o design do motor de texto com o FilmCraft, e
  recebe dele os codecs de vídeo e áudio.

## Downloads

**Novo no EffectCraft?** Baixe pela [página do EffectCraft no getartcraft.com](https://getartcraft.com/apps/effectcraft). É o jeito mais fácil de instalar.

**Quer uma build ou formato específico?** No GitHub, a [release mais recente](https://github.com/storytold/effectcraft/releases/latest) tem todas as builds listadas abaixo, e [todas as releases](https://github.com/storytold/effectcraft/releases) tem as versões anteriores e suas notas. `<ver>` nos nomes dos arquivos é o número da versão, e `SHA256SUMS.txt` lista um checksum para cada arquivo.

### Windows

| Build | Instalador | Portátil |
|---|---|---|
| x64 (Intel/AMD 64 bits) | `effectcraft-<ver>-windows-x64.msi` | `effectcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon e outros PCs ARM) | `effectcraft-<ver>-windows-arm64.msi` | `effectcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bits) | `effectcraft-<ver>-windows-x86.msi` | `effectcraft-<ver>-windows-x86-portable.zip` |

Instaladores e executáveis têm assinatura de código. O instalador pergunta onde instalar o EffectCraft
(Arquivos de Programas por padrão), e as versões seguintes instalam na mesma pasta. Para instalar sem interação
em uma pasta à sua escolha: `msiexec /i effectcraft-<ver>-windows-x64.msi /qn INSTALLFOLDER="D:\Apps\EffectCraft"`.

### macOS

| Build | Arquivo | Observações |
|---|---|---|
| App, universal (Apple silicon + Intel) | `effectcraft-<ver>-macos-universal.dmg` | Assinado e notarizado |
| Ferramenta de linha de comando, universal | `effectcraft-cli-<ver>-macos-universal.zip` | Assinada e notarizada |

### Linux

| Formato | x86_64 | aarch64 (ARM64) | Observações |
|---|---|---|---|
| AppImage | `effectcraft-<ver>-linux-x86_64.AppImage` | `effectcraft-<ver>-linux-aarch64.AppImage` | Roda em qualquer lugar; atualiza-se com o [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (arquivos `.zsync`) |
| Flatpak | `effectcraft-<ver>-linux-x86_64.flatpak` | `effectcraft-<ver>-linux-aarch64.flatpak` | Em sandbox; `flatpak install --user <arquivo>` |
| Debian/Ubuntu | `effectcraft-<ver>-linux-x86_64.deb` | `effectcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `effectcraft-<ver>-linux-x86_64.rpm` | `effectcraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `effectcraft-<ver>-linux-x86_64.tar.gz` | `effectcraft-<ver>-linux-aarch64.tar.gz` | Descompacte onde quiser |

RISC-V 64 bits: `effectcraft-<ver>-linux-riscv64.tar.gz` (só tarball; precisa de glibc 2.39+, por exemplo Ubuntu 24.04+ ou Debian 13+).

**Arrastar e soltar arquivos no Linux:** o backend Wayland nativo atual do eframe/winit 0.30 não
entrega eventos de passar ou soltar arquivos. No Hyprland e em outras sessões Wayland nativas, use
**Arquivo ▸ Importar ▸ Arquivo…** (que aceita vários arquivos), ou inicie o EffectCraft pelo XWayland se
o XWayland estiver instalado e `DISPLAY` estiver definido:

```sh
env -u WAYLAND_DISPLAY effectcraft
```

Quando o backend entrega os eventos (X11/XWayland, Windows e macOS), soltar mídia em qualquer lugar
da janela a importa, e uma indicação de destino aparece ao passar por cima. No Wayland nativo o
app não consegue detectar uma tentativa que não gera evento; em vez disso, ele mostra um aviso na inicialização com a
alternativa Arquivo ▸ Importar.

### FreeBSD

| Build | Arquivo |
|---|---|
| x86_64 | `effectcraft-<ver>-freebsd-x86_64.tar.gz` |

### Web (WebAssembly)

| Build | Arquivo | Observações |
|---|---|---|
| Site estático | `effectcraft-web-<ver>.zip` | Roda em um navegador moderno; hospede em qualquer servidor estático |

## Os Crafting Apps

O EffectCraft é um dos **Crafting Apps**: ferramentas criativas gratuitas e de código aberto da equipe
[ArtCraft](https://getartcraft.com/), cada uma escrita do zero em Rust e cada uma capaz de
funcionar sozinha.

| | App | Para que serve | Código | Saiba mais |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Edição de imagens: camadas, máscaras, texto e arquivos PSD de verdade | [GitHub](https://github.com/storytold/photocraft) | [Site](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Ilustração vetorial | [GitHub](https://github.com/storytold/vectorcraft) | [Site](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Edição de vídeo, cor e som | [GitHub](https://github.com/storytold/filmcraft) | [Site](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Biblioteca de fotos e revelação de raw | [GitHub](https://github.com/storytold/lightcraft) | [Site](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Leitura, organização e proteção de PDFs | [GitHub](https://github.com/storytold/pdfcraft) | [Site](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | **Motion graphics e efeitos visuais · você está aqui** | [GitHub](https://github.com/storytold/effectcraft) | [Site](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Diagramação e publicação | [GitHub](https://github.com/storytold/designcraft) | [Site](https://getartcraft.com/apps/designcraft) |

E o próprio [**ArtCraft**](https://getartcraft.com/), nosso estúdio de imagem e vídeo com IA para artistas que querem controle de verdade.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Entre na comunidade ArtCraft no Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Venha criar com a gente</h3>

<p align="center">
  Nosso Discord é onde artistas de todo tipo se encontram: gente que pinta, fotografa, desenha, edita filmes,
  faz tipografia, e gente que ainda está descobrindo o que gosta de criar. Mostre o que você está fazendo,
  peça ajuda, conte o que está quebrado ou o que você gostaria que essas ferramentas fizessem.
  Qualquer que seja seu meio e há quanto tempo você está nisso, você é bem-vindo aqui.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Os Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/effectcraft">EffectCraft</a>
</p>

## Licença e créditos

O EffectCraft tem licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha.
Copyright (c) 2026 ArtCraft Team e colaboradores do EffectCraft. Os avisos obrigatórios estão em [NOTICE](NOTICE).

Fontes, ícones, imagens e outros recursos incluídos mantêm suas próprias licenças abertas; cada um está listado
com autor, fonte e licença em [ATTRIBUTION.md](ATTRIBUTION.md).

O nome, o logotipo e as marcas ArtCraft em [`docs/brand/`](docs/brand/) são marcas registradas da
ArtCraft Team e não estão cobertos por esta licença. Só podem ser usados sem modificação, e apenas como
parte deste repositório e do EffectCraft, conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks e versões modificadas devem removê-los.

<sub>Adobe, Photoshop, Illustrator, Premiere Pro, Lightroom, Acrobat, After Effects e InDesign são marcas comerciais ou registradas da Adobe Inc. nos Estados Unidos e/ou em outros países. O EffectCraft é um projeto independente e de código aberto, sem afiliação, patrocínio ou endosso da Adobe Inc.; esses nomes são usados só para descrever os fluxos de trabalho com que ele é compatível.</sub>

<p align="center">
  <sub>Feito pela equipe e pela comunidade <a href="https://getartcraft.com/">ArtCraft</a>.</sub>
</p>

## Histórico de estrelas

[![Star History Chart](https://api.star-history.com/svg?repos=storytold/effectcraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Feffectcraft&type=date&legend=top-left)
