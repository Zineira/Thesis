# Avaliação dos 17 artigos da coleção do Elicit e das referências da formalização
> Atualizado a 5 de dezembro de 2026, depois de ver a coleção completa no Elicit. A primeira versão só avaliou os 11 PDFs disponíveis; os outros 6 só têm o resumo no Elicit.
Data: 5 de dezembro de 2026. Critérios: (1) relevância para a pergunta de investigação; (2) fiabilidade da fonte (local de publicação, autores, método); (3) pilar da tese a que o artigo responde.

Pilares da tese: **A** contexto e prompts estruturados · **B** representação do design system · **C** validação e correção automática · **D** acessibilidade · **E** produtividade e esforço · **F** contexto geral da IA generativa de interfaces

## ✅ Usar (fiáveis e relevantes)
| Artigo | Tipo / fonte | Pilar | Para que serve na tese |
|---|---|---|---|
| Silva, Rocha, Davila & Pinto (2026). Design-System-Aware Development with AI | Preprint arXiv; universidades brasileiras e empresa; experiência controlada | B, E | **O mais próximo do teu trabalho.** Compara desenvolvimento manual, só com design system e com IA consciente do design system. Não avalia a acessibilidade: é parte da tua lacuna. |
| MacNeil et al. (2023). Prompt Middleware | Preprint arXiv; Temple University e UC San Diego | A | Prompts estáticos e prompts por template definidos por especialistas. É a base conceptual da "biblioteca institucional de prompts". |
| Clarisó & Cabot (2023). Model-Driven Prompt Engineering | ACM/IEEE MODELS 2023 (conferência de referência); UOC e LIST | A | Prompts como artefactos geridos: DSL, versionamento, encadeamento. Justifica tratar o catálogo de prompts como artefacto de engenharia. |
| Liu, Sra & Xiao (2024). CrowdGenUI | Preprint arXiv; UC Santa Barbara e Adobe Research | A | Uma biblioteca de preferências é injetada no LLM para orientar a geração de componentes. É análogo a injetar regras institucionais. |
| Kolthoff et al. (2025). GUIDE | ICSE 2025 Companion (artigo curto); TU Clausthal, KIT e Mannheim | A, F | Decompõe a descrição da interface em requisitos e usa **RAG sobre uma biblioteca de componentes**. É um precedente direto para dar à IA contexto de componentes aprovados. |
| Lee (2025). Working Definition of Generative UI | ACM DIS 2025 (conferência com revisão por pares); UNIST; revisão de 127 publicações e 18 entrevistas | F | Define a área. Também é útil como exemplo de método: combina revisão com entrevistas a especialistas, como tu vais fazer. |

## ➕ Os 6 artigos sem PDF na pasta (só resumo; obter o texto completo pela b-on ou IEEE/ACM)
| Artigo | Fonte | Pilar | Avaliação |
|---|---|---|---|
| Saha & Mittal (2026). Accessibility Compliance of AI-Generated UI Components | IEEE EIT 2026 | D | **Prioritário.** Avalia componentes gerados por IA face às WCAG e discute a propagação de defeitos quando os componentes entram em bibliotecas partilhadas. Confirmar o método no texto completo. |
| Gurita (2025). Accessibility in AI-Generated Interfaces through Interactive Prompt Engineering | ACM IUI Companion 2025 (provavelmente consórcio de doutoramento ou poster) | A, D | Relevante: acessibilidade melhorada por refinamento iterativo do prompt. Evidência preliminar. |
| Wahid (2024). Design Systems Are Accessibility Delivery Vehicles | ACM Queue (revista de profissionais, sem revisão académica) | B, D | Bom argumento para a Introdução: o design system é um veículo de acessibilidade. Literatura cinzenta de qualidade. |
| Xiao et al. (2026). ComUICoder | Preprint arXiv, 14 citações | C | **Prioritário.** Geração de código de componentes reutilizáveis com **feedback elemento a elemento**. Fonte mais forte para o pilar C do que Liu, S. (2026). |
| Shah & Kamuni (2023). DesignSystemsJS | IEEE CoNTESA 2023 | B | Precedente de um design system em JSON legível por máquina para integração com IA. Confirmar a profundidade. |
| Sheng et al. (2026). SmartUI | ACM IUI Companion 2026 | F | Geração editável com humano no ciclo, através de estruturas semânticas. Relevância média. |

