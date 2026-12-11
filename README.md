# 🌲 Monitoramento Climático — Campos do Jordão

Painel web leve e informativo que exibe **dados meteorológicos reais** para 10 localidades principais de Campos do Jordão (SP), com foco em **chuva acumulada** e uma estimativa simples de risco baseada em limiares de referência do CEMADEN para a Serra da Mantiqueira.

O projeto é uma página estática (HTML + CSS + JavaScript), pensada para ser hospedada no **GitHub Pages** e incorporada ao **Google Sites** via iframe.

> ⚠️ **Aviso importante:** este painel é apenas informativo. Os níveis de risco são estimativas baseadas em chuva acumulada e **não substituem** os alertas oficiais da Defesa Civil (199) nem do CEMADEN. Em situações de emergência, siga as orientações das autoridades locais.

---

## 📋 Funcionalidades

- **Mapa interativo** (Leaflet + OpenStreetMap) centralizado em Campos do Jordão, com o contorno do município obtido da API de malhas do IBGE.
- **10 localidades principais** marcadas no mapa com cores indicando o nível de risco (baixo, moderado, alto).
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

A lógica é intencionalmente simples e transparente:

| Chuva acumulada em 72 h | Nível de risco |
|--------------------------|----------------|
| Menos de 50 mm           | 🟢 Baixo       |
| 50 mm a 79,9 mm          | 🟡 Moderado    |
| 80 mm ou mais            | 🔴 Alto        |

O limiar de **80 mm em 72 h** é usado como referência para a região da Serra da Mantiqueira (Campos do Jordão), com base em literatura técnica e nos limiares operacionais associados ao CEMADEN.

> **Limitação:** o cálculo considera apenas a chuva acumulada. Não são avaliados umidade do solo, declividade, cobertura vegetal, histórico de escorregamentos ou outros fatores que influenciam o risco real. Por isso, o resultado deve ser tratado como **indicativo**, nunca como alerta oficial.

---

## 🛰️ Fonte dos dados

- **Clima e chuva:** [Open-Meteo](https://open-meteo.com/) — endpoint `forecast` com `past_days=7` e `hourly=precipitation`, consultado para múltiplas coordenadas em uma única requisição.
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
   ```
   https://SEU-USUARIO.github.io/monitor-campos-jordao/
   ```

---

## 🧩 Como incorporar no Google Sites

1. Abra o editor do Google Sites.
2. Clique em **Inserir → Incorporar → Por URL**.
3. Cole a URL gerada pelo GitHub Pages.
4. Ajuste o tamanho do bloco de incorporação conforme necessário.
5. Publique o site.

> O Google Sites executa o conteúdo incorporado em um iframe. Como o painel é totalmente estático e não depende de popups ou redirecionamentos, ele funciona bem nesse ambiente.

---

## 🛠️ Estrutura do projeto

```
monitor-campos-jordao/
├── index.html   # Página completa (HTML + CSS + JavaScript)
└── README.md    # Este arquivo
```

Não há dependências de build, `node_modules`, frameworks ou etapa de compilação. Basta abrir o `index.html` em qualquer navegador moderno.

---

## ✏️ Como personalizar

### Alterar as localidades monitoradas

No início do `<script>`, edite o array `LOCATIONS`:

```js
const LOCATIONS = [
    { name: "Vila Abernéssia", lat: -22.74186, lng: -45.59465 },
    { name: "Vila Capivari",   lat: -22.71752, lng: -45.56844 },
    // adicione ou remova entradas conforme necessário
];
```

O Open-Meteo aceita múltiplas coordenadas em uma única requisição, então aumentar o número de localidades não exige mudanças adicionais no código — apenas observe que mais coordenadas tornam a resposta um pouco mais pesada.

### Ajustar os limiares de risco

No início do `<script>`:

```js
const THRESHOLD_ALTO = 80;      // mm / 72h → risco alto
const THRESHOLD_MODERADO = 50;  // mm / 72h → risco moderado
```

Altere os valores conforme a referência técnica que desejar adotar, documentando a fonte no README.

---

## 🧪 Testando localmente

Como o projeto é estático, você pode:

- Abrir o `index.html` diretamente no navegador; **ou**
- Servir a pasta com um servidor local simples, por exemplo:
  ```bash
  python -m http.server 8000
  ```
  e acessar `http://localhost:8000`.

---

## 📌 Limitações conhecidas

- O risco é calculado **apenas** com base na chuva acumulada em 72 h.
- A série histórica exibida cobre **7 dias** (limite da consulta `past_days` usada).
- A API do Open-Meteo pode apresentar instabilidade ocasional; nesse caso, os cards exibem uma mensagem de erro em vez de dados.
- Não há cache local: cada carregamento consulta a API novamente.

---

## 📄 Licença

Este projeto é de uso livre para fins educacionais e informativos. Os dados exibidos pertencem às respectivas fontes (Open-Meteo, IBGE, OpenStreetMap) e estão sujeitos às suas próprias licenças de uso.

---

## 🙌 Créditos

- Dados meteorológicos: [Open-Meteo](https://open-meteo.com/)
- Malha municipal: [IBGE](https://servicodados.ibge.gov.br/)
- Mapa base: [OpenStreetMap](https://www.openstreetmap.org/) e [Leaflet](https://leafletjs.com/)
- Limiares de chuva: literatura técnica sobre a Serra da Mantiqueira / CEMADEN

---

**Em caso de emergência, ligue 199 (Defesa Civil) ou 193 (Bombeiros).**
