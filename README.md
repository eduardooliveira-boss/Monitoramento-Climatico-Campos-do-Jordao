# 🌲 Monitoramento Climático — Campos do Jordão

Painel web leve e informativo que exibe **dados meteorológicos reais** para 10 localidades principais de Campos do Jordão (SP), com foco em **chuva acumulada** e uma estimativa simples de risco baseada em limiares de referência do CEMADEN para a Serra da Mantiqueira.

O projeto é uma página estática (HTML + CSS + JavaScript), pensada para ser hospedada no **GitHub Pages** e incorporada ao **Google Sites** via iframe.

> ⚠️ **Aviso importante:** este painel é apenas informativo. Os níveis de risco são estimativas baseadas em chuva acumulada e **não substituem** os alertas oficiais da Defesa Civil (199) nem do CEMADEN. Em situações de emergência, siga as orientações das autoridades locais.

---

## 📋 Funcionalidades

- **Mapa interativo** (Leaflet + OpenStreetMap) centralizado em Campos do Jordão, com o contorno do município obtido da API de malhas do IBGE.
- **10 localidades principais** marcadas no mapa com cores indicando o nível de risco.
- **Cards por localidade** exibindo:
  - Chuva acumulada nas últimas 24 h;
  - Chuva acumulada nas últimas 72 h;
  - Temperatura atual;
  - Velocidade do vento;
  - Nível de risco estimado.
- **Tabela histórica** com os últimos 7 dias de chuva por localidade (dados reais).
- **Aviso legal** fixo no topo da página.

---

## 🧠 Como o risco é calculado

A lógica é intencionalmente simples e transparente. A classificação usa a **chuva acumulada em 72 horas**:

| Chuva acumulada em 72 h | Nível de risco |
|--------------------------|----------------|
| Menos de 50 mm           | 🟢 Baixo |
| 50 mm a 79,9 mm          | 🟡 Moderado |
| 80 mm a 149,9 mm         | 🔴 Alto |
| 150 mm a 199,9 mm        | 🟣 Muito Alto |
| 200 mm ou mais           | ⚫ Extremamente Alto |

### Origem dos limiares

- **80 mm / 72 h** — valor amplamente citado na literatura técnica sobre a Serra da Mantiqueira (Campos do Jordão) e associado a limiares operacionais do CEMADEN. É o limiar consolidado que separa "atenção" de "alerta".
- **50 mm / 72 h** — faixa intermediária de monitoramento preventivo.
- **150 mm e 200 mm / 72 h** — **extensões operacionais** propostas neste projeto para diferenciar eventos extremos. Não são limiares oficiais do CEMADEN e devem ser revistos conforme dados locais da Defesa Civil e do CEMADEN.

> **Limitação:** o cálculo considera apenas a chuva acumulada. Não são avaliados umidade do solo, declividade, cobertura vegetal, histórico de escorregamentos ou outros fatores que influenciam o risco real. Por isso, o resultado deve ser tratado como **indicativo**, nunca como alerta oficial.

---

## 🛰️ Fonte dos dados

- **Clima e chuva:** [Open-Meteo](https://open-meteo.com/) — endpoint `forecast` com `past_days=7`, `hourly=precipitation` e `current=temperature_2m,wind_speed_10m`, consultado para múltiplas coordenadas em uma única requisição.
- **Contorno do município:** [API de Malhas do IBGE](https://servicodados.ibge.gov.br/api/v3/malhas/municipios/3509700) (código IBGE de Campos do Jordão: `3509700`).
- **Mapa base:** [OpenStreetMap](https://www.openstreetmap.org/) via [Leaflet](https://leafletjs.com/).

Todas as fontes são públicas e gratuitas, sem necessidade de chave de API.

---

## 🚀 Como publicar no GitHub Pages

1. Crie um repositório público no GitHub (ex.: `monitor-campos-jordao`).
2. Adicione o arquivo `index.html` (o código do painel) na raiz do repositório.
3. Vá em **Settings → Pages**.
4. Em **Source**, selecione **Deploy from a branch**.
5. Escolha o branch `main` e a pasta `/ (root)`.
6. Salve e aguarde alguns minutos.
7. O painel estará disponível em: