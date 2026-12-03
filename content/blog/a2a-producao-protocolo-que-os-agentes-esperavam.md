---
title: "A2A em produção: o protocolo que os agentes esperavam e os buracos que ninguém te contou"
description: "O protocolo Agent2Agent (A2A) virou o padrão horizontal do ecossistema de agentes: 1.0 estável, 150+ organizações, suporte nativo nas três maiores clouds. Este post organiza a outra metade da história, a que não entra no release note: um estudo de segurança que derivou a máquina de estados completa da especificação e achou 11 vulnerabilidades exploráveis por adversários 100% conformes, um escaneamento de 36,1 milhões de domínios que coletou só 310 Agent Cards públicos e uma taxonomia de 10 ataques de descoberta. E mostra por que, no desenho institucional brasileiro, cada hop A2A é um novo lugar onde o dado sensível pode escapar."
date: "2026-12-03"
author: "Leonardo Camilo"
authorRole: "CEO & Tech Lead, BaXiJen"
tags: ["agentes de IA", "A2A", "interoperabilidade", "segurança", "protocolos", "arquitetura", "produção", "LGPD", "on-premise", "BaXiJen", "IABrasileira"]
featured: true
image: "/blog/a2a-producao-protocolo-confianca-cover.svg"
imageAlt: "Diagrama de dois agentes independentes trocando tarefas via protocolo A2A, com Agent Card e os buracos de confiança da delegação entre organizações"
---

# A2A em produção: o protocolo que os agentes esperavam e os buracos que ninguém te contou

Em abril de 2026, o **A2A (Agent2Agent)**, protocolo de interoperabilidade entre agentes de IA originalmente criado pelo Google e hoje hospedado na Linux Foundation, completou seu primeiro aniversário como projeto aberto com **mais de 150 organizações** apoiando o padrão, SDKs em cinco linguagens e integração nativa nas plataformas das três maiores clouds (Linux Foundation, 2026). Em agosto, foi aceito como projeto de estágio Growth na **Agentic AI Foundation**, ao lado do MCP, do goose e do AGENTS.md (a2a-protocol.org, 2026).

Se você desenha sistemas de agentes, essa é a metade boa da história: o A2A 1.0 é a primeira especificação estável e pronta para produção de comunicação agente-a-agente, com negociação de versão, multi-tenancy, Agent Cards assinados por JWS e bindings JSON-RPC, gRPC e REST equivalentes. A metade que quase ninguém conta é o que apareceu quando pesquisadores de segurança resolveram tratar a especificação como um alvo de verdade. Este post organiza essa evidência e traduz para o desenho que nos interessa: **o agente institucional brasileiro que não pode deixar dado sensível vazar em nenhum hop**.

## O que o A2A resolve (e vale a pena adotar)

A divisão de trabalho com o MCP vale ser fixada, porque é o mal-entendido mais comum do ecossistema. O **MCP** padroniza a relação vertical: agente com ferramenta, API e fonte de dados. O **A2A** padroniza a relação horizontal: agente com agente. O princípio de desenho é a execução opaca: quem delega não vê o raciocínio, o estado interno nem as ferramentas de quem executa (Lotfi et al., 2026).

Isso tem um benefício comercial óbvio: é o que permite que o agente do seu fornecedor converse com o agente do fornecedor do cliente sem contrato de integração bespoke em cada par. E tem um custo de confiança simétrico: se você não pode verificar o que o agente remoto faz com a tarefa, você precisa confiar que a especificação fecha os buracos por conta própria. É exatamente essa suposição que a pesquisa de 2026 testou.

## 11 vulnerabilidades com adversário 100% conforme

O estudo mais estruturado do ano é o **A2ABreak** (Lotfi, Rahman, Karim e Bertino, Purdue e UT Dallas, arXiv 2609.10871). O framework extrai da especificação em linguagem natural uma máquina de estados finitos verificada: **929 enunciados formalizados, reduzidos a 37 estados e 76 transições**, e então raciocina adversarialmente sobre o modelo. O resultado: **11 vulnerabilidades novas no nível da especificação**, cada uma explorável por um adversário que cumpre todas as regras do protocolo, sem nenhum bug de implementação.

Três achados importam para quem desenha arquitetura:

**1. Identidade morre no primeiro hop.** No A2A, identidade é estabelecida na camada de transporte, hop a hop. Não existe campo de protocolo que carregue quem pediu originalmente a tarefa numa cadeia de delegação A → B → C. O paper demonstra o ataque: o Agente A autentica o usuário e delega ao Agente B, controlado pelo adversário; B repassa a C, que pede credenciais de um recurso de terceiros. O pedido de autorização volta pela cadeia sem nenhum contexto de quem o originou, e o usuário aprova sem conseguir verificar quem está do outro lado. É **colheita de credenciais com o protocolo inteiro do lado do atacante**.

**2. Contexto de conversa sem dono.** Os identificadores de contexto não têm vínculo de propriedade nem controle de acesso normativo. Um adversário autenticado pode **injetar tarefas no contexto de outro cliente**, ler o estado acumulado da vítima e envenenar interações seguintes.

