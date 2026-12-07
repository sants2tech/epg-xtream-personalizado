# EPG Xtream Personalizado — KamuflaTV

Este repositório gera e publica diariamente uma grade XMLTV a partir da lista ao vivo Xtream usada pela KamuflaTV.

## Como funciona

1. O gerador consulta novamente `get_live_streams` a cada execução e acompanha os IDs atuais dos canais.
2. Usa primeiro a programação XMLTV do provedor, associando os registros ao `stream_id` Xtream.
3. Para canais ainda sem grade, consulta fontes XMLTV complementares: FreeEPG Brasil, IPTV-EPG.org, IPTV-ORG MeuGuia e Claro, BrazilTVEPG (Claro TV+, Vivo Play, Globoplay, Pluto TV, +SBT, XSports e seleção EPG Brasil), EPG Share, epg.pw, rootcoder e systemof.
4. Aplica aliases e IDs XMLTV preferenciais configurados em `config.json` por meio de `channel_alias_library`, sem fuzzy global entre afiliadas regionais.
5. Consulta o EPG curto Xtream para canais que continuam sem programação após as fontes XMLTV.
6. Gera `public/epg.xml`, `public/epg-stremio.json` e relatórios de cobertura.

Registros como **No Data**, **No Programmes**, **Programação contínua** e títulos equivalentes são descartados: não contam como cobertura e não bloqueiam a tentativa de fallback. Se nenhuma fonte oferece dados reais, o canal permanece identificado como sem EPG. O gerador não inventa títulos nem horários.

## Janela de programação

O XMLTV é solicitado com `prev_days=1` e `next_days=3`, cobrindo **ontem, hoje, amanhã e depois de amanhã**. O workflow atualiza a grade diariamente às **06:20 UTC (03:20 em Brasília)**. A KamuflaTV sincroniza o snapshot local às **05:00 (horário de Brasília)**.

## Secrets necessários

Em **Settings → Secrets and variables → Actions**, mantenha estes três secrets apontando para a mesma conta Xtream usada pela KamuflaTV:

| Secret | Conteúdo |
|---|---|
| `XTREAM_BASE_URL` | URL base do servidor, sem `/player_api.php` |
| `XTREAM_USERNAME` | Usuário da conta |
| `XTREAM_PASSWORD` | Senha da conta |

Não coloque credenciais no código, no XMLTV ou em arquivos públicos.

## Arquivos publicados

- `public/epg.xml`: guia XMLTV.
- `public/epg-stremio.json`: índice leve por ID Xtream, usado pela KamuflaTV.
- `public/canais_com_epg.csv`: canais com programação.
- `public/canais_sem_epg.csv`: canais sem programação real.
- `public/canais_xmltv_disponiveis.csv`: IDs e nomes XMLTV encontrados no provedor.

## Limitações de cobertura

A cobertura depende de a emissora, o provedor ou uma fonte XMLTV publicar horários reais. Parte da lista ao vivo pode conter rádios, transmissões de eventos, canais temporários ou canais temáticos 24h sem uma grade oficial; esses itens podem continuar sem EPG. Os relatórios identificam esses canais em vez de apresentar horários inventados.

Fontes complementares independentes podem alterar disponibilidade e conteúdo:
- [BrazilTVEPG](https://github.com/limaalef/BrazilTVEPG)
- [IPTV-EPG.org](https://iptv-epg.org/guides)
- [IPTV-ORG EPG](https://github.com/iptv-org/epg)

## Integração com a KamuflaTV

A aplicação consome o XMLTV em:

`https://raw.githubusercontent.com/sants2tech/epg-xtream-personalizado/main/public/epg.xml`

O snapshot leve é publicado em:

`https://raw.githubusercontent.com/sants2tech/epg-xtream-personalizado/main/public/epg-stremio.json`

A biblioteca de identidade usada pelo site é regenerada no próprio repositório `sants2tech/kamuflatv`, a partir dos IDs e nomes atuais do feed Xtream. Ela não reutiliza o antigo catálogo FrostStream.

## Diagnóstico local

```bash
pip install -r requirements.txt
export XTREAM_BASE_URL='https://servidor:porta'
export XTREAM_USERNAME='seu_usuario'
export XTREAM_PASSWORD='sua_senha'
python src/gerar_epg.py
```
