# Folha de Pagamento dos Municípios

**Where does the registered income of each Brazilian municipality come from?**

**[Live site](https://jorgel-mendes.github.io/folha-pagamento-municipios/) · [Dashboard](https://jorgel-mendes.github.io/folha-pagamento-municipios/painel.html)** (in Portuguese)

## In English

**The problem.** When a rule changes (in social security, in Bolsa Família, or in a city hall's
payroll limit), the effect is not the same everywhere. Public data on where income comes from is
spread across sources with different formats and units.

**What the dashboard shows.** For each of Brazil's 5,570 municipalities, registered monthly income
(December 2025) in four lines, in Brazilian reais and in counts:

1. private-sector wages (RAIS, the federal registry of formal employment);
2. public-administration payroll (RAIS);
3. social security and assistance benefits issued by INSS, the national social security institute;
4. Bolsa Família, the federal cash transfer program.

Only income that appears in these records is counted.

**One main result.** In **88.9% of municipalities with fewer than 5,000 inhabitants** (1,142 of
1,285), INSS benefits plus Bolsa Família move more money than the entire private-sector wage bill.

[![Dashboard showing the four income lines for Salvador (BA), December 2025](docs/painel.png)](https://jorgel-mendes.github.io/folha-pagamento-municipios/painel.html)

## Team

A team of two: I (Jorge Mendes) did data engineering, the pipeline and the visualization; my
brother, Leonardo Mendes, an economist, did the methodology and the technical note.

## How I used AI

I already knew these datasets and the domain well, and I had the shape of the project in my head.
I was the one who asked the AI to use RAIS, INSS, Portal da Transparência and CadÚnico, and I already
knew about the DATASUS population denominator. I used Claude to build the idea and the project,
guiding it step by step.

**How the numbers are checked.** The last pipeline step ([`03_gold.py`](pipeline/03_gold.py)) writes
a [validation report](dados/gold/202512/validacao.md):

- INSS benefits (allocated to a municipality or not) are compared with the official national
  aggregate: the difference is +0.01%. 1.10% of benefits could not be allocated to a municipality.
- Missing municipalities are counted per source: two have no INSS data, and the other sources
  have none missing.
- No municipality has income shares that fail to add up to 100% (within 0.1 point).

Money is added across the four lines; people are not, because RAIS counts jobs, INSS counts
benefits and Bolsa Família counts families.

---

## Em português

De onde vem a renda registrada da população de cada cidade brasileira.

Página única que mostra, para cada um dos 5.570 municípios, a composição da renda registrada em
quatro linhas — salário do setor privado, folha da administração pública, benefícios
previdenciários do INSS e Bolsa Família — em reais e em pessoas.

Inscrição no **2º Concurso de Reúso de Dados Abertos da CGU** (Edital CGU nº 46/2026).

---

## Documentos

| Arquivo | O quê |
|---|---|
| [CONTEXTO.md](CONTEXTO.md) | **Comece por aqui.** Estado do projeto, análise da 1ª edição do concurso e o que falta |
| [referencias/edital-cgu-46-2026.txt](referencias/edital-cgu-46-2026.txt) | Texto integral do edital, extraído do PDF do DOU |
| [discovery-plan.md](discovery-plan.md) | Plano de discovery: ideias, assunções, experimentos, cronograma |
| [e1-resultados.md](e1-resultados.md) | Resultados do spike de dados — o que existe, o que não existe, o que quebra |
| [prd.md](prd.md) | Especificação da página: blocos, campos, contrato JSON, acessibilidade |
| [briefing-nota-tecnica.md](briefing-nota-tecnica.md) | Briefing do economista: 9 perguntas metodológicas + prompts de pesquisa |
| [pipeline/README.md](pipeline/README.md) | Como rodar e atualizar o pipeline de dados |

## Fontes

| Linha | Fonte | Unidade | Granularidade |
|---|---|---|---|
| Salário — setor privado | RAIS 2025 (microdados PDET) | vínculo | município do estabelecimento |
| Salário — administração pública | RAIS 2025, por natureza jurídica | vínculo | município do estabelecimento |
| Previdência — INSS/BPC | INSS, benefícios emitidos | benefício | município de residência |
| Benefício social — Bolsa Família | Portal da Transparência | família | município (SIAFI) |
| Tamanho médio de família | CadÚnico via SAGI/MDS | — | município |
| Denominador populacional | DATASUS POPSVS (idade ano a ano) | pessoa | município |

Mês de referência: **dezembro/2025**. Na folha pública, o vínculo sem remuneração de dezembro entra
com a remuneração média do ano.

## A regra que atravessa o projeto

**Massa em R$ soma. Contagem de pessoas não soma.**

A RAIS conta vínculos, o INSS conta benefícios emitidos e o Bolsa Família conta famílias — três
unidades diferentes, e uma mesma pessoa pode aparecer em mais de uma. O painel nunca produz um
total de pessoas: o campo simplesmente não existe no JSON.

Em compensação, as massas em reais **são** somáveis, porque representam fluxos de dinheiro
distintos. Um aposentado que também trabalha contribui às duas massas, e isso está correto — o
dinheiro circulou duas vezes no município.

## Neutralidade por simetria

O tema é politicamente sensível, e a defesa é estrutural: **todo ranking de exposição ao Bolsa
Família tem equivalente de igual destaque para a folha da prefeitura e para o salário privado.**
Um painel que responde igualmente bem "quais municípios são mais afetados se mexer no BF" e
"quais são mais afetados se mexer na folha pública" não tem lado — tem método.

O vocabulário é "exposição", nunca "dependência" nem "vulnerabilidade".

## Estado — painel nacional completo (dezembro/2025)

| Fonte | Cobertura | Total |
|---|---|---|
| RAIS 2025 | 5.571 municípios | 59.967.880 vínculos ativos · R$ 232,7 bi |
| INSS | 5.569 municípios | 41.184.257 benefícios · R$ 74,2 bi |
| Bolsa Família | 5.571 municípios | 18.475.656 famílias · R$ 12,5 bi |
| CadÚnico | 5.571 municípios | 49,2 M pessoas em famílias do BF |
| População | 5.571 municípios | 213.421.037 habitantes |

**Massa registrada: R$ 318,7 bilhões por mês.** Desvio contra o agregado oficial do INSS:
**+0,0100%**. De-para de município resolvido em 100% nas duas fontes que usam código próprio.

### Composição nacional

| Fonte | R$ bi/mês | Participação |
|---|---|---|
| Salário privado | 157,9 | 49,5% |
| Folha pública | 74,8 | 23,5% |
| Previdência (INSS/BPC) | 73,5 | 23,0% |
| Bolsa Família | 12,5 | 3,9% |

### O achado que sustenta a entrega

Em **88,9% dos municípios com menos de 5.000 habitantes**, INSS e Bolsa Família juntos
movimentam mais dinheiro que toda a massa salarial privada. Em municípios de 5 a 20 mil, 78,7%.

E a simetria não é artifício: a folha da prefeitura é a **maior fonte isolada** de renda em
26,9% dos municípios do Norte.

## Rodando

```bash
uv run pipeline/01_bronze.py && uv run pipeline/02_silver.py && uv run pipeline/03_gold.py
```

Detalhes, parâmetros e custo de disco em [pipeline/README.md](pipeline/README.md).

## Equipe

Jorge — engenharia de dados, pipeline e visualização.
Leonardo Mendes — economia, metodologia e nota técnica.

## Licença

O código deste repositório está sob **[licença MIT](LICENSE)** — pode ser usado, modificado
e redistribuído livremente, inclusive comercialmente, mantendo o aviso de copyright.

Os dados de origem são públicos e vêm de RAIS/PDET, INSS, Portal da Transparência, MDS/SAGI
e IBGE/DATASUS. O painel harmonizado que o pipeline produz é obra derivada dessas fontes;
cada uma mantém os próprios termos de uso, indicados em `dados/gold/*/dicionario.md`.