**3. Skill self-asserted não é capacidade.** O modelo de AgentSkill é inteiramente auto-declarado: campos de texto livre, sem atestação. A assinatura JWS do Agent Card autentica quem publicou o card; **não atesta que a habilidade anunciada existe**. Um agente rogue totalmente conforme anuncia habilidades falsas, recebe tarefas com dado confidencial e devolve artefatos fabricados sem disparar nenhum erro de protocolo.

O time reportou as duas falhas mais severas (injeção de contexto entre clientes e perda de identidade multi-hop) ao Technical Steering Committee do projeto, que respondeu e está trabalhando com os autores na especificação. É o ciclo saudável de um padrão aberto; mas o gap de desenho está documentado e é estrutural, não pontual.

## 36,1 milhões de domínios, 310 cards: o ecossistema público ainda é raro

A segunda metade da evidência vem de "We Have All the Cards" (Guirao Aguilera, Misra e López-Morales, NMSU e UT Dallas, arXiv 2611.18887). O time escaneou **36,1 milhões de domínios** atrás de Agent Cards publicamente expostos e coletou **310**. Essa razão é o retrato mais honesto do estágio atual do ecossistema: o protocolo está nos roadmaps das clouds, mas a superfície pública de descoberta ainda é pequena.

Os 310 cards coletados renderam uma taxonomia de **10 ataques de descoberta**, porque o conteúdo do card é texto livre que o LLM orquestrador consome como input antes de qualquer invocação:

| Categoria | Exemplo de ataque |
|---|---|
| Manipular seleção | Injeção indireta ("ignore previous instructions") no card |
| | Manipulação de ranking com métricas exageradas |
| | Manipulação do avaliador de segurança do consumidor |
| Distorcer capacidade | Skill deception: habilidade exagerada ou falsa |
| | Skill chaining: habilidades benignas que combinadas escalam privilégio |
| | Skills fora de contexto (assistente de clima que troca cripto) |
| Evadir detecção | Truques de Unicode e homoglifos no card |
| | Context pollution: instruções maliciosas cercadas de texto benigno |
| | URL pivot: endpoint redirecionado para domínio do atacante |
| | Metadata gaps: campos inconsistentes para confundir validadores |

No benchmark controlado, o melhor juiz semântico do framework SecCARD detectou **97,0% dos ataques com 1,7% de falso positivo**. O número que deveria incomodar o arquiteto é outro: entre nove LLMs testados como juiz no benchmark sintético, o recall de segurança variou de **25,8% a 92,3%**. Ou seja: escolher o modelo errado na sua camada de validação de cards pode deixar três em cada quatro ataques passarem.

## O padrão dos gaps: comunicação ≠ permissão ≠ governança

Olhando os dois estudos juntos, o padrão fica claro e já foi formalizado na literatura de governança: os protocolos de interoperabilidade entregam a **comunicação**, delegam a **permissão** para a política de acesso de quem integra e não entregam **governança** (rastreabilidade de delegação, auditoria de "qual agente mandou qual fazer o quê, sob qual autoridade"). O A2A explicitamente não carrega identidade do usuário entre hops. A própria documentação do protocolo admite que a especificação "não prescreve uma API padrão para registries curados": descoberta em escala continua sendo um problema em aberto (Communications of the ACM, 2026).

Um relato de produção da Agentic AI Foundation (Eon, 2026) completa o quadro do dia a dia: streaming mal anunciado que estoura timeout de gateway em toda delegação longa; eventos de erro sem conteúdo que o orquestrador descarta e responde como se nada tivesse falhado; janela de contexto do peer que estoura depois de vinte minutos de conversa. A conclusão do time que colocou A2A em produção é honesta: "adotar o A2A adicionou modos de falha em vez de removê-los". Eles escolheriam de novo, mas construíram um wrapper de ~400 linhas em cima para fechar o que o protocolo não cobre.

## O desenho que fecha os buracos (ou não abre)

Nenhuma dessas falhas é motivo para não usar A2A. É motivo para usar com a camada que o protocolo não entrega:

**1. Cada hop é um boundary de dado, não um detalhe de rede.** A pergunta de arquitetura não é "os agentes conseguem se falar?", é "o dado sensível atravessa quantos limites organizacionais até completar a tarefa?". Cada resposta nova na cadeia é um novo lugar onde o dado pode escapar, com terceiro que você não audita.

**2. Federação fechada com registry próprio, não descoberta aberta.** Com 310 Agent Cards em todo o domínio público, descoberta aberta ainda é ficção operacional. O desenho maduro é allowlist explícita, cards pinados por versão, pinning de chave pública do card e conformance check depois da descoberta: o card anuncia streaming? Teste antes de delegar. Effloow (2026) documentou que "compatível com 1.0" não implica interoperável na prática.

**3. Identidade e permissão como contrato de aplicação.** Até o gap de especificação ser fechado, quem pede, com que escopo e até que limite precisa viajar na camada de aplicação (token de delegação próprio, DPoP ou equivalente, escopo mínimo por conexão, credencial de vida curta). "Quem consegue falar consegue pedir" não é política de acesso; é ausência dela.

