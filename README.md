# 🌲 Monitoramento Climático — Campos do Jordão

Sistema web leve e informativo de monitoramento meteorológico e geológico para **Campos do Jordão (SP)** e municípios vizinhos da Serra da Mantiqueira e do Vale do Paraíba. O projeto é composto por **duas visões independentes** hospedadas no mesmo repositório (GitHub Pages):

- **Visão do Usuário (`index.html`)** — painel didático, pensado para ser incorporado ao Google Sites e consultado pela população.
- **Visão do Administrador (`admin.html`)** — painel técnico com análise regional, abalos sísmicos globais (USGS), previsão oficial INPE/CPTEC, gráficos e tabela de municípios vizinhos.

> ⚠️ **Aviso importante:** este painel é apenas informativo. Os níveis de risco são estimativas baseadas em chuva acumulada e **não substituem** os alertas oficiais da Defesa Civil (199) nem do CEMADEN. Em situações de emergência, siga as orientações das autoridades locais.

---

## 📋 Funcionalidades

### 👤 Visão do Usuário (`index.html`)

- **Medidor ilustrativo 3D em SVG**: prisma retangular oblíquo (estilo croqui) com água interna em volume, superfície inclinada e arestas ocultas tracejadas. Cada **100 mm** de chuva equivale a **1 caixa d'água de 1.000 L em 10 m²**. Escala visual de 0 a 400 mm, com **marco dourado de memória da Virada de 2000 (453,2 mm)** no topo.
- **Tabela de dados horários** com separação explícita entre:
  - Chuva no instante (mm/h);
  - Acumulado 24h (mm);
  - Acumulado 72h (mm);
  - Acumulado 5 dias (mm);
  - Temperatura (°C) e vento (km/h).
- **Linha histórica do evento de 2000** no topo da tabela, com o acumulado de 453,2 mm em 5 dias.
- **Previsão oficial INPE/CPTEC** para Campos do Jordão (4 dias, máx/mín, condição do tempo e IUV), via API XML pública.
- **Mapa de Campos do Jordão** (Leaflet + OpenStreetMap) com contorno municipal do IBGE e marcador colorido por nível de risco.
- **Painel de memória histórica** sobre o incidente da virada de 1999/2000 (ZCAS, 453,2 mm em 5 dias, deslizamentos no Bairro do Britador) com links para CEMADEN, Defesa Civil SP, INPE/CPTEC e IBGE.

### 🛠️ Visão do Administrador (`admin.html`)

Protegida por tela de senha simples em JavaScript (senha padrão: `campos2026`, alterável no código).

- **Medidor ilustrativo 3D em SVG** idêntico ao da visão do usuário, porém refletindo o **maior acumulado de 5 dias entre todos os municípios monitorados** (pior cenário regional).
- **Tabela administrativa** com linha do evento de 2000, abalos sísmicos globais (USGS) e dados horários de Campos do Jordão com colunas de chuva (instante, 24h, 72h, 5 dias), temperatura, vento, UV e evento sísmico.
- **Faixa compacta de previsão INPE/CPTEC** acima da tabela.
- **Mapa regional** (Leaflet + OpenStreetMap) com os **contornos municipais via IBGE** para Campos do Jordão e 10 municípios vizinhos, com marcadores coloridos por risco 72h.
- **Tabela de municípios vizinhos** com chuva no instante, vento, acumulados (hoje, 3 dias, 5 dias) e badge de risco 72h.
- **Gráficos (Chart.js)**:
  1. Barras — chuva acumulada em 5 dias por município (cores por risco);
  2. Linha — variação de temperatura nas últimas 48h em Campos do Jordão.
- **Mapa sísmico global (USGS)** — substitui o antigo gráfico de dispersão. Plota cada abalo sísmico dos últimos 7 dias (M2.5+) na **localização geográfica exata**, com:
  - Círculos proporcionais à magnitude;
  - Cores por faixa (verde → amarelo → laranja → vermelho → roxo → preto);
  - Anel pulsante extra para eventos M6.0+;
  - Popup com magnitude, local, profundidade, data/hora, alerta de tsunami (se houver) e link direto para a USGS;
  - Botão 🌍 para voltar à visão mundial;
  - Legenda de cores e indicação da fonte.

### 🎯 Municípios monitorados no painel administrativo

- Campos do Jordão (município-sede, em destaque)
- Santo Antônio do Pinhal
- São Bento do Sapucaí
- Pindamonhangaba
- Tremembé
- Taubaté
- Guaratinguetá
- Aparecida
- Lorena
- Caçapava
- Monteiro Lobato

---

## 🧠 Como o risco é calculado

A classificação usa a **chuva acumulada em 72 horas**:

