[README.md](https://github.com/user-attachments/files/36380824/README.md)
# Disc Image Studio

<img width="993" height="686" alt="01" src="https://github.com/user-attachments/assets/7af6b26f-5178-4388-8e6c-4a058f492dfa" />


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
