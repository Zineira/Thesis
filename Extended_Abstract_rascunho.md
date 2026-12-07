# Extended Abstract: rascunho de trabalho
Entrega: 16 de dezembro de 2026 · Estado: 🟢 feito · 🟡 em curso · ⚪ por fazer

---

## 1. Título provisório 🟢
Biblioteca Institucional de Prompts de Interface Alinhada com o Design System da U.Porto: Contexto Estruturado e Validação Automática na Geração de Interfaces por IA

---

## 2. Introdução e enquadramento do problema 🟢 (v2, cerca de 300 palavras)

Um *design system* institucional é um conjunto estruturado de princípios, componentes reutilizáveis, padrões de interface e regras de utilização que orienta a conceção dos produtos digitais de uma organização [Couldwell, 2019]. Ao concentrar padrões acessíveis em componentes partilhados, funciona também como veículo de acessibilidade [Wahid, 2024].

A inteligência artificial (IA) generativa é cada vez mais usada para produzir código de interface. Contudo, o código gerado apresenta frequentemente problemas de acessibilidade: num estudo com 88 sítios gerados, 84% continham violações [Aljedaani et al., 2024], e instruções explícitas no *prompt* não garantem melhores resultados [Gurita & Vatavu, 2025]. Na Universidade do Porto (U.Porto), admite-se como premissa que o código gerado se afasta do *design system* institucional, originando correções manuais e inconsistências entre aplicações. Esta premissa será validada durante a Preparação para Dissertação (PREPD).

O problema tem dimensões legal, técnica e de produtividade. Os serviços digitais da U.Porto devem cumprir os requisitos de acessibilidade do Decreto-Lei n.º 83/2018. As normas existentes cobrem partes do problema: a acessibilidade [WCAG 2.2], os *design tokens* [DTCG, 2025] e a ligação entre modelos de IA e fontes de dados [MCP]. Nenhuma, porém, define como medir a conformidade do código gerado com um *design system*. Quanto à produtividade, a evidência é contraditória [Peng et al., 2023; Becker et al., 2025]. Um estudo industrial recente reporta reduções de 46,7% a 69,4% no tempo de entrega com IA consciente do *design system* [Silva et al., 2026]. Contudo, os autores reconhecem que a evidência é ainda limitada, e o estudo não considera a acessibilidade.

O problema envolve programadores, designers, responsáveis pelo *design system*, utilizadores finais e a gestão institucional. Estes grupos privilegiam, respetivamente, a eficiência, a consistência, a acessibilidade e o cumprimento legal. Neste contexto, o presente trabalho propõe e avalia uma abordagem baseada em contexto estruturado e validação automática.

> **Notas:** v1 guardada em `Extended_Abstract_rascunho_v1_backup.md`. Removidos Liu, S. (2026), por ser uma fonte fraca, e Lee (2025), que passa para o estado da arte. Confirmar no texto completo de Aljedaani et al. (2024) a percentagem de problemas encontrados; pode reforçar a frase.

---

## 3. Pergunta(s) de investigação e objetivos 🟡 (cerca de ⅓ de página)

**Pergunta principal (QI):** Em que condições uma biblioteca institucional de *prompts*, associada a contexto estruturado e a validação automática, melhora a conformidade e a eficiência da produção de interfaces?

**Subperguntas:**
- **QI1:** Em que medida o contexto estruturado do *design system*, face a um *prompt* comum, aumenta a conformidade do código gerado?
- **QI2:** Que efeito acrescenta um ciclo automático de validação e correção à conformidade e à acessibilidade automatizada?
- **QI3:** Qual o impacto de cada condição no esforço de desenvolvimento, medido em tempo, iterações e correções manuais?

**Objetivos específicos:**
1. Rever a literatura e as soluções existentes e definir o protocolo de avaliação.
2. Formalizar um subconjunto do *design system* da U.Porto em formato legível por máquina (*tokens*, componentes e regras de acessibilidade).
3. Conceber um ciclo automático de validação e correção, com critérios de aceitação e limite de iterações.
4. Desenvolver um protótipo com um catálogo de *prompts* institucionais que forneça o contexto estruturado à IA, preferencialmente através de MCP.
5. Comparar experimentalmente três condições: *prompt* comum, contexto estruturado, e contexto estruturado com validação e correção.
6. Avaliar a conformidade, a acessibilidade automatizada e o esforço de desenvolvimento.