## 🆕 Pesquisa do Elicit "acessibilidade de UI gerada por LLM" (6 estudos, 5 de dezembro)
| Artigo | Fonte | Pilar | Avaliação e implicação para a tese |
|---|---|---|---|
| Aljedaani et al. (2024). Does ChatGPT Generate Accessible Code? | W4A 2024 (conferência de acessibilidade web, revisão por pares), 57 citações | C, D | **Forte.** 88 programadores; código avaliado com 2 verificadores; o ChatGPT corrige as violações. Base do pilar D. |
| Gurita & Vatavu (2025). Accessibility Compliance in AI-Generated Web Interfaces | The Web Conference 2025 (conferência de topo) | A, D | **Forte.** Pedir acessibilidade de forma explícita no prompt **não melhorou de forma fiável** os resultados. Apoia a premissa da formalização: mais contexto não garante melhores resultados. Limite: interfaces visuais, não código. |
| Xavier et al. (2025). Image-to-UI Accessibility (Android) | WebMedia 2025 (SBC, revisão por pares) | C, D | **Bom.** É o análogo mais próximo do teu ciclo de geração, validação e correção. O feedback do verificador reduz os problemas, mas **introduz violações novas**. Justifica o limite de iterações e a verificação de regressões no teu ciclo. |
| Ventura et al. (2025). Accessibility of LLM-Generated React Native Code | IHC 2025 (SBC, revisão por pares) | A, D | **Bom.** O few-shot reduz erros face ao zero-shot; testa prompts em **português e inglês**. Ponto a considerar: a língua dos teus prompts institucionais é uma variável. |
| Suh et al. (2026). Evaluating Accessible Code Generation of LLMs (FeedA11y) | ACM TOSEM 2026 (revista de topo em engenharia de software); confirmar se é a versão publicada ou o preprint | C, D | **Forte, se publicado.** Devolve os resultados da avaliação de acessibilidade ao gerador. É o mesmo princípio do teu ciclo. |
| Ma, Wobbrock et al. (2026). Prompt and Circumstance (PACE) | ACM ASSETS 2026 (conferência de topo em acessibilidade); só resumo | A, D | **Prioritário, obter o texto completo.** Benchmark controlado de componentes HTML: 5 modelos × 3 prompts de sistema × 3 variantes do pedido. É praticamente um **modelo para o desenho do teu benchmark**. |

**Conclusão:** os pilares C e D passam a estar bem cobertos. **Nenhum destes estudos usa um design system institucional nem mede conformidade com um design system.** Isto confirma a lacuna: a combinação de contexto institucional, validação, e efeitos sobre conformidade, acessibilidade e esforço.

⚠️ O Elicit avisa que já foram usados **86% do limite mensal**. Daqui para a frente, poupa as pesquisas e faz a pesquisa principal no Scopus e no IEEE Xplore.

## ⚠️ Usar com cautela (tema relevante, fonte fraca)
| Artigo | Problema | Recomendação |
|---|---|---|
| Liu, S. (2026). Automatic Generation Method… Web Front-End Components (IJBDIT, Scholar Publishing Group) | Autor único sem afiliação institucional e revista de baixa reputação | É a abordagem mais parecida com o teu ciclo de validação e correção. Usa-o como exemplo, nunca como única prova. Segue as referências que ele cita (Design2Code, WebCode2M) e procura fontes melhores. **Está citado na Introdução: substituir ou complementar.** |
| Tounzal (2026). Rendering Interactive Generative UI… React (ULETE) | Ensaio de um profissional numa revista recente com âmbito muito amplo | A ideia é útil: gerar uma especificação estruturada e validá-la, em vez de gerar código diretamente. Usa-a apenas como perspetiva da indústria. |
| Kanapathipillai & Priyankara (2026). CoGen | Projeto académico de licenciatura; métricas fracas (BLEU) | Pouco relevante: gera componentes no Figma, não código alinhado com um design system. No máximo, uma menção de passagem. |

## ❌ Não usar
| Artigo | Motivo |
|---|---|
| Gupta et al. (2026). NewGen UI (IJRASET) | A revista surge em listas de potenciais revistas predatórias; é um projeto de licenciatura. |
| Guguloth (2025). AI-Driven Design Systems (EJCSIT, European Centre for Research Training and Development UK) | Afirmações fortes ("revolucionou", "melhorias significativas") sem dados verificáveis; editora com sinais de alerta. |

## Lacunas (corrigidas depois de ver os 17 artigos)
- **D, acessibilidade:** a coleção tem Saha & Mittal (2026), Gurita (2025) e Wahid (2024), mas nenhum deles foi ainda lido na íntegra. É preciso o texto completo para avaliar o método.
- **C, validação e correção:** ComUICoder (2026) é a fonte mais forte, mas é um preprint. Procurar mais, por exemplo Design2Code e "self-refine UI code".
- **Lacuna da tese, formulada com precisão:** falta evidência que teste **em conjunto** contexto institucional estruturado e validação ou reparação automática, com efeitos medidos sobre conformidade, acessibilidade e esforço. É uma hipótese a confirmar na revisão.
- Vera-Amaro & Rojano-Cáceres (2025), sobre remediação de acessibilidade com prompts estruturados, foi mencionado pelo Elicit, mas **não está na coleção de 17**. Adicionar se for relevante.

## Referências da formalização: coerência
| Ref. | Estado |
|---|---|
| Couldwell (2019) | OK para a definição, mas é um livro de profissional. Complementar com uma fonte académica sobre design systems. |
| Peng et al. (2023), Becker et al. (2025) | OK. São preprints muito citados; o de Becker é um ensaio controlado aleatorizado. |
| WCAG 2.2, DTCG 2025.10, DL 83/2018, DL 82/2022, Ágora | OK, são normas e legislação. Literatura cinzenta justificada pelo tipo de fonte. |
| Anthropic (2024), artigo de blog sobre MCP | Substituir ou complementar com a especificação oficial do MCP (modelcontextprotocol.io). |
| Figma MCP, Storybook MCP, axe-core, QualWeb | OK como documentação técnica para a análise de soluções existentes (literatura cinzenta: justificar). |
| Hevner (2004), Peffers (2007), Basili (1994, GQM) | OK, são referências clássicas da metodologia. |
| **Em falta** | Método da revisão de âmbito: Arksey & O'Malley (2005) e PRISMA-ScR (Tricco et al., 2018). |
