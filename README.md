# QA Automation Portfolio

Portfólio de **David Nascimento**, Analista de Automação Sênior, focado em automação de testes Web, Mobile e API.

**Ver online:** https://david-nascimento.github.io/qa-automation-portfolio/

## O que tem no site

| Seção | Conteúdo |
|---|---|
| Experiência | Trajetória do teste manual ao sênior |
| Projetos | Agentes QA Hub em destaque (agentes de QA do Jira ao Zephyr, com coworking em pixel art), ferramentas no ar (QA AI Agent, DataSeed, QA Playground), QA Automation Kit e os repositórios de automação por área |
| Como eu testo | Uso de IA nos testes, artefatos de QA (bug report, casos de teste, regressão, requisitos) e métricas |
| Dashboard | Painel interativo com cenários por projeto, camada e evolução no tempo |

O dashboard (`dashboard.html`) usa dados contados nos repositórios públicos: mostra **testes escritos**, não execuções nem taxa de sucesso.

## Como rodar localmente

O site é HTML, CSS e JavaScript puro, sem build.

```bash
git clone https://github.com/David-Nascimento/qa-automation-portfolio.git
cd qa-automation-portfolio
python3 -m http.server 8000
```

Abra http://localhost:8000.

## Estrutura

```
index.html        página principal
dashboard.html    dashboard de qualidade (também embutido no index)
css/              estilos
js/script.js      navegação, abas e animações
js/dashboard.js   dados e gráficos do dashboard
img/              imagens
```

## Contato

[LinkedIn](https://www.linkedin.com/in/david-nascimento26) · [GitHub](https://github.com/David-Nascimento)
