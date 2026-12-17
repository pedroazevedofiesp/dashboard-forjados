# Painel do Setor de Forjados — CNAE 25.31-4

Painel com os dados públicos sobre a produção de forjados de aço e de metais não
ferrosos no Brasil. Construído a partir do painel de couro e artefatos, com as
correções de leitura de microdados do painel de móveis.

## O que é o setor

Uma classe CNAE só, a 25.31-4 (subclasses 2531-4/01, aço, e 2531-4/02, não ferrosos),
então o painel tem um único segmento. **Não é ferramentaria:** moldes, matrizes,
estampos e serviços de ferramentaria estão na 25.43-8 (Fabricação de ferramentas).

O IBGE só publica a produção física (PIM-PF 3.25), o IPP e a PINTEC por divisão.
Esses números são da **divisão 25 inteira** (produtos de metal), da qual os forjados
são cerca de 1% da receita. RAIS, CAGED, BNDES, CEMPRE e PIA-Empresa são da classe.

## Cesta de produtos (NCM)

É a do diagnóstico setorial de forjaria da FIESP (dez/2026), slides 19 e 22. As
participações de 2025 conferem com o Comex Stat.

| Grupo | NCM |
|---|---|
| Esferas para moinhos, de ferro ou aço | 7326.11.00 |
| Outras obras forjadas ou estampadas de ferro ou aço | 7326.19.00 |
| Outras obras de alumínio | 7616.99.00 |
| Outras obras de níquel | 7508.90.10, 7508.90.90 (e 7508.90.00, até 2007) |
| Obras de nióbio, gálio, háfnio, índio, rênio e tálio | 8112.99.00 |
| Zinco, chumbo, cobre e estanho | 7907.00.90, 7806.00.90, 7419.20.00, 8007.00.90 (e os códigos antigos 7419.91.00, 7907.00.00, 7806.00.00, 8007.00.00) |

Limites da cesta:

- As posições de metais não ferrosos são "outras obras" e incluem produtos que não
  são forjados.
- Ficam fora as peças forjadas classificadas no produto final (virabrequins 8483,
  bielas 8409, autopeças 8708), as barras forjadas (7214.10, 7228.40) e a 7326.90.
- No comércio por município (só 4 dígitos) ficam de fora o aço (7326) e o cobre (7419).

## Recorte do diagnóstico (decisão do usuário, 17/12/2026)

O diagnóstico usa duas bases de comércio, e o painel segue as duas:

- **Cesta completa (slides 19 e 22):** totais em US$, produtos, UFs, Comtrade.
- **Metais não ferrosos, sem nióbio (slides 14, 18, 21 e 24):** balança em R$,
  países parceiros, participação da China, mercado doméstico e simulador. Fora:
  7326.11, 7326.19 e 8112.99 (`mercado.ncm_fora` e `comex_recorte` em
  `config_painel.json`).

A produção é o VBPI da classe inteira, com o aço, enquanto o comércio não tem o
aço: com ele, a penetração de 2024 seria 79,2% em vez de 71,1%.

Participação média por país: o diagnóstico soma as participações de 16 anos
(2010 a 2025) e divide por 15; o painel divide por 16. A ordem e as taxas de
crescimento são as mesmas, mas as participações do diagnóstico são 6,7% maiores
(EUA na importação: 21,1% lá, 19,8% aqui).

## Cadeia produtiva

`cadeia_config.json`: produto 25001 e atividade 2500 (produtos de metal), porque as
Contas Nacionais não separam os forjados. Ver `COMO_REPLICAR_CADEIA.md`.

## Estrutura

```
config_painel.json      Tudo o que é específico do setor (divisão, CNAEs, totais, rótulos, prefixos de arquivo, notas)
cadeia_config.json      Aba Cadeia Produtiva e pesos do cenário de demanda do simulador
cesta_componentes.csv   NCM e PRODLIST de cada produto e os grupos do comércio exterior
3_Dados_Tratados_CSV/   CSVs tratados, separador ';' e decimal ','
build_data.py           Lê os CSVs e gera data/data.json, data/setores/*.json e data/energia/*.json
build_downloads.py      Lê os CSVs e gera data/downloads/*.xlsx (botão "Baixar dados" de cada seção)
extrair_cadeia.py       Gera os CSVs Cadeia_* a partir das tabelas do IBGE (TRU/MIP)
index.html, css/, js/   O site (js/charts.js: gráficos SVG; js/main.js: filtros, cálculos e gráficos)
tests/test_build_data.py Testes de fumaça do pipeline (pytest)
ATUALIZACAO.md          Como atualizar os dados, fonte por fonte
```

A coleta fica ao lado, em `../Setor Forjados/` (fora do git): `2_Scripts/` com os
scripts em R e Python e `config_setor.R`, o único arquivo que muda de um setor
para outro. Os caches de microdados grandes (Comex Stat bruto, TRU, PIA-Produto,
PINTEC) são compartilhados com a pasta do painel de celulose e papel por junção
de diretório; a RAIS e o CAGED baixam numa pasta própria.

## Como regenerar os dados

Pré-requisito: Python 3.10+.

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python build_data.py
.venv\Scripts\python build_downloads.py
```

## Como rodar localmente

```powershell
.venv\Scripts\python -m http.server 8800
```

Abre em `http://localhost:8800`.

## Testes

```powershell
.venv\Scripts\python -m pytest
```

## Fontes de dados

| Bloco | Base | Cobertura |
|---|---|---|
| Produção física | IBGE — PIM-PF, divisão 3.25 (índice) | mensal, desde 2002 |
| Financeiro | IBGE — PIA-Empresa por classe (2007–2024) | anual |
| Emprego formal | RAIS (microdados públicos do PDET, FTP) | 2006 em diante (anual) |
| CAGED | CAGED + Novo CAGED (microdados públicos do PDET, FTP) | jan/2008 em diante (mensal) |
| Comércio exterior | MDIC — Comex Stat, por cesta de NCM | 2006 em diante (anual, ano corrente parcial) |
| Comércio exterior (contexto mundial) | UN Comtrade (proxy por HS) | 2015–2024 (anual) |
| Mercado doméstico | IBGE — PIA-Empresa (VBPI), PIA-Produto (por produto) + Comex Stat | 2007–2024 (anual) |
| Inovação | IBGE — PINTEC Semestral (divisão 25) | 2021 em diante |
| Energia Industrial | EPE (consumo) + MME/ANEEL (tarifa média faturada) | 2012 em diante (mensal) |
| BNDES | Desembolsos por UF/porte/instrumento | anual |
| Cadeia Produtiva | IBGE — TRU nível 68 + MIP 2015 | 2010–2021 (anual) |

## Publicação (GitHub Pages)

`.github/workflows/build.yml` roda os testes, regenera `data/` e publica o site
a cada push na branch `main`.

Endereço: <https://pedroazevedofiesp.github.io/dashboard-forjados/>.
