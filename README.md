# Penner Apps — instaladores

Repositório central dos instaladores dos apps da casa. Cada app tem a sua própria
"pasta" (uma release) com os arquivos correspondentes.

| App | Pasta (release) | O que tem dentro |
|---|---|---|
| **PennerFlix** (Jellyfin) | [`pennerflix`](../../releases/tag/pennerflix) | App para Windows, instalador das TVs (Samsung Tizen / Android TV), APKs e o `.wgt` |
| **Penner Music** (Navidrome) | [`penner-music`](../../releases/tag/penner-music) | APK do cliente, PWA web e fontes |

## PennerFlix

### Assistir no PC (Windows 10/11)
Baixe **`Instalador_PennerFlix_Windows.exe`**, execute e siga o assistente. O app
abre conectado ao servidor da família, com ícone próprio, atalho na Área de
Trabalho e no Menu Iniciar, e desinstalador.

Atalhos dentro do app: `F11` alterna tela cheia, `F12` abre a mesma página no
navegador padrão.

### Instalar nas TVs
Baixe **`Instalador_PennerFlix_TV.exe`**. Ele varre a rede local, lista as TVs
encontradas e instala em Samsung (Tizen) ou Android TV / Fire TV / Box.

### Arquivos diretos
- `PennerFlix_AndroidTV.apk` — Android TV, Fire TV e boxes Android
- `PennerFlix_Mobile.apk` — celular/tablet Android
- `PennerFlix_Samsung_Tizen.wgt` — pacote para instalar via Tizen Studio
- `LEIA-ME_INSTALACAO_TV.txt` — passo a passo da instalação nas TVs

Página de status e downloads do servidor: <https://pennerserver2.tail69feb4.ts.net/monitor#services>

---
Downloads servidos pelo CDN do GitHub (gratuito, sem limite de banda).