| Chuva acumulada em 72 h | Nível de risco |
|--------------------------|----------------|
| Menos de 50 mm           | 🟢 Baixo |
| 50 mm a 79,9 mm          | 🟡 Moderado |
| 80 mm a 149,9 mm         | 🔴 Alto |
| 150 mm a 199,9 mm        | 🟣 Muito Alto |
| 200 mm ou mais           | ⚫ Extremamente Alto |

### Origem dos limiares

- **80 mm / 72 h** — valor amplamente citado na literatura técnica sobre a Serra da Mantiqueira (Campos do Jordão) e associado a limiares operacionais do CEMADEN.
- **50 mm / 72 h** — faixa intermediária de monitoramento preventivo.
- **150 mm e 200 mm / 72 h** — **extensões operacionais** propostas neste projeto para diferenciar eventos extremos. Não são limiares oficiais do CEMADEN e devem ser revistos conforme dados locais da Defesa Civil e do CEMADEN.

> **Limitação:** o cálculo considera apenas a chuva acumulada. Não são avaliados umidade do solo, declividade, cobertura vegetal, histórico de escorregamentos ou outros fatores que influenciam o risco real. O resultado deve ser tratado como **indicativo**, nunca como alerta oficial.

---

## 🛰️ Fontes dos dados

| Dado | Fonte | Observação |
|---|---|---|
| Chuva horária, acumulados 24h/72h/5 dias, temperatura, vento, UV | **Open-Meteo** (`api.open-meteo.com`) | Integra modelos DWD ICON, NOAA GFS, ECMWF IFS e outros serviços meteorológicos nacionais. Dados horários reais com `past_days=5`. |
| Previsão oficial de 4 dias (máx/mín/IUV/condição) | **INPE/CPTEC** (`servicos.cptec.inpe.br/XML`) | API XML pública. Não fornece chuva horária acumulada por município. |
| Abalos sísmicos globais (últimos 7 dias, M2.5+) | **USGS** (`earthquake.usgs.gov`) | Feed GeoJSON público `2.5_week.geojson`. |
| Contornos municipais | **IBGE** (`servicodados.ibge.gov.br/api/v3/malhas`) | Malhas GeoJSON oficiais por código IBGE do município. |
| Mapa base | **OpenStreetMap** via **Leaflet** | Tiles públicos. |

Todas as fontes são públicas e gratuitas, sem necessidade de chave de API.

> **Nota sobre o INPE:** o INPE/CPTEC não disponibiliza API pública de chuva horária acumulada por município. Por isso, os dados horários e os acumulados que alimentam o medidor 3D e a tabela vêm do Open-Meteo (modelos meteorológicos internacionais após assimilação de dados). A previsão oficial do INPE é exibida em paralelo, no painel dedicado.

---

## 🚀 Como publicar no GitHub Pages

1. Crie um repositório público no GitHub (ex.: `monitor-campos-jordao`).
2. Adicione na raiz os arquivos:
   - `index.html`
   - `admin.html`
   - `README.md`
3. Vá em **Settings → Pages**.
4. Em **Source**, selecione **Deploy from a branch**.
5. Escolha o branch `main` e a pasta `/ (root)`.
6. Salve e aguarde 1–2 minutos.
7. As páginas estarão disponíveis em:
   - **Usuário:** `https://SEU-USUARIO.github.io/monitor-campos-jordao/`
   - **Admin:** `https://SEU-USUARIO.github.io/monitor-campos-jordao/admin.html`

> Após atualizações no código, use **Ctrl + F5** no navegador para limpar o cache.

---

## 🧩 Como incorporar no Google Sites

1. Abra o editor do Google Sites.
2. Clique em **Inserir → Incorporar → Por URL**.
3. Cole a URL da **visão do usuário** (não a do admin).
4. Ajuste o tamanho do bloco de incorporação conforme necessário.
5. Publique o site.

> O Google Sites executa o conteúdo incorporado em um iframe. Como o painel é totalmente estático e não depende de popups ou redirecionamentos, ele funciona bem nesse ambiente. Os links externos abrem em nova aba (`target="_blank"`).

---

## 🔒 Sobre a privacidade do painel administrativo

O GitHub Pages é **público por natureza** — qualquer pessoa com a URL `admin.html` consegue acessá-la. O painel tem uma **tela de senha simples em JavaScript** (senha padrão `campos2026`), que serve apenas para afastar curiosos casuais; **não é segurança real**.

Para proteção forte, há três caminhos possíveis:
1. **Cloudflare Pages com Access** (autenticação real na borda);
2. **Netlify com Identity** (login integrado);
3. **Google Cloud Run com IAP** (Identity-Aware Proxy).

A senha pode ser alterada diretamente no código, na linha:
```javascript
const SENHA_ADMIN = "campos2026";