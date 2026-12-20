# THE IP SUPREME TV

Playlist IPTV em formato M3U com **26 067 entradas** (18 771 canais de TV ao vivo, 2 669 filmes VOD e 4 627 entradas de séries) organizadas em **361 grupos**.

## Ficheiro

- [`the-ip-supreme-tv.m3u`](./the-ip-supreme-tv.m3u) — playlist completa (~6,2 MB)

## Como usar

### Link direto (raw)

```
https://raw.githubusercontent.com/MundumIgnotum/the-ip-supreme-tv/main/the-ip-supreme-tv.m3u
```

Cola este link num leitor IPTV compatível com M3U (VLC, TiviMate, IPTV Smarters, OTT Navigator, Televizo, Kodi com PVR IPTV Simple Client, etc.).

### Guia de programação (EPG)

A playlist já inclui o EPG no cabeçalho:

```
https://dearbulut.github.io/iptv/epg/guide.xml.gz
```

## Conteúdo

- **TV ao vivo** — canais de todo o mundo agrupados por tema e país (General, News, Entertainment, Music, Movies, Religious, Kids, Sports, Documentary, Italy, etc.)
- **FILMES (VOD)** — clássicos e filmes de domínio público (maioritariamente alojados em `archive.org`)
- **SÉRIES** — coleções de séries, desenhos animados e episódios clássicos, muitos de domínio público (por exemplo `archive.org`)

## Estrutura

- Cabeçalho `#EXTM3U` com o URL do EPG e linha `#PLAYLIST`
- Entradas `#EXTINF` com `tvg-id`, `tvg-name`, `tvg-logo` e `group-title` quando disponíveis
- Algumas entradas usam `#EXTVLCOPT` (por exemplo `http-user-agent`) para compatibilidade com o servidor de origem

## Aviso

Os streams apontam para fontes públicas na Internet (por exemplo `iptv-org`, `archive.org`, `manasat.com`, `jmp2.uk` e outras). Os canais podem ficar offline, mudar de endereço ou deixar de estar disponíveis a qualquer momento — esta lista é apenas um agregador de links públicos, sem alojar qualquer conteúdo.