**Contributos esperados:** (i) uma representação do *design system* da U.Porto legível por máquina; (ii) um protótipo com catálogo de *prompts* e ciclo de validação; (iii) evidência experimental sobre o efeito incremental do contexto e da validação; (iv) um protocolo de avaliação reutilizável por outras instituições.

> **Notas:** os objetivos 1 a 6 correspondem aos da formalização aprovada. Os objetivos opcionais 7 a 9 (outros modelos, SIGARRA, Ágora) ficam de fora do Extended Abstract, ou entram numa linha apenas, para não aumentar o âmbito aparente. Cada subpergunta corresponde a uma comparação entre condições: QI1 compara a condição 1 com a 2; QI2 compara a 2 com a 3; QI3 compara todas.

---

## 4. Estado da arte ⚪ (1 a 1,5 páginas; depende do Elicit)

## 5. Metodologia proposta ⚪ (cerca de ⅓ de página)

## 6. Plano de trabalho ⚪ (cerca de ½ página)

## 7. Considerações éticas e profissionais ⚪ (cerca de ½ página)

## 8. Referências 🟢 (verificadas; detalhes, links e resumos em `Referencias_Verificadas.md`)
- Aljedaani, W., Habib, A., Aljohani, A., Eler, M., & Feng, Y. (2024). Does ChatGPT generate accessible code? Investigating accessibility challenges in LLM-generated source code. In *Proc. W4A '24* (pp. 165–176). ACM. https://doi.org/10.1145/3677846.3677854
- Becker, J., Rush, N., Barnes, E., & Rein, D. (2025). Measuring the impact of early-2025 AI on experienced open-source developer productivity. *arXiv:2507.09089*. https://doi.org/10.48550/arXiv.2507.09089
- Couldwell, A. (2019). *Laying the foundations: A book about design systems*. Edição de autor. https://designsystemfoundations.com/
- Decreto-Lei n.º 83/2018, de 19 de outubro. *Diário da República*, 1.ª série, n.º 202. https://diariodarepublica.pt/dr/detalhe/decreto-lei/83-2018-116734769
- Design Tokens Community Group. (2025). *Design Tokens Format Module 2025.10* (Final Community Group Report). https://www.designtokens.org/TR/2025.10/format/
- Guriță, A.-E., & Vatavu, R.-D. (2025). Insights and implications of evaluating accessibility compliance in AI-generated web interfaces. In *Companion Proc. ACM Web Conference 2025*. ACM. https://doi.org/10.1145/3701716.3715552
- Model Context Protocol. (2026). *Model Context Protocol specification* (versão 2026-07-28). https://modelcontextprotocol.io/specification/2026-07-28
- Peng, S., Kalliamvakou, E., Cihon, P., & Demirer, M. (2023). The impact of AI on developer productivity: Evidence from GitHub Copilot. *arXiv:2302.06590*. https://doi.org/10.48550/arXiv.2302.06590
- Silva, L., Rocha, T., Davila, N., & Pinto, G. (2026). Design-system-aware development with AI: Evaluating productivity and design consistency. *arXiv:2607.13156*. https://arxiv.org/abs/2607.13156
- Wahid, S. (2024). Design systems are accessibility delivery vehicles. *ACM Queue*. https://queue.acm.org/detail.cfm?id=3704443
- World Wide Web Consortium. (2024). *Web Content Accessibility Guidelines (WCAG) 2.2* (W3C Recommendation). https://www.w3.org/TR/WCAG22/

> A acrescentar com as secções 4 e 5: Hevner (2004), Peffers (2007), Basili (1994), Arksey & O'Malley (2005), Tricco (2018), Ma et al. (2026), Suh et al. (2025), Xavier et al. (2025), Kolthoff et al. (2025), MacNeil et al. (2023), Morales/Clarisó/Cabot (2025).
