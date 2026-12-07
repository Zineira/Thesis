# Template para o Elicit: revisão de âmbito (scoping review) feita com o workflow "Systematic Review"

> **Decisão metodológica (confirmar com o orientador):** a formalização promete uma **revisão de âmbito**. "Systematic Review" é só o nome da ferramenta do Elicit, que serve para os dois tipos de revisão (pesquisa → triagem → extração).
> A diferença está no **tipo de pergunta** e no **guia de reporte**:
> - **Revisão de âmbito:** mapeia que abordagens existem, como foram avaliadas e onde estão as lacunas. Não avalia a qualidade dos estudos. Reporta com **PRISMA-ScR** (Tricco et al., 2018) e segue Arksey & O'Malley (2005).
> - **Revisão sistemática:** responde a uma pergunta fechada sobre o efeito de X em Y. Inclui avaliação da qualidade dos estudos e reporta com PRISMA 2020.
> Para um tema emergente como o teu, com poucos estudos e muito heterogéneos, a revisão de âmbito é a escolha mais defensável e mantém-se coerente com a formalização. O módulo da UC (mini-SLR com PRISMA) usa o mesmo processo: pergunta, critérios, triagem e extração.
Tese: *Biblioteca Institucional de Prompts de Interface Alinhada com o Design System da U.Porto*

> **Como usar:** no Elicit, escolhe **Systematic Review** e copia cada bloco abaixo para o campo com o mesmo nome. Os blocos estão em inglês porque a base de dados do Elicit é quase toda em inglês e os resultados são melhores assim.
> Em **Gather**, além da pesquisa do Elicit, faz upload dos 11 PDFs da pasta "AI-Prompted Design Systems_ Starter Paper Collection". A pasta e o .zip têm exatamente 11 ficheiros. Se a coleção no Elicit listar mais registos, os restantes não têm PDF disponível e entram pela pesquisa.

---

## Antes de preencher: porque é que o template tem esta forma
Uma revisão sistemática segue a mesma cadeia: **pergunta → critérios → extração → síntese → lacuna**. Cada campo do Elicit corresponde a um elo dessa cadeia:

| Campo no Elicit | O que faz | Onde entra no Extended Abstract |
|---|---|---|
| Research question | Orienta a pesquisa, a triagem e a extração | Secção 3 (pergunta de investigação) |
| Additional context | Restringe o tipo de estudos que contam como evidência | Secção 4 (método de pesquisa) |
| Screening criteria | Critérios de inclusão e exclusão | Secção 4 (critérios) |
| Extraction columns | Dados recolhidos de cada artigo, que permitem *comparar* abordagens | Secção 4 (perspetivas comparadas e lacuna) |

Para engenharia, o PICO da medicina adapta-se bem:
- **P**opulação: código e componentes de interface gerados por IA (e os programadores que os usam)
- **I**ntervenção: contexto estruturado do design system (tokens, componentes, MCP) e validação ou correção automática
- **C**omparação: prompt comum, sem contexto institucional
- **O**utcomes (resultados): conformidade com o design system, acessibilidade (WCAG) e esforço (tempo, iterações, correções manuais)

Estas são exatamente as três condições experimentais e as métricas da tua formalização. Por isso, a revisão já fica alinhada com a avaliação que vais fazer em DIMEI.

---

## 1. Research question (pergunta da REVISÃO, de mapeamento)
> Não é a mesma pergunta da tese. A pergunta da tese ("em que condições… melhora…") é respondida pelo benchmark em DIMEI. A pergunta da revisão serve para mapear o que já existe e justificar esse benchmark.
```
What approaches have been proposed to make LLM-generated user interface code consistent with a design system or style guide (e.g., structured context, design tokens, component specifications, prompt libraries, MCP, automated validation and repair), and how have their conformance, accessibility and development effort been evaluated?
```

## 2. Additional context
```
Domain: software engineering / human-computer interaction. Focus on generative AI (LLMs) producing front-end or UI code (HTML/CSS/JS, React, component libraries, Figma-to-code).
Relevant study types: controlled experiments, benchmarks, empirical evaluations of tools or prototypes, user studies with developers or designers, and design science research with an evaluation. Systematic or scoping reviews are useful as background.
Outcomes of interest: conformance to a design system or style guide (tokens, components, hard-coded values), accessibility (WCAG; automated checkers such as axe-core, Lighthouse, QualWeb), and developer effort or productivity (time, iterations, manual corrections, SUS, NASA-TLX).
Sub-questions:
RQ1 - How are design systems represented in machine-readable form and provided as context to LLMs (prompt libraries, RAG, design tokens, MCP servers), and what is the effect on output consistency?
RQ2 - How effective are automated validation and self-repair loops for improving the accessibility and conformance of LLM-generated UI code, and at what cost (latency, iterations, tokens)?
RQ3 - How has the impact of AI assistants on developer productivity in front-end/UI tasks been measured, and with what results?
Time window: 2020-2026.
```