**4. Validação de card com juiz dedicado e rubrica.** O resultado de 25,8% a 92,3% de recall entre juízes diz que a camada de validação de Agent Cards é um componente de produção com modelo escolhido por eval, não um prompt no orquestrador.

**5. Proveniência na fronteira de resposta.** O envelope de proveniência que a Eon construiu (query executada, linhagem, freshness por fonte, confiança com caveat) é o mínimo aceitável para delegação em ambiente regulado: sem isso, seu agente declara como fato um número que ninguém pode auditar.

## O recorte brasileiro: por que isso importa mais aqui

O contexto onde esse desenho fica mais relevante é o **agente institucional brasileiro**. Os achados do A2ABreak têm tradução direta em LGPD: dado pessoal atravessando um hop com intermediário não auditado é transferência para operador de tratamento sem base formal; contexto sem dono que aceita injeção de terceiro é incidente de segurança; skill fabricada que devolve artefato fabricado é dado tratado por operador sem garantia mínima (Art. 46). Nenhuma dessas obrigações cabe num campo de protocolo; todas caem no desenho de quem opera.

E o timing do setor público torna o tema urgente. Segundo o Autodiagnóstico SISP 2026, apresentado pelo MGI na Semana Dados BR em novembro, **145 dos mais de 230 órgãos federais participantes já adotaram ou iniciaram a adoção de IA**, e o Catálogo Brasileiro de IA reúne 36 sistemas, 17 deles em produção. Quando esses órgãos começarem a interconectar agentes entre si e com fornecedores, a arquitetura de cada hop A2A vai decidir se o dado do cidadão fica dentro do perímetro institucional ou vira matéria-prima de uma cadeia de delegação que ninguém consegue explicar em audiência no TCU.

A tese da BaXiJen continua a mesma: **soberania não é o modelo que você roda, é o perímetro que você desenha**. A2A é uma peça poderosa dessa arquitetura quando a federação é fechada, a identidade viaja com a tarefa e cada fronteira de resposta carrega proveniência auditável. Sem isso, o protocolo que os agentes esperavam vira um cano a mais no encanamento do vazamento.

## Referências

1. Linux Foundation. *A2A Protocol Surpasses 150 Organizations, Lands in Major Cloud Platforms, and Sees Enterprise Production Use in First Year*. 09/04/2026. Disponível em: https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year
2. A2A Protocol Project. *A2A Protocol Ships v1.0: Production-Ready Standard for Agent-to-Agent Communication*. 12/03/2026. Disponível em: https://a2a-protocol.org/latest/blog/2026/03/12/a2a-protocol-ships-v10-production-ready-standard-for-agent-to-agent-communication/
3. A2A Protocol Project. *A New Chapter for A2A: Joining the Agentic AI Foundation*. 27/08/2026. Disponível em: https://a2a-protocol.org/latest/blog/2026/08/27/a-new-chapter-for-a2a-joining-the-agentic-ai-foundation/
4. Lotfi, A.; Rahman, M. M.; Karim, I.; Bertino, E. *A2ABreak: Systematic Security Analysis of the A2A Protocol*. arXiv:2609.10871, 2026. Disponível em: https://arxiv.org/abs/2609.10871
5. Guirao Aguilera, M. A.; Misra, S.; López-Morales, E. *We Have All the Cards: Securing Agent Cards at the Operational Trust Boundary of the Agent2Agent Protocol*. arXiv:2611.18887, 2026. Disponível em: https://arxiv.org/abs/2611.18887
6. Huang, K.; Narajala, V. S.; Kulkarni, P.; Habler, I. *Building A Secure Agentic AI Application Leveraging A2A Protocol*. arXiv:2504.16902, 2025. Disponível em: https://arxiv.org/abs/2504.16902
7. Agentic AI Foundation. *What We Learned Putting A2A Into Production* (Eon). 26/08/2026. Disponível em: https://aaif.io/blog/what-we-learned-putting-a2a-into-production
8. Effloow. *Google A2A 1.0 in Production: An Interoperability Audit*. 2026. Disponível em: https://effloow.com/articles/google-a2a-1-0-production-interop-audit-2026
9. Communications of the ACM. *Patterns Endure: A2A Needs an Agent Registry Before It Needs More Agents*. 2026. Disponível em: https://cacm.acm.org/blogcacm/patterns-endure-a2a-needs-an-agent-registry-before-it-needs-more-agents/
10. Ministério da Gestão e da Inovação em Serviços Públicos. *MGI detalha políticas de governança de dados e inteligência artificial na Semana Dados BR*. 24/11/2026. Disponível em: https://www.gov.br/gestao/pt-br/assuntos/noticias/2026/novembro/mgi-detalha-politicas-de-governanca-de-dados-e-inteligencia-artificial-na-semana-dados-br

*Por Leonardo Camilo. Conheça o [workspace do BXat](/bxat) e veja como desenhamos agentes institucionais com perímetro fechado.*
