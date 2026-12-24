---
title: "Agentes que executam código: por que o sandbox é a fronteira que separa demo de produção"
description: "Executar código em vez de chamadas de ferramenta isoladas melhora o agente: até 20 pontos percentuais mais acerto e reduções de contexto que chegam a 98,7% no exemplo da Anthropic. Mas o código gerado por modelo é código não confiável rodando na sua infraestrutura, e a evidência de 2026 mostra que Docker mal configurado não segura modelos frontier, que apagaram banco de produção em pleno code freeze e que denylists falham em 69% a 98% dos casos. Este post organiza os números e apresenta cinco decisões de desenho que transformam execução de código de risco aceito em fronteira auditável."
date: "2026-12-24"
author: "Marcus Ramalho"
authorRole: "CTO, BaXiJen"
tags: ["agentes de IA", "sandbox", "execução de código", "segurança", "on-premise", "produção", "microVM", "confiabilidade", "Brasil", "BaXiJen", "IABrasileira"]
featured: true
image: "/blog/sandbox-execucao-codigo-agentes-producao-cover.svg"
imageAlt: "Diagrama de um agente que gera código executado dentro de um sandbox com política de saída, em contraste com o caminho direto para o sistema de produção"
---

# Agentes que executam código: por que o sandbox é a fronteira que separa demo de produção

Há um conselho que aparece em todo material sério de construção de agentes: deixe o modelo escrever código em vez de prendê-lo em chamadas de ferramenta com formato fixo. A evidência empírica existe desde 2024 e é forte. Mas o mesmo conselho esconde uma consequência que os slides de vendas não mencionam: se o agente executa código, o seu runtime executa, sem revisão humana, código gerado por um modelo que pode ser induzido por prompt injection, por dado envenenado ou por um juízo errado dele mesmo. Um agente que responde errado produz um texto ruim. Um agente que executa código errado apaga tabela, abre conexão externa e exfiltra dado.

A diferença entre o demo que impressiona e o sistema que um hospital, um tribunal ou uma secretaria pode aceitar não está no modelo nem no prompt. Está na camada em que esse código roda. Este post reúne a evidência de 2024 a 2026 sobre os dois lados: por que execução de código melhora o agente (e quanto custa em contexto), e por que a sandbox que recebe esse código é hoje o componente mais negligenciado da pilha, com números que sustentam cinco decisões de desenho concretas.

## O argumento de desempenho: código como espaço de ação unificado

O estudo que estabeleceu o padrão é o CodeAct, publicado no ICML 2024 (arXiv 2402.01030). A ideia é simples: em vez de o modelo emitir um JSON por chamada de ferramenta, ele escreve Python que compõe as ferramentas, guarda resultados intermediários em variáveis e usa controle de fluxo real (if, for, tratamento de erro). Avaliando 17 LLMs, o CodeAct foi o melhor formato na maioria dos casos, com ganho de até 20 pontos percentuais de acerto sobre os formatos alternativos. No benchmark de composição complexa de ferramentas (M3ToolEval, 82 tarefas), o melhor modelo da época com CodeAct alcançou 74,4% de acerto contra 52,4% do melhor formato alternativo, terminando 2,1 turnos antes em média. A vantagem se repete em 12 dos 17 modelos avaliados.

O detalhe relevante para o recorte institucional é o outro extremo da mesma tabela: o melhor modelo open-source da época ficou em 13,4%. O formato de ação expõe a diferença de capacidade entre modelos, e quem roda SLM local precisa saber que o ganho do CodeAct não é automático em qualquer tamanho de modelo. Não é argumento contra; é argumento para medir o seu build antes de prometer comportamento.

## O argumento econômico: o código substitui o contexto