## 3. Screening criteria
**Inclusion criteria**
```
I1. The study uses generative AI / large language models to generate, modify or evaluate user interface or front-end code, UI components or UI prototypes.
I2. The study addresses at least one of: design systems, style guides, design tokens or component libraries; structured context or prompt engineering for UI generation; automated validation, linting or repair of generated UI code; accessibility of AI-generated interfaces; developer productivity with AI coding assistants.
I3. The study reports an empirical evaluation (experiment, benchmark, case study, user study) or a proposed system with an evaluation.
I4. Published between 2020 and 2026, as a peer-reviewed article or a well-documented preprint (e.g., arXiv).
I5. Written in English or Portuguese, with full text available.
```
**Exclusion criteria**
```
E1. Image-only GUI generation (e.g., diffusion models producing screenshots) without generating code or structured UI.
E2. General code generation unrelated to user interfaces, unless it measures developer productivity with AI assistants (RQ3).
E3. Opinion pieces, editorials, tutorials or vendor marketing with no method or evaluation.
E4. Studies on pre-LLM rule-based UI generation with no connection to generative AI.
E5. Duplicates or earlier versions of the same study (keep the most complete version).
```

## 4. Extraction columns
Cria uma coluna por linha. Coloca o nome antes dos dois pontos e a instrução depois.
```
Objective: What problem does the study address and what is its main goal?
AI models: Which LLMs or generative models were used (name, version)?
Context provision: How is design or institutional knowledge given to the model (plain prompt, prompt templates/library, RAG, design tokens, component docs, MCP server, fine-tuning)?
Design system representation: How is the design system or component library represented (JSON tokens, DTCG format, Storybook, Figma, documentation)? Write "none" if not applicable.
Target platform: Which UI technology or platform (HTML/CSS, React, Figma, mobile)?
Validation and repair: Is generated output automatically validated (linting, accessibility checkers, visual comparison) and is feedback returned to the model? How many iterations?
Study design: Method (controlled experiment, benchmark, user study, case study, DSR), number of tasks and participants, conditions compared.
Conformance metrics: How was consistency or conformance with the design system or specification measured, and what were the results?
Accessibility metrics: Was accessibility (WCAG) evaluated? With which tools or criteria, and what were the results?
Effort/productivity metrics: Time, iterations, manual fixes, SUS, NASA-TLX or other effort measures, and results.
Main findings: The 2-3 most important results.
Limitations: Limitations reported by the authors or evident from the method.
Gap for my thesis: What does this study NOT cover regarding institutional design systems, structured context plus automated validation, or comparison of plain prompt vs structured context vs structured context with repair loop?
```

## 5. Report template (fase final)
Escolhe um relatório estruturado e pede esta organização, que corresponde à secção 4 do Extended Abstract:
```
Organize the report by approach, not by paper: (1) context provision for UI generation, (2) design-system representation, (3) automated validation and repair, (4) evaluation methods and metrics. For each approach compare strengths and limitations across studies, and finish with an explicit research gap section.
```

---

## Strings de pesquisa para as bibliotecas digitais (Scopus, IEEE Xplore, ACM DL)
O Elicit não substitui as bases de dados indicadas na Activity II do Moodle. Usa estas strings também nelas e regista quantos resultados devolvem, porque vais precisar desse número no fluxo PRISMA:
```
("design system" OR "design tokens" OR "component library" OR "style guide")
AND ("large language model" OR LLM OR "generative AI" OR GPT)
AND ("user interface" OR UI OR "front-end" OR "frontend")
```
```
(LLM OR "large language model" OR "generative AI")
AND ("UI generation" OR "GUI generation" OR "code generation")
AND (accessibility OR WCAG OR validation OR repair OR "self-refine")
```
```
("AI pair programming" OR Copilot OR "AI coding assistant")
AND (productivity OR "controlled experiment" OR "developer effort")
```

## Cuidados (exigidos pela UC)
1. **Verifica sempre o que o Elicit extrai** comparando com o PDF original. O artigo de Adel & Alani (2025), recomendado na UC, mostra que estes sistemas inventam informação.
2. **Literatura cinzenta fica fora do Elicit.** A especificação MCP, a documentação do Figma MCP e do Storybook, o DTCG, as WCAG e a legislação não aparecem no Elicit. Trata-as numa subsecção à parte ("análise de soluções existentes"), como prevê a formalização.
3. **Declara o uso do Elicit** na secção «Utilização de conteúdo gerado por IA»: o que fez (pesquisa, triagem, extração) e como validaste os resultados.
4. Regista no fim: número de artigos encontrados, número triados, número incluídos e motivos de exclusão. Isto é o diagrama de fluxo PRISMA-ScR (Tricco et al., 2018); se o orientador preferir uma revisão sistemática, usa PRISMA 2020 (Page et al., 2021).
