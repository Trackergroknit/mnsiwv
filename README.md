> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Crypto Alerts: crypto and B3 stock monitor with AI and Telegram alerts

It monitors cryptocurrencies on Coinbase (or any exchange supported by [`ccxt`](https://github.com/ccxt/ccxt))
and stocks, FIIs, and ETFs on B3,
filters signals using technical indicators, asks an AI (OpenAI) to validate each signal (chart +
news + sentiment), and sends **buy/sell** alerts on Telegram. Each alert becomes a
**simulated** trade (paper trading) so you can measure actual performance before risking money.

> ⚠️ No strategy, with or without AI, guarantees profit. Alerts are decision support, not
> financial advice. The project **does not execute real orders**.

## How it works

```
A cada 5 min: velas fechadas da corretora
   │
   ├─ Triagem por indicadores (RSI, EMA 9/21, MACD, Bollinger)
   │     sem sinal → não faz nada (custo zero)
   │
   └─ Sinal candidato → agente de IA (OpenAI)
         • analisa tendência (EMA50/200), volume e as últimas 30 velas
         • lê o Fear & Greed e pesquisa notícias recentes na web
         • decide COMPRA / VENDA / AGUARDAR, com confiança, motivos, riscos, stop e alvo
              │
              └─ confiança ≥ mínima → alerta no Telegram + operação simulada
```

Simulated positions are closed at the stop, at the target, or on a sell signal, with fees included.

The analysis, trigger, and paper trade alerts include a **📲 Open on Coinbase** button that takes you straight
to the coin's page on regular Coinbase (the same one as the app, with the Buy/Sell button). The bot never sends orders: the decision and the click are yours.

## Installation

```bash
git clone https://github.com/joaofelipeiaa/crypto_alerts.git ~/crypto_alerts
cd ~/crypto_alerts
python3 -m venv .venv          # ou: uv venv .venv
.venv/bin/pip install -r requirements.txt   # ou: uv pip install --python .venv/bin/python -r requirements.txt
cp .env.example .env && nano .env
```

Requires Python 3.10+.

### Telegram
1. In Telegram, talk to **@BotFather** → `/newbot` → copy the token to `TELEGRAM_BOT_TOKEN`.
2. Send any message to your bot.
3. Open `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy the number in `"chat":{"id": ...}`
   to `TELEGRAM_CHAT_ID`.

### OpenAI
| `/carteira` | suas moedas reais; `/carteira ZCAT 0.0185` registra (preço médio), `/carteira remover ZCAT` tira |
| `/perfil` | perfil de risco atual; `/perfil moderado` troca (admin) |
| `/analise BTC` | análise da IA na hora (não abre operação; admin) |
| `/moedas` | ativos monitorados |
| `/adicionar XRP DOGE` | passa a monitorar uma ou mais moedas (valida na corretora) |
| `/remover XRP` | para de monitorar |

O bot só responde ao `TELEGRAM_CHAT_ID` configurado.

A lista de moedas fica salva no banco (`crypto_alerts.db`). O `SYMBOLS` do `.env` só define a
lista inicial, usada na primeira execução; depois disso, gerencie pelo bot. Máximo de 30 moedas.

## Viés, gatilhos, placar e perfis

- **Carteira** (`/carteira`): cada membro registra as moedas que tem e o preço médio. VENDA só é avisado
  para moedas que alguém tem (a mensagem marca quem), e a IA considera o preço médio de cada um.
  Para quem não tem a moeda, VENDA não serve para nada e fica em silêncio.
- **Compra na reversão**: além dos sinais comuns, a triagem procura a "compra no fundo" com
  confirmação: sobrevenda recente e uma vela de alta forte, que fecha acima da máxima anterior e da
  EMA9, sem fazer nova mínima. A IA decide, com stop logo abaixo da mínima recente. Em tendência de baixa
  forte essas compras falham com frequência: o `/placar` e o `/desempenho` mostram se estão valendo a pena.
- **Limite de gatilhos**: no máximo uma análise por gatilho por moeda a cada
  `TRIGGER_MIN_INTERVAL_MIN` (120 min), para não perseguir uma queda contínua.

- **Alvo mínimo**: uma COMPRA só é aprovada se o alvo for pelo menos `MIN_TARGET_FEE_MULT` (2) vezes a taxa de
  ida e volta (com `PAPER_FEE_PCT=0.6`: alvo de +2,4% ou mais). Alvos menores viram AGUARDAR: não pagam as taxas.
- **Stop é o plano**: com uma compra aberta, o gatilho de baixa nunca fica acima do stop, e a IA não manda
  VENDA antes do stop sem um fato novo forte. Evita comprar no rompimento e vender na primeira oscilação.

- **Viés** (-100 a +100): toda análise diz para que lado o ativo está inclinado, mesmo quando a decisão é AGUARDAR.
- **Gatilhos**: a IA marca um preço acima (confirmação de alta) e outro abaixo (piora do cenário).
  Se o preço cruzar um deles, o bot reanalisa na hora. Só avisa se a nova análise der COMPRA ou VENDA
  (AGUARDAR fica registrado em silêncio). Valem por `TRIGGER_TTL_HOURS`.
- **Memória**: cada análise recebe as análises anteriores da IA para o mesmo ativo (até 4, das últimas
  72h) e quanto o preço andou desde cada uma, para manter coerência e corrigir leituras que erraram.
- **Gatilhos automáticos** (`AUTO_TRIGGERS`): moedas sem gatilho da IA ganham, sem custo de IA, uma faixa
  na máxima/mínima das últimas 30 velas do tempo gráfico maior (~2,5 dias com velas de 30m). Romper a faixa
  dispara uma análise. Depois disso valem os níveis da IA. No `/gatilhos`: 🧠 = IA, 📏 = automático.
- **Placar** (`/placar`): 24h e 72h depois de cada análise, o bot confere o preço. Compara os sinais de
  compra que a IA aprovou com os que ela descartou. Se os descartados sobem tanto quanto os aprovados,
  a IA está cautelosa demais; se sobem menos, o filtro está funcionando.
- **Perfis** (`/perfil`):
  - `conservador`: só compra a favor da tendência maior; poucos alertas.
  - `moderado`: aceita repiques/reversões contra a tendência, com stop mais curto.
  - `agressivo`: aceita confirmação parcial e momentum; mais alertas e mais erros (confiança mínima "baixa").

  Cada análise e trade simulado guarda o perfil usado: `/placar moderado` e `/desempenho` comparam os perfis.

## Tokens de DEX

Alguns tokens aparecem no app da Coinbase mas não na corretora (ex.: memecoins da Solana como ZCAT): o app
compra por uma DEX. Para esses, o `/adicionar` busca o token no [GeckoTerminal](https://www.geckoterminal.com)
(gratuito) e usa as velas da pool com mais volume. Travas:

- só aceita tokens com volume de 24h acima de `DEX_MIN_VOLUME_USD` (padrão US$ 500 mil);
- o paper trading usa `DEX_FEE_PCT` (padrão 2%) por lado, por causa da taxa do app e do slippage;
- os alertas vêm marcados com ⚠️ DEX e a IA recebe volume, liquidez e valor de mercado para pesar o risco;
- o bot mostra o endereço do contrato ao adicionar: confira no app que é o mesmo token.

## Ações, FIIs e ETFs da B3

`/adicionar PETR4 VALE3 BOVA11 IVVB11` monitora ativos da B3 junto com as criptos. Os dados vêm da API de
gráficos do Yahoo Finance (gratuita, sem cadastro, com ~15 min de atraso). Diferenças em relação a cripto:

- só analisa no horário do pregão (10h às 17h, dias úteis); à noite, fim de semana e feriado fica parado;
- no lugar do Fear & Greed, a IA recebe Ibovespa e dólar, e pesa balanços, dividendos e notícias da empresa;
- o paper trading usa `B3_FEE_PCT` (0,05% por lado: corretagem zero + emolumentos) e converte o resultado para
  dólar, para somar com as criptos no `/desempenho`;
- o botão do alerta abre o gráfico no TradingView (compre pela sua corretora);
- a abertura do pregão pode vir com salto (gap) que passa por cima do stop.

## Usar em um grupo

1. Crie o grupo no Telegram e adicione o bot como membro.
2. No grupo, mande `/id`. O bot responde com o ID do grupo (começa com `-`) e com o seu ID de usuário.
3. No `.env`: `TELEGRAM_CHAT_ID=<ID do grupo>` e `TELEGRAM_ADMIN_IDS=<seu ID>`.
4. Reinicie: `systemctl --user restart crypto-alerts`.
5. No @BotFather, use `/setjoingroups` → **Disable** para ninguém adicionar o bot em outros grupos.

Todos do grupo recebem os alertas e podem usar `/status`, `/desempenho` e `/moedas`. Só os IDs em
`TELEGRAM_ADMIN_IDS` podem usar `/analise` (que gasta créditos da OpenAI), `/adicionar` e `/remover`.
Se o grupo virar supergrupo, o ID muda: o novo aparece nos logs e no `/id`.

## Configuração

Todas as opções ficam no `.env` (veja os comentários em [`.env.example`](.env.example)): ativos,
timeframe, intervalo, confiança mínima, cooldown, valor por operação simulada, modelo da IA etc.

## Custos
- Dados da Coinbase (públicos), da B3 (Yahoo Finance), Telegram e Fear & Greed: grátis.
- IA: paga por análise, e só roda quando há sinal candidato ou gatilho. A busca de notícias na web é a
  parte mais cara: ela roda no máximo a cada `NEWS_CACHE_HOURS` (6h) por moeda, e nas outras análises a IA
  reaproveita as notícias já encontradas (cerca de 1/4 dos tokens). `MAX_AI_CALLS_DAY` (40) é o teto de
  análises automáticas por dia (`/analise` sempre busca e não conta no teto). O log mostra os tokens de
  cada análise. Para reduzir mais: menos moedas, `AI_WEB_SEARCH=false` ou aumente `COOLDOWN_CANDLES`.

## Segurança
- **Nunca** suba o `.env` (já está no `.gitignore`). Ele contém o token do bot e a chave da OpenAI.
- Se um segredo vazar, revogue na hora: `/revoke` no @BotFather e apague a chave no painel da OpenAI.
- O projeto só lê dados públicos da corretora; não precisa de chave da Coinbase.

## Arquivos
| Arquivo | Função |
|---|---|
| `main.py` | loop principal e comandos do Telegram |
| `market.py` | velas (ccxt, GeckoTerminal, Yahoo/B3), indicadores, Fear & Greed, Ibovespa e dólar |
| `assets.py` | identifica se o ativo é cripto ou da B3 |
| `triage.py` | regras que geram o sinal candidato |
| `agent.py` | agente de IA (OpenAI Responses API + busca na web) |
| `paper.py` | SQLite: sinais, placar, gatilhos, perfil e paper trading |
| `profiles.py` | regras de cada perfil de risco |
| `notifier.py` | envio/recebimento no Telegram |
| `testar.py` | verificação da instalação |


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