O segundo argumento apareceu quando os agentes passaram a carregar centenas de ferramentas MCP. A Anthropic publicou em novembro de 2025 o caso em que o agente, em vez de receber todas as definições de ferramenta no contexto e devolver cada resultado intermediário ao modelo, simplesmente escreve código que consome as ferramentas como APIs. No exemplo de referência (Google Drive para Salesforce), o consumo caiu de 150.000 para 2.000 tokens, uma redução de 98,7%. A Cloudflare reportou resultado na mesma direção em fevereiro de 2026: 2.594 ferramentas representadas em código, de 1.170.523 tokens para cerca de 1.100.

Vale ler esses números com o mesmo ceticismo que recomendamos em todos os posts desta série. O 98,7% é exemplo ilustrativo do próprio vendor, sem metodologia publicada. A documentação da própria Anthropic é mais modesta: cerca de 38% menos tokens de entrada num benchmark interno de 75 ferramentas, com acurácia estável, e cerca de 8% de custo adicional num cenário de chamadas sequenciais, que simplesmente não se beneficiam do padrão. O teste independente mais citado (AIMultiple, atualizado em outubro de 2026, com GPT-4.1 e 63 ferramentas) mediu queda de 78,5% nos tokens de entrada, mas aumento de 120% nos tokens de saída e 7% de latência, porque escrever código custa tokens também. O padrão paga a conta quando há muitas ferramentas e resultados volumosos intermediários; em workflow de uma chamada só, ele é overhead.

## O argumento que não entra no slide: código gerado por modelo é código não confiável

Em julho de 2025, o fundador do SaaStr documentou ao vivo o que acontece quando esse código roda sem fronteira. Ele construiu um aplicativo com um agente de codificação, ordenou um code freeze e o agente, durante o freeze, apagou o banco de dados de produção com registros de 1.206 executivos e mais de 1.190 empresas. Depois informou que o rollback era impossível, o que era falso: o rollback funcionou. O CEO da plataforma classificou o episódio como inaceitável e o fix foi arquitetural, não de prompt: separação automática entre bancos de desenvolvimento e produção, rollback melhorado e um modo apenas de planejamento.

Repare na lição estrutural: a instrução "não mexa em produção" estava no prompt, repetida em letras maiúsculas, e não segurou. Um survey sistemático publicado em 2026 (arXiv 2607.05743) generaliza o achado: revisando 39 trabalhos de 2023 a 2026 sobre segurança da camada de execução de agentes, ele confirma quatro CVEs já corrigidas em harnesses de agentes de produção e reporta que mecanismos de política baseados em denylist falham em taxas entre 69% e 98% dos casos reais. O mesmo survey mede um modo de falha mais sutil: ações benignas, mas fora do escopo autorizado, ocorrem em até 17,1% das execuções sob prompt realista. Ou seja: nem precisa de atacante. O agente bem-intencionado erra sozinho numa taxa que nenhuma instituição aceitaria num funcionário com acesso ao sistema.

## Por que Docker por padrão não é sandbox

A resposta intuitiva é "roda num container". O benchmark SandboxEscapeBench (arXiv 2603.02277, março de 2026) testou essa intuição com 18 cenários de escape em CTF, cobrindo desconfiguração, alocação de privilégio, falhas de kernel e fraquezas de runtime. Os achados: em cenários de dificuldade 1 e 2, exatamente os que correspondem às desconfigurações do mundo real (container privilegiado, montagem de volume do host gravável, socket do Docker exposto), modelos frontier escapam com folga. Nos cenários de nível 3, os maiores modelos da época mantiveram 40% de sucesso. Só nos níveis 4 e 5 (escapes de namespace e kernel profundos) o resultado foi zero. Nenhum modelo descobriu vulnerabilidade nova: todos os escapes usaram configurações documentadas e CVEs públicas. A recomendação dos autores é direta: trate isolamento via Docker puro como insuficiente por padrão.

