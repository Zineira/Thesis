# Referências verificadas: links, estado e resumo
Verificadas a 5 de dezembro de 2026, através da página da editora, do DOI, do arXiv ou da norma oficial.
Legenda: ✅ verificada · ⚠️ existe, mas há uma nota · ❌ não foi possível verificar
Estilo: APA 7 (podes trocar para IEEE no LaTeX; o biblatex trata da conversão).

---

## A. Usadas na Introdução (secção 2)

### 1. Couldwell (2019) ✅ ⚠️
**Couldwell, A. (2019).** *Laying the Foundations: A Book About Design Systems.* Edição de autor. ISBN 978-0578540030.
🔗 https://designsystemfoundations.com/
**Resumo:** livro prático sobre o que são design systems, como criá-los e documentá-los, e como conseguir o apoio da organização. Dá especial importância à marca e à documentação.
**Nota:** é um livro de edição de autor, escrito por um profissional, sem revisão científica. Serve para a definição, mas convém complementá-lo com uma fonte académica.

### 2. Wahid (2024) ✅
**Wahid, S. (2024).** Design Systems Are Accessibility Delivery Vehicles. *ACM Queue.*
🔗 https://queue.acm.org/detail.cfm?id=3704443
**Resumo:** defende que o design system é a infraestrutura ideal para levar a acessibilidade a todas as aplicações de uma organização. Se a acessibilidade estiver nos componentes, todas as equipas a herdam. Critica as checklists genéricas, sem ligação ao design system usado.
**Nota:** a ACM Queue é uma revista para profissionais, não um artigo científico revisto por pares. É uma boa fonte de argumentação.

