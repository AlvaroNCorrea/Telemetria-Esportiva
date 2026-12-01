# 🏎️ Telemetria Esportiva | Data Analytics & Business Intelligence

> Ser rápido é importante. Ser consistente é estratégico. Saber quando abastecer pode definir uma corrida.

## 🏁 Explore o projeto

- 🖥️ [Dashboard executivo interativo](https://alvaroncorrea.github.io/Telemetria-Esportiva/)
- 📓 [Notebook de análise — Python](https://github.com/AlvaroNCorrea/Telemetria-Esportiva/blob/main/Telemetria_Esportiva_Revisado.ipynb)
- 📄 [Relatório executivo](https://github.com/AlvaroNCorrea/Telemetria-Esportiva/blob/main/Relatorio_Executivo_Telemetria_Esportiva_Revisado.pdf)

---

## 📖 Contexto do projeto

Imagine estar à frente da direção esportiva de uma liga de automobilismo virtual, responsável por milhares de pilotos e decisões que podem impactar diretamente o resultado das corridas.

- O piloto mais rápido é necessariamente o melhor?
- Quando o risco de pane seca se torna preocupante?
- Existem diferenças relevantes entre as categorias?
- Como transformar telemetria em decisões estratégicas?

Para responder a essas perguntas, desenvolvemos um projeto de análise de dados de ponta a ponta, integrando estatística descritiva, análise exploratória (EDA), visualização de dados e Business Intelligence.

O objetivo é transformar registros brutos de telemetria em informações estratégicas para avaliação de desempenho, consistência, gestão de combustível e balanceamento competitivo.

## 🎓 Origem do projeto

Projeto desenvolvido durante o **Bootcamp de Análise de Dados da [Generation Brasil](https://brazil.generation.org/)**, como parte do desafio **Tema 07 — Telemetria Esportiva**, sob orientação do professor [**Luyz Chiavini**](https://github.com/ChiaviniK).

Partindo dos requisitos originais, ampliamos o escopo da entrega com análises complementares, indicadores de desempenho, relatório executivo e dashboard interativo.

📚 [Repositório original do desafio](https://github.com/ChiaviniK/desafio2)

> Trata-se de um estudo de caso acadêmico baseado em um cenário simulado de automobilismo virtual.

---

## 📊 O universo analisado

| Indicador | Resultado |
|---|---:|
| Voltas registradas | 55.000 |
| Pilotos cadastrados | 10.800 |
| Pilotos com telemetria | 10.739 |
| Corridas analisadas | 3.000 |
| Categorias competitivas | 4 |
| Tempo médio de volta | 75,045 s |
| Desvio padrão dos tempos | 8,334 s |
| Combustível médio restante | 53,06% |
| Registros com combustível abaixo de 5% | 1.839 |
| Registros com combustível zerado | 854 |

As bases `pilotos.csv` e `voltas.csv` foram integradas por meio da chave `piloto_id`, permitindo analisar as categorias `kart`, `formula_sim`, `stock_sim` e `rally_sim`.

---

## ⚙️ Pipeline de análise de dados

| Etapa | Desenvolvimento |
|---|---|
| Data Ingestion | Carregamento das bases CSV |
| Data Quality | Validação de nulos, duplicidades e integridade referencial |
| Data Integration | Cruzamento das bases com `pd.merge()` |
| Exploratory Data Analysis | Investigação de padrões e distribuições |
| Statistical Analysis | Média, mediana, moda, desvio padrão, variância e amplitude |
| Data Visualization | Boxplots, histogramas, gráficos de linha, barras e dispersão |
| Business Intelligence | Dashboard, relatório executivo e recomendações estratégicas |

A análise foi desenvolvida em Python, utilizando Pandas, NumPy e Plotly, no ambiente Google Colab.

---

## 💡 Principais insights e recomendações

### 01 — Risco de pane seca nas voltas finais

| Faixa de voltas | Combustível médio restante |
|---|---:|
| 1–15 | 85,19% |
| 16–35 | 52,89% |
| 36–50 | 20,79% |

Foram identificados **1.839 registros com combustível abaixo de 5%**, incluindo 854 registros zerados.

**Recomendação:** implementar alertas preventivos de combustível e testar uma janela de avaliação de pit-stop entre as voltas 35 e 40.

### 02 — Velocidade não é sinônimo de consistência

A comparação entre dois pilotos da categoria `formula_sim` revelou desempenhos médios semelhantes, mas níveis de regularidade diferentes.

| Indicador | DriftX9943 | VoltOne1279 |
|---|---:|---:|
| Tempo médio | 75,120 s | 75,110 s |
| Desvio padrão | 3,049 s | 9,862 s |

O primeiro piloto apresentou um desvio padrão aproximadamente **69% menor**, demonstrando maior consistência nas voltas observadas.

**Recomendação:** incorporar métricas de dispersão e consistência aos critérios de avaliação dos pilotos.

### 03 — Equilíbrio competitivo entre categorias

A diferença máxima entre os tempos médios das quatro categorias foi de apenas **0,157 segundo**.

**Recomendação:** manter provisoriamente as regras de balanceamento competitivo e realizar análises complementares antes de promover alterações.

### 04 — Avaliação multidimensional das equipes

Entre as cinco equipes com mais voltas registradas, a Quam Racing apresentou o menor tempo médio, enquanto a Quaerat Racing apresentou o menor desvio padrão coletivo.

**Recomendação:** estabelecer indicadores independentes de desempenho, consistência e gestão de combustível.

### 05 — Volume de dados não garante profundidade analítica

Apenas **3,55% dos pilotos com telemetria** possuem pelo menos dez voltas registradas.

**Recomendação:** ampliar a coleta contínua de telemetria individual para permitir análises mais confiáveis e estratégias personalizadas.

---

## 🖥️ Dashboard Executivo — Racing Edition

Para democratizar o acesso aos resultados, foi desenvolvido um dashboard interativo de página única utilizando HTML, CSS, JavaScript e Plotly.js.

Sua identidade visual foi inspirada no universo do automobilismo, combinando preto, branco, vermelho, amarelo e laranja para comunicar desempenho, atenção e risco operacional.

### Funcionalidades

- Oito indicadores-chave de desempenho (KPIs).
- Filtros por categoria, equipe e intervalo de voltas.
- Atualização dinâmica de indicadores e gráficos.
- Análise estatística e gestão de combustível.
- Comparação de desempenho entre pilotos, categorias e equipes.
- Exportação de dados filtrados em CSV e gráficos em PNG.
- Interface responsiva e funcionamento offline.

[**🏎️ Acessar dashboard interativo**](https://alvaroncorrea.github.io/Telemetria-Esportiva/)

---

## 📄 Relatório executivo

Os resultados foram consolidados em um relatório orientado à tomada de decisão, contendo diagnóstico dos dados, visualizações estatísticas, cinco insights estratégicos, recomendações priorizadas e indicadores de acompanhamento.

[**Visualizar relatório executivo completo**](https://github.com/AlvaroNCorrea/Telemetria-Esportiva/blob/main/Relatorio_Executivo_Telemetria_Esportiva_Revisado.pdf)

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Processamento e análise de dados |
| Pandas | Manipulação e integração de bases |
| NumPy | Operações numéricas e estatísticas |
| Plotly Express e Graph Objects | Visualizações interativas |
| Google Colab | Ambiente de análise |
| HTML5, CSS3 e JavaScript | Desenvolvimento front-end |
| Plotly.js | Dashboard interativo |
| Git e GitHub | Versionamento e documentação |
| GitHub Pages | Hospedagem web |

## 📁 Estrutura do projeto

```text
Telemetria-Esportiva/
├── pilotos.csv
├── voltas.csv
├── Telemetria_Esportiva_Revisado.ipynb
├── Relatorio_Executivo_Telemetria_Esportiva_Revisado.pdf
├── index.html
└── README.md
```

## 🚀 Como executar

```bash
git clone https://github.com/AlvaroNCorrea/Telemetria-Esportiva.git
cd Telemetria-Esportiva
```

**Análise de dados:** abra o notebook no Google Colab, carregue os arquivos CSV e execute as células sequencialmente.

**Dashboard:** abra o arquivo `index.html` diretamente no navegador. Não é necessário instalar dependências ou configurar servidores.

---

## 🧠 Competências aplicadas

- Data Analytics & Business Intelligence
- Exploratory Data Analysis (EDA)
- Data Quality & Data Integration
- Estatística descritiva
- Data Visualization & Data Storytelling
- Desenvolvimento de dashboards e KPIs
- Comunicação executiva
- Resolução de problemas de negócio

## ⚠️ Limitações da análise

Os resultados possuem caráter descritivo e exploratório. A granularidade da base não permite determinar com precisão a janela ideal de pit-stop de cada piloto, comprovar relações de causalidade ou estabelecer superioridade estatística definitiva entre categorias.

As recomendações apresentadas constituem propostas de melhoria a serem validadas antes de sua implementação.

---

## 🤝 Agradecimentos

À **Generation Brasil** pela oportunidade de aplicar conhecimentos técnicos em desafios práticos e ao professor [**Luyz Chiavini**](https://github.com/ChiaviniK) pela elaboração e orientação da atividade.

## 🏁 Conclusão

O que começou como um desafio acadêmico evoluiu para uma solução completa de análise de dados e Business Intelligence, conectando processamento de dados, estatística, desenvolvimento front-end e comunicação estratégica.

**Dados registram o que aconteceu. Análises explicam o que os resultados representam. Inteligência de negócio transforma esse conhecimento em decisões.**

---

*Ferramentas de inteligência artificial generativa foram utilizadas como apoio à elaboração e revisão de códigos, visualizações, desenvolvimento front-end e documentação técnica.*

⭐ Se este projeto despertou seu interesse, considere deixar uma estrela no repositório!