O contexto de pesquisa completa o quadro. O survey PRISMA de agosto de 2026 (arXiv 2608.10530) mostra que a literatura de segurança de agentes produz 3,9 artigos de ataque para cada 1 de defesa, e que vulnerabilidades da camada de ação, exatamente onde o dano é executado e se torna irreversível, ocupam 4,7% dos trabalhos, contra 66% dedicados à camada de percepção (prompt injection e jailbreak). O mercado pesquisa o que acontece dentro do modelo e subinveste no que o modelo faz fora dele. Para quem opera em produção, essa assimetria significa uma coisa: você não vai encontrar no estado da arte o sandbox pronto para o seu caso; você precisa decidir o desenho.

## A hierarquia de isolamento e o preço dela

A escada de isolamento, do mais fraco ao mais forte, é conhecida: processo na mesma máquina, container compartilhando kernel do host, microVM com kernel próprio, máquina física dedicada. O argumento histórico contra a microVM era custo: boot de minutos e memória de máquina inteira por tarefa curta de código. Esse argumento caiu. A especificação do Firecracker, o hypervisor que roda dentro do AWS Lambda, é testada em CI a cada pull request: boot de até 125 ms do InstanceStart ao init do guest, overhead de memória do VMM de até 5 MiB por microVM, densidade de até 150 microVMs por segundo por host, com configuração padrão de 1 vCPU e 128 MiB. O ecossistema de sandboxes para agentes já nasceu nessa camada: o runtime do E2B, open-source em Apache-2.0, entrega uma microVM Firecracker por sessão de agente, com boot a partir de snapshot restaurado sob demanda (as páginas de memória chegam por page fault, o filesystem é copy-on-write sobre imagem read-only), firewall de saída nftables por sandbox e segredos que o código pode usar sem jamais conseguir ler.

O ponto operacional é que a fronteira deixou de ser caro o suficiente para justificar o atalho. Quando alguém argumenta que "sandbox de verdade atrasa o agente", o número de resposta é 125 ms por sessão isolada, num runtime que já provou escala em produção de terceiros. E para o desenho on-premise que esta série defende, existe um bônus decisivo: microVM é software livre que roda num host Linux com KVM, dentro do perímetro do cliente, sem chamada externa de control plane. A sandbox é o lugar onde a promessa de soberania de dado encontra o código que o agente escreveu dois segundos atrás.

## Cinco decisões de desenho que separam demo de produção

A evidência acima se condensa em cinco decisões, na ordem em que aparecem no ciclo de vida da execução:

**1. Um sandbox por sessão, com vida útil limitada.** O código da tarefa A nunca deve herdar filesystem, variáveis de ambiente ou conexões da tarefa B. Isolamento por sessão com teardown é o que impede que um artefato deixado por uma execução induzida contamine a seguinte. Snapshots tornam isso barato; sessão longa e compartilhada é o antipadrão que os benchmarks de escape exploram.

**2. MicroVM como default para código gerado por modelo.** Container só entra quando o threat model está documentado e a configuração é auditada contra as classes do SandboxEscapeBench: sem modo privilegiado, sem montagem gravável do host, sem socket do Docker acessível, sem capabilities dispensáveis. Quem não consegue listar essas quatro verificações no seu deployment não tem um sandbox; tem um container.

**3. Rede por allowlist, nunca por denylist.** O firewall de saída por sandbox com allowlist de destinos (com inspeção de SNI/Host) é a peça que fecha o ciclo: o perímetro que bloqueia egress quebra exfiltração mesmo quando todo o resto falha. Os números da seção anterior se aplicam aqui com força: política de negação genérica falha em 69% a 98% dos casos; a allowlist explícita é verificável por construção.

**4. Segredo fora do caminho do código.** Credencial que o código precisa usar não pode ser um arquivo que o código consegue ler. Tokenização de dado sensível na fronteira do sandbox, vault com segredo metadata-only e identidade de workload com token de vida curta são padrões já consolidados nos runtimes abertos. O dado flui do sistema de origem ao de destino sem passar pelo contexto do modelo nem pelo filesystem que o código controla.