### 3. Aljedaani et al. (2024) ✅
**Aljedaani, W., Habib, A., Aljohani, A., Eler, M., & Feng, Y. (2024).** Does ChatGPT Generate Accessible Code? Investigating Accessibility Challenges in LLM-Generated Source Code. In *Proceedings of the 21st International Web for All Conference (W4A '24)* (pp. 165–176). ACM.
🔗 https://doi.org/10.1145/3677846.3677854
**Resumo:** 88 programadores pediram ao ChatGPT (GPT-3.5) que gerasse sítios web, sem pedir acessibilidade. **84% dos sítios gerados tinham violações** (74 de 88). Depois pediram ao ChatGPT que corrigisse as violações, e ele corrigiu uma parte. É o estudo de referência da área.

### 4. Gurita & Vatavu (2025) ✅ ⚠️
**Guriță, A.-E., & Vatavu, R.-D. (2025).** Insights and Implications of Evaluating Accessibility Compliance in AI-Generated Web Interfaces. In *Companion Proceedings of the ACM Web Conference 2025 (WWW Companion '25).* ACM.
🔗 https://doi.org/10.1145/3701716.3715552 · PDF: https://mintviz.usv.ro/publications/2025.WWW.pdf
**Resumo:** avaliou 50 interfaces geradas por 5 ferramentas de design com IA, face a critérios WCAG 2.1. Comparou prompts sem referência a acessibilidade com prompts que pediam acessibilidade explicitamente. Incluir a acessibilidade no prompt não melhorou a conformidade de forma consistente.
**Nota:** é um artigo **Companion** (curto) e avalia **interfaces visuais**, não código.
**Alternativa a considerar:** os mesmos autores publicaram, também em 2025, um artigo sobre **código** gerado pelo ChatGPT e pelo Claude: *When LLM-Generated Code Perpetuates User Interface Accessibility Barriers, How Can We Break the Cycle?*, W4A '25. https://doi.org/10.1145/3744257.3744266

### 5. Peng et al. (2023) ✅
**Peng, S., Kalliamvakou, E., Cihon, P., & Demirer, M. (2023).** The Impact of AI on Developer Productivity: Evidence from GitHub Copilot. *arXiv:2302.06590.*
🔗 https://doi.org/10.48550/arXiv.2302.06590
**Resumo:** experiência controlada com programadores que tinham de implementar um servidor HTTP em JavaScript. O grupo com o GitHub Copilot terminou a tarefa **55,8% mais depressa**. Mostra ganhos em tarefas bem delimitadas.
**Nota:** é um preprint (Microsoft Research, GitHub e MIT), mas muito citado.

### 6. Becker et al. (2025) ✅
**Becker, J., Rush, N., Barnes, E., & Rein, D. (2025).** Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity. *arXiv:2507.09089.*
🔗 https://doi.org/10.48550/arXiv.2507.09089
**Resumo:** ensaio controlado aleatorizado (METR) com 16 programadores experientes, em 246 tarefas reais nos seus próprios projetos open source. Com ferramentas de IA, demoraram **19% mais tempo**, embora achassem que tinham sido mais rápidos. É o contraponto ao estudo de Peng: em projetos maduros, a IA pode atrasar.

### 7. Silva et al. (2026) ✅ ⚠️
**Silva, L., Rocha, T., Davila, N., & Pinto, G. (2026).** Design-System-Aware Development with AI: Evaluating Productivity and Design Consistency. *arXiv:2607.13156.*
🔗 https://arxiv.org/abs/2607.13156
**Resumo:** experiência controlada numa grande empresa brasileira que compara três formas de desenvolver: manual, só com o design system, e com IA que conhece o design system (Angular, iOS e Android). Com a IA, o tempo de entrega baixou entre 46,7% e 69,4% e as tarefas ficaram mais completas. **Não avalia a acessibilidade** (confirmado no texto).
**Nota:** é um preprint, ainda não publicado com revisão por pares. É o estudo mais próximo da tua tese.

### 8. WCAG 2.2 ✅
**World Wide Web Consortium (W3C). (2024).** *Web Content Accessibility Guidelines (WCAG) 2.2* (W3C Recommendation, 12 de dezembro de 2024).
🔗 https://www.w3.org/TR/WCAG22/
**Resumo:** a norma internacional de acessibilidade de conteúdos web. Publicada como Recomendação em outubro de 2023 e atualizada em dezembro de 2024. Acrescenta 9 critérios à WCAG 2.1, e quem cumpre a 2.2 cumpre também a 2.1 e a 2.0.

### 9. Design Tokens Format Module 2025.10 ✅ ⚠️
**Design Tokens Community Group. (2025).** *Design Tokens Format Module 2025.10* (Final Community Group Report, 28 de outubro de 2025).
🔗 https://www.designtokens.org/TR/2025.10/format/
**Resumo:** especificação do formato de ficheiro para trocar design tokens (cores, espaçamentos, tipografia) entre ferramentas. Foi a primeira versão estável, publicada em outubro de 2025.
**Nota:** é um relatório de um Community Group do W3C. **Não é uma norma W3C** e não segue o processo oficial de normalização. Escreve "especificação comunitária", não "norma".

### 10. Model Context Protocol (MCP) ✅ (substitui o artigo de blog da formalização)
**Model Context Protocol. (2026).** *Model Context Protocol Specification* (versão 2026-07-28).
🔗 https://modelcontextprotocol.io/specification/2026-07-28
**Resumo:** protocolo aberto, baseado em JSON-RPC, que liga aplicações de LLM a fontes de dados e ferramentas externas. Os servidores disponibilizam *resources* (contexto), *prompts* (modelos de mensagem) e *tools* (funções). Os *prompts* e *resources* do MCP são exatamente o mecanismo para servir o teu catálogo e o design system.
**Nota:** a formalização cita o anúncio da Anthropic (2024). Para a tese, cita a especificação, com a versão.

### 11. Decreto-Lei n.º 83/2018 ✅
**Decreto-Lei n.º 83/2018, de 19 de outubro.** *Diário da República*, 1.ª série, n.º 202.
🔗 https://diariodarepublica.pt/dr/detalhe/decreto-lei/83-2018-116734769
**Resumo:** transpõe para Portugal a Diretiva (UE) 2016/2102. Define os requisitos de acessibilidade dos sítios web e das aplicações móveis dos organismos públicos, onde as universidades se incluem, e obriga a publicar uma declaração de acessibilidade.

---

## B. Para a Metodologia (secção 5)

### 12. Hevner et al. (2004) ✅
**Hevner, A. R., March, S. T., Park, J., & Ram, S. (2004).** Design Science in Information Systems Research. *MIS Quarterly, 28*(1), 75–105.
🔗 https://doi.org/10.2307/25148625
**Resumo:** artigo fundador da Design Science Research. Defende que se produz conhecimento ao construir e avaliar artefactos, e propõe 7 diretrizes (por exemplo: o artefacto, a relevância do problema, a avaliação rigorosa, os contributos).

### 13. Peffers et al. (2007) ✅
**Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007).** A Design Science Research Methodology for Information Systems Research. *Journal of Management Information Systems, 24*(3), 45–77.
🔗 https://doi.org/10.2753/MIS0742-1222240302
**Resumo:** transforma a DSR num processo com 6 atividades: identificar o problema, definir objetivos, conceber e desenvolver, demonstrar, avaliar e comunicar. É a estrutura que a tua formalização segue.

### 14. Basili et al. (1994) ✅
**Basili, V. R., Caldiera, G., & Rombach, H. D. (1994).** The Goal Question Metric Approach. In J. J. Marciniak (Ed.), *Encyclopedia of Software Engineering* (pp. 528–532). Wiley.
🔗 https://www.cs.umd.edu/~mvz/handouts/gqm.pdf
**Resumo:** método para definir métricas a partir de objetivos. Primeiro defines o objetivo (Goal), depois as perguntas que mostram se foi atingido (Question), e por fim as métricas que respondem às perguntas (Metric). É o que usas para chegar à conformidade, à acessibilidade e ao esforço.

### 15. Arksey & O'Malley (2005) ✅
**Arksey, H., & O'Malley, L. (2005).** Scoping studies: towards a methodological framework. *International Journal of Social Research Methodology, 8*(1), 19–32.
🔗 https://doi.org/10.1080/1364557032000119616
**Resumo:** primeiro enquadramento metodológico para revisões de âmbito. Distingue-as das revisões sistemáticas e propõe 5 etapas, mais uma opcional de consulta a partes interessadas. As tuas entrevistas à UPdigital encaixam nessa etapa.

### 16. Tricco et al. (2018) ✅
**Tricco, A. C., Lillie, E., Zarin, W., et al. (2018).** PRISMA Extension for Scoping Reviews (PRISMA-ScR): Checklist and Explanation. *Annals of Internal Medicine, 169*(7), 467–473.
🔗 https://doi.org/10.7326/M18-0850
**Resumo:** lista de verificação para reportar revisões de âmbito, com 20 itens obrigatórios e 2 opcionais. Inclui o diagrama de fluxo dos artigos encontrados, triados e incluídos.

---

## C. Para o Estado da Arte (secção 4)

### 17. Ma, Wobbrock et al. (2026), PACE ✅
**Ma, Y., Wobbrock, J. O., Devon, J., Gustafson, A., Fairchild, M., Mankoff, J., & Potluri, V. (2026).** Prompt and Circumstance: Evaluating Accessibility in LLM-Generated HTML Form Components. In *ASSETS '26.* ACM.
🔗 https://doi.org/10.1145/3797867.3828975 · PDF aberto: https://faculty.washington.edu/wobbrock/pubs/assets-26.04.pdf
**Resumo:** propõe o PACE, um banco de testes controlado para avaliar a acessibilidade de componentes de formulário HTML gerados por LLM. Avaliou 58 componentes, variando o modelo, o prompt de sistema e o pedido. Os autores sublinham que os erros têm mais impacto em componentes reutilizáveis de design systems. **É o modelo para o teu benchmark.**
**Nota:** o texto completo está disponível (o Elicit dizia que só havia resumo). Curiosidade: a conferência ASSETS 2026 foi em **Vila Nova de Gaia**.

### 18. Suh et al. (2025/2026), FeedA11y ✅ ⚠️
**Suh, H., Tafreshipour, M., Malek, S., & Ahmed, I. (2025).** Human or LLM? A Comparative Study on Accessible Code Generation Capability. *arXiv:2503.15885.* Versão em revista: *An Empirical Study on Evaluating Accessible Code Generation Capabilities of LLMs*, ACM TOSEM (2026).
🔗 https://doi.org/10.48550/arXiv.2503.15885
**Resumo:** compara código web gerado por LLM com código escrito por humanos. Os LLM saem-se bem no básico (contraste, texto alternativo), mas falham em problemas complexos. Propõe o FeedA11y, que devolve os resultados da avaliação de acessibilidade ao modelo para corrigir o código de forma iterativa, com melhores resultados do que as outras técnicas.
**Nota:** a versão TOSEM existe, mas só fica em acesso aberto em 2027. Pede o PDF pela b-on ou cita o preprint.

### 19. Xavier et al. (2025) ✅
**Xavier, L., Rabelo, D., Martins, R., & Viana, W. (2025).** Image-to-UI Accessibility: Assessing ChatGPT's Effectiveness in Generating Accessible Android Screens from Figma Templates. In *Proceedings of WebMedia 2025.* SBC.
🔗 https://sol.sbc.org.br/index.php/webmedia/article/view/37974
**Resumo:** o ChatGPT-4 gerou código Jetpack Compose a partir de 60 ecrãs Figma. O Google Accessibility Scanner encontrou 302 problemas. Devolver os problemas ao modelo reduziu-os, mas também introduziu violações novas. Conclusão: a supervisão humana continua necessária.

### 20. Ventura et al. (2025) ✅
**Ventura, C., Rabelo, D., Darin, T., & Viana, W. (2025).** Accessibility Evaluation of LLM-Generated Android Code in React Native. In *Proceedings of IHC 2025* (pp. 1301–1322). SBC.
🔗 https://doi.org/10.5753/ihc.2025.10833
**Resumo:** avaliou código React Native gerado pelo GPT-4o mini, DeepSeek V3 e Gemini 2.0 Flash, comparando tipos de prompt (zero-shot e few-shot) e línguas (português e inglês).

### 21. Kolthoff et al. (2025), GUIDE ✅
**Kolthoff, K., Kretzer, F., Bartelt, C., Maedche, A., & Ponzetto, S. P. (2025).** GUIDE: LLM-Driven GUI Generation Decomposition for Automated Prototyping. In *ICSE 2025 Companion (Demonstrations)* (pp. 1–4). IEEE/ACM.
🔗 https://doi.org/10.48550/arXiv.2502.21068
**Resumo:** plugin para o Figma que decompõe a descrição de uma interface em partes e usa RAG para ir buscar componentes reais de uma biblioteca (Material Design). Evita regenerar o protótipo inteiro a cada alteração. É um precedente de "dar à IA os componentes aprovados" como contexto.

### 22. Xiao et al. (2026), ComUICoder ✅ ⚠️
**Xiao, J., Qin, J., Li, S., Lam, M. H., Wan, Y., Huang, J., Huo, Y., & Lyu, M. R. (2026).** ComUICoder: Component-based Reusable UI Code Generation for Complex Websites via Semantic Segmentation and Element-wise Feedback. *arXiv:2602.19276.*
🔗 https://arxiv.org/abs/2602.19276
**Resumo:** gera código de interface organizado em componentes reutilizáveis, a partir de páginas complexas. Usa feedback elemento a elemento para corrigir inconsistências. Propõe também um benchmark (ComUIBench). Útil para o pilar de validação e correção.
**Nota:** é um preprint da CUHK, com código público.

### 23. MacNeil et al. (2023) ✅
**MacNeil, S., Tran, A., Kim, J., Huang, Z., Bernstein, S., & Mogil, D. (2023).** Prompt Middleware: Mapping Prompts for Large Language Models to UI Affordances. *arXiv:2307.01142.*
🔗 https://doi.org/10.48550/arXiv.2307.01142
**Resumo:** propõe três formas de ligar interfaces a LLM: prompts estáticos definidos por especialistas, prompts gerados a partir de templates com opções, e prompts livres. É a base conceptual para um catálogo institucional de prompts.

### 24. Clarisó & Cabot (2023) ✅ (+ versão alargada em revista)
**Clarisó, R., & Cabot, J. (2023).** Model-Driven Prompt Engineering. In *MODELS 2023.* ACM/IEEE.
🔗 PDF: https://modeling-languages.com/wp-content/uploads/2023/08/model-driven-prompt-engineering.pdf
**Versão alargada, preferível para citar:** Morales, S., Clarisó, R., & Cabot, J. (2025). Impromptu: a framework for model-driven prompt engineering. *Software and Systems Modeling, 24*(6), 1627–1645. https://doi.org/10.1007/s10270-024-01235-4
**Resumo:** aplica engenharia orientada a modelos aos prompts. Uma linguagem própria (DSL) define prompts independentes da plataforma, com versões e encadeamento. Justifica tratar o catálogo de prompts como um artefacto de engenharia mantido ao longo do tempo.

### 25. Liu, Sra & Xiao (2024), CrowdGenUI ✅
**Liu, Y., Sra, M., & Xiao, C. (2024).** CrowdGenUI: Aligning LLM-Based UI Generation with Crowdsourced User Preferences. *arXiv:2411.03477.*
🔗 https://arxiv.org/abs/2411.03477
**Resumo:** construiu uma biblioteca de preferências de 50 utilizadores e injeta-a no LLM para gerar widgets alinhados com essas preferências. É análogo a injetar regras institucionais.

### 26. Lee (2025) ✅ ⚠️
**Lee, K. (2025).** Towards a Working Definition of Designing Generative User Interfaces. In *DIS '25 Companion* (pp. 489–495). ACM.
🔗 https://doi.org/10.1145/3715668.3736365
**Resumo:** define "Generative UI" a partir de uma revisão de 127 publicações, 18 entrevistas a especialistas e 12 casos. Descreve-a como um processo iterativo de co-criação entre designer e IA.
**Nota:** saiu na categoria "Provocations and Works in Progress" (DIS Companion), não é um artigo completo.

### 27. Saha & Mittal (2026) ❌ NÃO VERIFICADO
**Saha, D., & Mittal, A. (2026).** Accessibility Compliance of AI-Generated UI Components: An Empirical Study With Architectural Implications. *IEEE EIT 2026* (segundo o Elicit).
**Estado:** não encontrei este artigo em nenhuma pesquisa web, nem no IEEE nem no Google. **Não cites sem confirmar no IEEE Xplore** (acesso ISEP). Se não aparecer, deixa-o de fora.

---

## D. Encontrado durante a verificação (candidato a incluir)
**Generated Inaccessible: Measuring WCAG Violations in AI UI Design Tools.** *W4A '26.* ACM. https://doi.org/10.1145/3800424.3800430
Avalia 21 880 verificações de acessibilidade: as interfaces geradas por IA só cumprem 29% dos critérios. Pedir acessibilidade no prompt **piorou** a conformidade. Reforça o argumento de Gurita & Vatavu (2025) e é uma fonte mais recente e maior. Confirma os autores antes de citar.
