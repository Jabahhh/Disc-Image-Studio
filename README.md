[README.md](https://github.com/user-attachments/files/36526021/README.md)
# Disc Image Studio + RomPatcher

<img width="988" height="685" alt="01" src="https://github.com/user-attachments/assets/9f6a712e-33b3-479a-922c-b50ee4843844" />
<img width="994" height="681" alt="02" src="https://github.com/user-attachments/assets/7c55d7f0-16b9-4e63-9eb0-1fa1f5cd4517" />



**[Português (Brasil)](#português-brasil)** · **[English](#english)**

---

## Português (Brasil)

**Disc Image Studio** é um programa portátil para **Windows** e **Linux (AppImage)** que abre, examina, extrai e edita imagens de disco de videogames. A edição de arquivos e faixas é voltada ao **PlayStation (PS1)**, com suporte a BIN/CUE multi-faixa. Imagens de vários outros consoles podem ser abertas para consulta e extração.

> ### ⚠️ Nintendo Wii: é preciso ter a chave
> Os arquivos de um disco de Wii são **criptografados**. Sem a chave, o programa só mostra o cabeçalho do disco (nome do jogo, ID, região e tamanho) e **não lista nem extrai arquivos**.
>
> Para listar e extrair, coloque ao lado do programa (ou do AppImage) um destes arquivos com a **chave comum do seu console**:
> - `wii_common_key.bin`: a chave em binário, com 16 bytes; ou
> - `wii_common_key.txt`: a chave em 32 dígitos hexadecimais.
>
> **A chave não acompanha o programa.** Use a do seu próprio console. Discos coreanos usam outra chave. Se a chave não servir, o programa avisa na barra de status. Só a partição do jogo é lida (a partição de atualização não aparece), e os arquivos do Wii são somente para consulta e extração.

### Principais recursos

**Imagens de disco**
- Abre ISO, BIN/CUE (um ou vários BINs), BIN, IMG, CCD/IMG, GDI e CSO
- Ao salvar BIN/CUE, mantém a estrutura de faixas do original
- Adiciona `_NOVO` ao nome das imagens salvas, para preservar os originais
- Cria imagens novas de PS1
- Copia um CD físico para BIN/CUE, com um BIN por faixa (somente Windows)
- Monta a faixa de dados como unidade virtual (somente Windows)

**Arquivos e pastas (PS1)**
- Adiciona, substitui, renomeia e remove arquivos e pastas
- Arrastar e soltar para dentro do programa
- Arrastar para fora, direto para uma pasta ou para a Área de Trabalho (somente Windows; no Linux use **Extrair**)
- Arquivo repetido: substituir, renomear ou pular, com confirmação opcional
- Arquivos inalterados permanecem no mesmo setor do disco
- Suporte a arquivos XA/STR (vídeo e áudio)

**Faixas**
- Extrai uma, várias ou todas as faixas (BIN completo ou áudio em WAV)
- Adiciona, substitui, remove e reordena faixas de áudio (PS1)
- **Reparo de faixas:** separa um BIN/CUE de PS1 que foi salvo com tudo em um único arquivo, usando o CUE original, os arquivos `.DA` do jogo ou os silêncios do áudio (estimativa)

**RomPatcher**
- Aplica e cria patches IPS, EBP, UPS, BPS, APS, PPF e RUP, e aplica xdelta (veja a seção abaixo)

**Interface**
- Português (Brasil) e inglês, conforme o idioma do sistema
- Tema escuro (padrão) e claro
- Identifica o sistema e, quando o disco informa, a região do jogo
- Portátil: sem instalação; as preferências ficam em um arquivo `.ini` ao lado do programa

### Sistemas suportados

| Sistema | O que é possível fazer |
|---|---|
| PlayStation (PS1) | Edição completa de arquivos e faixas |
| PlayStation 2, PSP, PlayStation 3 (ISO sem criptografia) | Ver e extrair arquivos |
| Sega Saturn, Sega CD / Mega-CD, Dreamcast (GDI) | Ver e extrair arquivos |
| Neo Geo CD, Amiga CD32 e outros discos ISO9660 | Ver e extrair arquivos |
| Xbox / Xbox 360 | Ver e extrair arquivos; salvar em XISO |
| GameCube, 3DO, Philips CD-i | Ver e extrair arquivos |
| PC Engine CD / TurboGrafx-CD, PC-FX, Atari Jaguar CD | Ver e extrair as faixas (áudio em `.wav`, dados em `.iso`). Esses discos não têm lista de arquivos |
| **Nintendo Wii** | **Somente com a chave** (veja o aviso acima): ver e extrair arquivos. Sem a chave: só identificação |

A região é exibida para PS1, PS2, PSP, Saturn, Sega CD, Dreamcast, GameCube, Wii e PC-FX, quando pode ser identificada.

**Formatos não suportados:** RVZ, WIA, WDF, GCZ, WBFS, NKit, CDI, CHD, NRG, MDS/MDF, PBP, ZAR, WUD, WUX e WUA. Para o Wii, use uma ISO completa.

### Como usar

**Windows**
1. Baixe o ZIP na página de [Releases](../../releases) e extraia em qualquer pasta.
2. Execute `DiscImageStudio.exe`.
3. Abra uma imagem pelo botão **Abrir** ou arraste o arquivo para a janela.
4. Faça as alterações e clique em **Salvar**.

Requisitos: Windows 8, 10 ou 11 (.NET Framework 4.5 ou mais novo). O executável não tem assinatura digital; se o Windows SmartScreen exibir um aviso, clique em **Mais informações** > **Executar assim mesmo**.

**Linux (AppImage)**
1. Baixe `DiscImageStudio-x86_64.AppImage`.
2. Dê permissão de execução: `chmod +x DiscImageStudio-x86_64.AppImage`.
3. Abra com duplo clique ou pelo terminal.

O AppImage traz o Mono e as bibliotecas necessárias (x86_64, construído sobre o Ubuntu 20.04, glibc 2.29 ou mais nova). As preferências ficam em um `.ini` ao lado do arquivo. Se não abrir por falta do FUSE, execute com `--appimage-extract-and-run`. No Linux não estão disponíveis a cópia de CD/DVD, a montagem de imagens e o arrastar para fora da janela.

### Atalhos

| Tecla | Ação |
|---|---|
| Ctrl+N | Nova imagem |
| Ctrl+O | Abrir imagem |
| Ctrl+S | Salvar como |
| Ctrl+W | Remover disco |
| Ctrl+A | Selecionar todos os arquivos |
| F2 | Renomear |
| Delete | Remover |
| Enter | Abrir arquivo ou pasta |
| Backspace | Voltar à pasta anterior |

### 🩹 RomPatcher integrado (v2.6)

O Disc Image Studio inclui o **RomPatcher**, baseado no **[RomPatcher.js 3.2.1](https://github.com/marcrobledo/RomPatcher.js)** de **Marc Robledo**. Ele permite **aplicar** e **criar** patches de ROMs e imagens de disco direto no programa, sem navegador e sem internet.

O RomPatcher.js é feito em JavaScript. Aqui, os formatos de patch foram **reescritos em C#** (`src/Patching.cs`), e o código funciona sem depender da interface. Não há JavaScript, navegador embutido nem dependências extras.

**Como abrir:** menu **RomPatcher**, ao lado de **Ajuda**.

| Item do menu | O que faz |
|---|---|
| **Aplicar Patch…** | Abre a janela na aba de aplicar. Se há uma imagem aberta no programa, ela já vem preenchida como ROM |
| **Criar Patch…** | Abre a janela na aba de criar patch a partir de um original e de um modificado |
| **Configurações…** | Opções do RomPatcher (veja abaixo) |
| **Abrir RomPatcher independente** | Abre o RomPatcher em uma janela própria, com botão na barra de tarefas, que funciona em paralelo ao programa |

**Aplicar um patch**
1. Escolha a ROM (ou imagem ISO/BIN) e o arquivo de patch, ou arraste os dois para a janela.
2. O programa mostra o formato, a descrição e o checksum esperado pelo patch, e compara com o CRC32 da sua ROM (verde = confere, vermelho = não confere).
3. Clique em **Aplicar patch** e escolha onde salvar. O nome sugerido é `NomeDaRom (patched).ext`, e a ROM original nunca é alterada.
4. Se a ROM não confere e a validação não é obrigatória, o programa pede confirmação antes de aplicar.

**Criar um patch:** escolha o arquivo original e o modificado, o formato e, no RUP, uma descrição. O patch é salvo com a extensão do formato.

**Formatos**

| Formato | Aplicar | Criar | Observações |
|---|:-:|:-:|---|
| IPS | ✅ | ✅ | Endereços até 16 MB (0xFFFFFF) |
| EBP | ✅ | ✅ | IPS com metadados em JSON; não reduz o tamanho do arquivo |
| UPS | ✅ | ✅ | Com CRC32 de entrada e saída |
| BPS | ✅ | ✅ | Criação com delta se o original tem até 4 MB; acima disso, modo linear |
| APS (N64) | ✅ | ✅ | |
| APS (GBA) | ✅ | ❌ | Somente aplicar |
| PPF | ✅ | ✅ | Versões 1, 2 e 3, com dados de desfazer |
| RUP (NINJA 2) | ✅ | ✅ | Com MD5 |
| xdelta / VCDIFF | ✅ | ❌ | Somente sem compressão secundária: crie o patch com `xdelta3 -S none` |
| BDF (bsdiff) | ❌ | ❌ | Não suportado (exige bzip2) |
| PMSR | ❌ | ❌ | Não suportado |

Se um patch (PPF ou RUP) já estiver aplicado na ROM, o programa avisa que ele foi aplicado ao contrário e que o resultado é a ROM original.

Se o patch for de um formato não suportado, ou usar um recurso não suportado (como compressão secundária do xdelta), o programa explica o motivo em vez de gerar um arquivo errado.

**Configurações do RomPatcher** (salvas no `.ini`, ao lado do programa)
- **Exigir checksum válido:** bloqueia o patch quando a ROM não confere.
- **Remover header da ROM antes de aplicar:** iNES/fwNES (NES), LNX (Lynx) e header de cópia (SNES). O patch é aplicado à ROM sem header e o header original é recolocado no resultado.
- **Adicionar header temporário:** para patches feitos em ROMs com header (NES/FDS, SNES, Lynx). O header é removido do resultado.
- **Corrigir checksum da ROM gerada:** Game Boy e Mega Drive.
- **Adicionar sufixo "(patched)" ao nome do arquivo.**

**Limites**
- Arquivos de até **1 GB** (o RomPatcher trabalha na memória).
- Imagens CUE com vários BINs devem ser corrigidas arquivo a arquivo: aplique o patch no BIN da faixa de dados.

**Verificação:** o motor de patches foi testado criando e aplicando de volta patches de todos os formatos (tamanho igual, maior e menor), e comparado com o RomPatcher.js 3.2.1 original: o JS aplicou os patches criados em C# e o C# aplicou os patches criados pelo JS. O VCDIFF foi conferido com o xdelta3.

**Créditos e licença:** RomPatcher.js © Marc Robledo, licença MIT. O texto da licença está em [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt). O ícone do RomPatcher pertence ao projeto original.

### Limitações e avisos

- O projeto é recente. Os testes automatizados usam discos criados para teste. O leitor de CD-i foi confirmado com um disco real; Wii, Jaguar CD, PC Engine CD, PC-FX, Xbox, GameCube, 3DO e a versão Linux ainda precisam de confirmação com mais discos reais.
- Um arquivo maior que o original muda de setor. Alguns jogos usam posições fixas e podem parar de funcionar.
- O reparo por silêncio é uma estimativa. Se o áudio não está no arquivo, não há como recuperá-lo.
- A cópia de CD físico não faz correção de offset nem lê subcanal (LibCrypt).
- **Guarde sempre uma cópia da imagem original.**

### Compilar

O código é em C# (Windows Forms) e compila com o Mono:

```sh
sh build.sh
```

O executável é gerado em `dist/`. Para gerar o AppImage:

```sh
sh packaging/fetch_libs.sh DIR
sh packaging/build_appimage.sh runtime-x86_64 DIR
```

O `runtime-x86_64` é o [runtime type 2 do AppImage](https://github.com/AppImage/type2-runtime/releases).

### Aviso legal

Use apenas com discos e jogos que você tem o direito de copiar e modificar. Este projeto **não inclui jogos, BIOS nem chaves de criptografia**. Quem usa a leitura de discos de Wii fornece a própria chave e é responsável por respeitar a lei do seu país. O projeto não tem vínculo com os fabricantes dos consoles citados. As marcas pertencem aos seus respectivos donos.

---

## English

**Disc Image Studio** is a portable program for **Windows** and **Linux (AppImage)** that opens, inspects, extracts and edits video game disc images. File and track editing targets the **PlayStation (PS1)**, including multi-track BIN/CUE. Images from many other consoles can be opened for browsing and extraction.

> ### ⚠️ Nintendo Wii: you need the key
> The files on a Wii disc are **encrypted**. Without the key, the program only shows the disc header (game title, ID, region and size) and **cannot list or extract files**.
>
> To list and extract, place one of these files next to the program (or the AppImage), holding your **console's common key**:
> - `wii_common_key.bin`: the key in binary, 16 bytes; or
> - `wii_common_key.txt`: the key as 32 hexadecimal digits.
>
> **The key is not included.** Use the one from your own console. Korean discs use a different key. If the key does not fit, the status bar says so. Only the game partition is read (the update partition is not shown), and Wii files are for browsing and extraction only.

### Features

**Disc images**
- Opens ISO, BIN/CUE (single or multiple BINs), BIN, IMG, CCD/IMG, GDI and CSO
- Keeps the original track layout when saving BIN/CUE
- Adds `_NOVO` ("new" in Portuguese) to saved image names, so originals are preserved
- Creates new PS1 images
- Rips a physical CD to BIN/CUE, one BIN per track (Windows only)
- Mounts the data track as a virtual drive (Windows only)

**Files and folders (PS1)**
- Add, replace, rename and remove files and folders
- Drag and drop into the program
- Drag out straight to a folder or the desktop (Windows only; on Linux use **Extract**)
- Duplicate names: replace, rename or skip, with an optional confirmation
- Unchanged files stay at the same disc sector
- XA/STR file support (video and audio)

**Tracks**
- Extract one, several or all tracks (full BIN, or WAV for audio)
- Add, replace, remove and reorder audio tracks (PS1)
- **Track repair:** splits a PS1 BIN/CUE that was saved as a single file, using the original CUE, the game's `.DA` files, or silence in the audio (an estimate)

**Interface**
- Brazilian Portuguese and English, following the system language
- Dark (default) and light themes
- Identifies the system and, when the disc provides it, the game region
- Portable: no installation; preferences are kept in an `.ini` file next to the program

### Supported systems

| System | What you can do |
|---|---|
| PlayStation (PS1) | Full file and track editing |
| PlayStation 2, PSP, PlayStation 3 (unencrypted ISO) | Browse and extract files |
| Sega Saturn, Sega CD / Mega-CD, Dreamcast (GDI) | Browse and extract files |
| Neo Geo CD, Amiga CD32 and other ISO9660 discs | Browse and extract files |
| Xbox / Xbox 360 | Browse and extract files; save as XISO |
| GameCube, 3DO, Philips CD-i | Browse and extract files |
| PC Engine CD / TurboGrafx-CD, PC-FX, Atari Jaguar CD | Browse and extract the tracks (audio as `.wav`, data as `.iso`). These discs have no file list |
| **Nintendo Wii** | **Only with the key** (see the notice above): browse and extract files. Without the key: identification only |

The region is shown for PS1, PS2, PSP, Saturn, Sega CD, Dreamcast, GameCube, Wii and PC-FX, when it can be identified.

**Unsupported formats:** RVZ, WIA, WDF, GCZ, WBFS, NKit, CDI, CHD, NRG, MDS/MDF, PBP, ZAR, WUD, WUX and WUA. For the Wii, use a full ISO.

### Getting started

**Windows**
1. Download the ZIP from the [Releases](../../releases) page and extract it anywhere.
2. Run `DiscImageStudio.exe`.
3. Open an image with the **Open** button, or drag the file onto the window.
4. Make your changes and click **Save**.

Requirements: Windows 8, 10 or 11 (.NET Framework 4.5 or newer). The executable is not digitally signed; if Windows SmartScreen shows a warning, click **More info** > **Run anyway**.

**Linux (AppImage)**
1. Download `DiscImageStudio-x86_64.AppImage`.
2. Make it executable: `chmod +x DiscImageStudio-x86_64.AppImage`.
3. Double-click it, or run it from a terminal.

The AppImage bundles Mono and the libraries it needs (x86_64, built on Ubuntu 20.04, glibc 2.29 or newer). Preferences are kept in an `.ini` file next to it. If it fails to start because FUSE is missing, run it with `--appimage-extract-and-run`. CD/DVD ripping, image mounting and dragging out of the window are not available on Linux.

### Shortcuts

| Key | Action |
|---|---|
| Ctrl+N | New image |
| Ctrl+O | Open image |
| Ctrl+S | Save as |
| Ctrl+W | Remove disc |
| Ctrl+A | Select all files |
| F2 | Rename |
| Delete | Remove |
| Enter | Open file or folder |
| Backspace | Go to the parent folder |

### 🩹 Built-in RomPatcher (v2.6)

Disc Image Studio includes **RomPatcher**, based on **[RomPatcher.js 3.2.1](https://github.com/marcrobledo/RomPatcher.js)** by **Marc Robledo**. It lets you **apply** and **create** patches for ROMs and disc images right inside the program, with no browser and no internet connection.

RomPatcher.js is written in JavaScript. Here, the patch formats were **rewritten in C#** (`src/Patching.cs`), and the engine works independently of the user interface. There is no JavaScript, embedded browser or extra dependency.

**How to open it:** the **RomPatcher** menu, next to **Help**.

| Menu item | What it does |
|---|---|
| **Apply Patch…** | Opens the window on the apply tab. If an image is open in the program, it is pre-filled as the ROM |
| **Create Patch…** | Opens the window on the create tab, to build a patch from an original and a modified file |
| **Settings…** | RomPatcher options (see below) |
| **Open stand-alone RomPatcher** | Opens RomPatcher in its own window, with its own taskbar button, that works alongside the main program |

**Applying a patch**
1. Pick the ROM (or ISO/BIN image) and the patch file, or drag both onto the window.
2. The program shows the format, the description and the checksum the patch expects, and compares it with your ROM's CRC32 (green = match, red = mismatch).
3. Click **Apply patch** and choose where to save. The suggested name is `RomName (patched).ext`; the original ROM is never modified.
4. If the ROM does not match and validation is not required, the program asks for confirmation first.

**Creating a patch:** pick the original and modified files, the format and, for RUP, a description. The patch is saved with the format's extension.

**Formats**

| Format | Apply | Create | Notes |
|---|:-:|:-:|---|
| IPS | ✅ | ✅ | Addresses up to 16 MB (0xFFFFFF) |
| EBP | ✅ | ✅ | IPS with JSON metadata; cannot shrink the file |
| UPS | ✅ | ✅ | With input and output CRC32 |
| BPS | ✅ | ✅ | Delta creation when the original is up to 4 MB; linear mode above that |
| APS (N64) | ✅ | ✅ | |
| APS (GBA) | ✅ | ❌ | Apply only |
| PPF | ✅ | ✅ | Versions 1, 2 and 3, with undo data |
| RUP (NINJA 2) | ✅ | ✅ | With MD5 |
| xdelta / VCDIFF | ✅ | ❌ | Without secondary compression only: create the patch with `xdelta3 -S none` |
| BDF (bsdiff) | ❌ | ❌ | Not supported (needs bzip2) |
| PMSR | ❌ | ❌ | Not supported |

If a patch (PPF or RUP) is already applied to the ROM, the program warns that it was applied backwards and that the result is the original ROM.

If a patch uses an unsupported format or feature (such as xdelta secondary compression), the program explains why instead of producing a wrong file.

**RomPatcher settings** (stored in the `.ini` next to the program)
- **Require valid checksum:** blocks the patch when the ROM does not match.
- **Remove ROM header before patching:** iNES/fwNES (NES), LNX (Lynx) and copier header (SNES). The patch is applied to the headerless ROM and the original header is put back on the result.
- **Add temporary header:** for patches made on headered ROMs (NES/FDS, SNES, Lynx). The header is removed from the result.
- **Fix checksum of the patched ROM:** Game Boy and Mega Drive.
- **Add "(patched)" suffix to the file name.**

**Limits**
- Files up to **1 GB** (RomPatcher works in memory).
- Multi-BIN CUE images are patched file by file: apply the patch to the data track's BIN.

**Verification:** the patch engine was tested by creating and re-applying patches of every format (same, larger and smaller size), and compared with the original RomPatcher.js 3.2.1: the JS applied the patches created in C#, and the C# applied the patches created by the JS. VCDIFF was checked against xdelta3.

**Credits and license:** RomPatcher.js © Marc Robledo, MIT license. The license text is in [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt). The RomPatcher icon belongs to the original project.

### Limitations and warnings

- This is a young project. Automated tests use purpose-built test discs. The CD-i reader was confirmed with a real disc; Wii, Jaguar CD, PC Engine CD, PC-FX, Xbox, GameCube, 3DO and the Linux build still need confirmation with more real discs.
- A file larger than the original moves to another sector. Some games rely on fixed positions and may stop working.
- Silence-based repair is an estimate. Audio that is not in the file cannot be recovered.
- Physical CD ripping does no offset correction and does not read subchannel data (LibCrypt).
- **Always keep a copy of the original image.**

### Building

Written in C# (Windows Forms) and built with Mono:

```sh
sh build.sh
```

The executable is written to `dist/`. To build the AppImage:

```sh
sh packaging/fetch_libs.sh DIR
sh packaging/build_appimage.sh runtime-x86_64 DIR
```

`runtime-x86_64` is the [AppImage type 2 runtime](https://github.com/AppImage/type2-runtime/releases).

### Legal notice

Use it only with discs and games you have the right to copy and modify. This project **includes no games, BIOS files or encryption keys**. Anyone using Wii disc reading supplies their own key and is responsible for complying with the law in their country. The project is not affiliated with any console maker. All trademarks belong to their respective owners.