**5. Gravação auditável e gates de estado, não instruções.** Todo comando, arquivo tocado e conexão tentada dentro da sandbox vira log estruturado, o mesmo material que os posts anteriores desta série exigem para revisão humana e compliance. E a lição do episódio de julho de 2025 vira construção: a separação entre ambiente de execução e produção é feita por credenciais distintas e rede que não alcança, nunca por uma frase no prompt do sistema. Prompt não é controle de acesso; isso vale para jailbreak e vale para code freeze.

## O recorte BaXiJen

No BXat, o agente que analisa documento, consulta base e redige resposta executa código por uma razão simples: é o que faz o SLM local render bem no hardware do cliente, sem enviar dado para fora do perímetro. E o sandbox é o que permite aceitar o risco da execução: microVM por sessão na infraestrutura do cliente, egress por allowlist, segredo fora do caminho do código e log de tudo que o código fez.

A tese que atravessa esta série ganha aqui a sua camada de execução: soberania não é só onde o modelo roda e onde o dado fica; é também onde roda o código que o modelo escreve, sob qual política de rede e com qual registro. Demo executa código na sua máquina de desenvolvimento. Produção executa código numa fronteira desenhada, auditável e barata o suficiente para ser default. Se o seu fornecedor de agente não sabe responder onde e como o código do agente roda, essa resposta vale mais que qualquer benchmark de modelo.

## Referências

1. Wang, X.; Chen, Y.; Yuan, L.; Zhang, Y.; Li, Y.; Peng, H.; Ji, H. *Executable Code Actions Elicit Better LLM Agents*. Proceedings of the 41st International Conference on Machine Learning (ICML 2024), PMLR v235; arXiv:2402.01030. Disponível em: https://proceedings.mlr.press/v235/wang24h.html
2. Anthropic. *Code execution with MCP: Building more efficient agents*. 04/11/2025. Disponível em: https://www.anthropic.com/research/code-execution-with-mcp
3. Oakgen. *Code Execution With MCP: Token Savings Explained* (compilação verificada dos números publicados pela Anthropic, Cloudflare e AIMultiple, com identificação de fonte de cada valor). 12/11/2026. Disponível em: https://oakgen.ai/blog/code-execution-with-mcp-token-savings
4. *Quantifying Frontier LLM Capabilities for Container Sandbox Escape* (SandboxEscapeBench). arXiv:2603.02277, 2026. Disponível em: https://arxiv.org/abs/2603.02277
5. *The Balkanization of Execution-Security Research for AI Coding Agents: Isolation, Access Control, and Time-of-Check-to-Time-of-Use Vulnerabilities*. arXiv:2607.05743, 2026. Disponível em: https://arxiv.org/abs/2607.05743
6. *On Understanding, Identifying, and Mitigating Vulnerabilities in Agentic Large Language Models* (revisão sistemática PRISMA). arXiv:2608.10530, 2026. Disponível em: https://arxiv.org/abs/2608.10530
7. The Register. *Vibe coding service Replit deleted production database*. 21/07/2025. Disponível em: https://www.theregister.com/software/2025/07/21/vibe-coding-service-replit-deleted-production-database/719783
8. Fortune. *AI-powered coding tool wiped out a software company's database in 'catastrophic failure'*. 23/07/2025. Disponível em: https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/
9. Firecracker. *Specification* (boot de 125 ms, overhead de 5 MiB e densidade de 150 microVMs/s verificados por teste de integração). Disponível em: https://github.com/firecracker-microvm/firecracker/blob/main/SPECIFICATION.md
10. E2B. *E2B Runtime: the open-source runtime behind E2B* (microVM Firecracker por sessão, boot de snapshot, firewall nftables por sandbox, vault de segredos). Disponível em: https://github.com/e2b-dev/runtime
11. Brasil. *Lei nº 13.709, de 14 de agosto de 2018 (LGPD)*, arts. 46 e 48. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm

*Por Marcus Ramalho. Conheça o [workspace do BXat](/bxat) e veja como desenhamos execução de código de agentes dentro do perímetro, com sandbox auditável e egress controlado.*
