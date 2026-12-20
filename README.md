# THE IP SUPREME TV

Playlist IPTV em formato M3U com **11 758 canais** organizados em **172 grupos** (General, News, Entertainment, Music, Movies, Religious, Kids, Sports, Series, Documentary, Regional & International, entre outros).

## Ficheiro

- [`the-ip-supreme-tv.m3u`](./the-ip-supreme-tv.m3u) — playlist completa

## Como usar

### Link direto (raw)

```
https://raw.githubusercontent.com/MundumIgnotum/the-ip-supreme-tv/main/the-ip-supreme-tv.m3u
```

Cola este link num leitor IPTV compatível com M3U (VLC, TiviMate, IPTV Smarters, OTT Navigator, Televizo, Kodi com PVR IPTV Simple Client, etc.).

### Guia de programação (EPG)

A playlist já inclui o EPG no cabeçalho:

```
https://epg.kanya.io/us/guide.xml.gz
```

## Estrutura

- Cabeçalho `#EXTM3U` com o URL do EPG
- Entradas `#EXTINF` com `tvg-id`, `tvg-name`, `tvg-logo` e `group-title` quando disponíveis
- Duplicados removidos

## Aviso

Os streams apontam para fontes públicas na Internet (por exemplo `iptv-org`, `manasat.com` e outras). Os canais podem ficar offline, mudar de endereço ou deixar de estar disponíveis a qualquer momento — esta lista é apenas um agregador de links públicos, sem alojar qualquer conteúdo.
