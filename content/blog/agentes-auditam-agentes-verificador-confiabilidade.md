---
title: "Agentes que auditam agentes: por que o verificador é o componente mais caro e menos confiável da sua pilha de IA"
description: "Colocar um segundo modelo para julgar a saída do primeiro virou padrão em agentes de produção, mas os números de 2026 são desconfortáveis: a concordância com especialistas humanos cai de 85% para 66% quando se conta tudo, a verificação de processo em sistemas multiagente nem sempre melhora o resultado, e 31% dos vereditos corretos se perdem quando a trajetória muda de representação. Este post destrincha as evidências e mostra como desenhar um gate de verificação que pagam a própria conta."
date: "2026-11-26"
author: "Marcus Ramalho"
authorRole: "CTO, BaXiJen"
tags: ["agentes de IA", "LLM-as-a-judge", "verificação", "observabilidade", "avaliação de modelos", "multiagente", "confiabilidade", "on-premise", "BaXiJen", "IABrasileira"]
featured: true
image: "/blog/agentes-auditam-agentes-verificador-cover.svg"
imageAlt: "Diagrama de um pipeline agêntico com um segundo modelo atuando como verificador da saída do primeiro, com métricas de concordância e viés"
---

# Agentes que auditam agentes: por que o verificador é o componente mais caro e menos confiável da sua pilha de IA

A ideia parece óbvia e virou receita de arquitetura: se o agente erra, coloque **um segundo modelo para julgar a saída do primeiro** e bloqueie o que for ruim. O problema é que essa receita entra na pilha como se o verificador fosse um firewall, e ele se comporta mais como um revisor humano sobrecarregado: julga mal sob pressão de contexto, tem vício de estilo, prefere o texto que ele mesmo escreveria e, na pior hipótese, dá veredito certo numa representação da trajetória e errado em outra.

Em 2026 a literatura finalmente colocou números nesses sintomas. A concordância do juiz com especialistas humanos é de **85%** num tipo de contagem e **66%** em outra, com os mesmos votos. Um estudo sistemático de verificação em sistemas multiagente (MAS) concluiu que **verificação de processo não melhora o resultado de forma consistente**. E um teste novo de confiabilidade mediu que cerca de **31% dos vereditos corretos não sobrevivem** quando a execução muda de representação. Este post organiza essa evidência e propõe o desenho de gate que se sustenta com esses números na mesa, não contra eles.

## O baseline: quanto vale o julgamento de um modelo?

O ponto de partida é o benchmark MT-Bench, de Zheng et al. (NeurIPS 2023), que consagrou o LLM-as-a-judge. O número que circula em documentação de fornecedor é a concordância de **85%** entre GPT-4 e especialistas humanos, acima dos **81%** de concordância entre os próprios humanos. O que quase nunca aparece junto é a outra linha da mesma tabela: contando os empates e os votos inconsistentes, a concordância cai para **66%**, contra **63%** entre humanos. Os dois números descrevem os mesmos votos; a diferença é só como se contam. E nenhum dos dois diz que o juiz "acerta 85% das vezes": diz que ele concorda com especialistas tanto quanto um especialista concorda com outro.

Uma análise posterior de Mettu deixa o teto humano ainda mais nítido. Comparando um avaliador humano contra a maioria dos outros 64 (a comparação estatisticamente justa com um juiz), o teto sobe para **88,2%**: um GPT-4 bem configurado fica 2,7 pontos abaixo do teto, e apenas **14,9 pontos acima** de uma régua que escolhe sempre a resposta mais longa sem ler nada. O kappa de Krippendorff entre humanos é 0,485; adicionando o juiz ao pool, cai para 0,477. Tradução: o juiz equivale a **mais um avaliador humano**, não a uma régua de verdade objetiva.

## Viés não é bug pontual, é assinatura estatística do juiz

A literatura de 2026 desmontou a ideia de que viés do juiz é um detalhe de prompt. Três famílias dominam:

**Viés de estilo é o maior deles, e quase ninguém fala dele.** O estudo "Judging the Judges" (arXiv 2604.23178) comparou nove estratégias de mitigação em cinco modelos juízes e achou que o viés de estilo (markdown versus prosa simples) varia de **0,10 a 0,76** na baseline, muito acima do viés de posição, que ficou em **≤ 0,04** em todos os modelos. O resultado quebra a sabedoria de 2023: posição deixou de ser o vilão principal depois dos refinamentos de instruction tuning; o juiz moderno penaliza ou premia formato, não conteúdo.

**Viés de verbosidade é heterogêneo por modelo.** Na mesma amostra, Llama 3.3-70B prefere a resposta mais longa com viés de **+0,44**, Gemini 2.5 Pro **+0,40**, Claude Sonnet 4 na direção oposta (**-0,12**, prefere conciso) e GPT-4o é praticamente neutro (**-0,04**). O experimento é limpo: em pares de expansão, onde o texto mais longo é só enchimento, três dos cinco juízes preferem o mais longo; em pares de truncamento, onde o mais longo é genuinamente mais completo, todos acertam entre 0,88 e 1,00. Ou seja: **todos reconhecem completude, mas alguns pagam por enchimento**.

**Viés de autopreferência é real, mas não é universal.** O estudo original (Panickssery et al., 2024) mostrou GPT-4 com gap de recall de **0,52** entre preferir e não preferir a própria saída, e atribuiu a causa à perplexidade: o juiz nota como "melhor" o texto que lhe é estatisticamente familiar. A quantificação mais recente (arXiv 2604.22891), sobre 20 modelos, encontrou viés estatisticamente significante em 17 deles, mas com direção dividida: 8 com autopreferência positiva, 9 negativa. A capacidade do modelo está **descorrelacionada ou negativamente correlacionada** com baixa autopreferência, então "use um modelo melhor como juiz" não resolve. A mitigação que funcionou: avaliação estruturada multi-dimensional (decompor o julgamento em critérios e pesos explícitos), que **reduziu o viés em 31,5% em média**.

A implicação de arquitetura é direta: um gate de verificação sem rubrica estruturada herda o vício de estilo do modelo juiz e aplica a assinatura estatística dele em cima da sua produção, todos os dias, sem que nada no dashboard acuse.

## Verificação em sistema multiagente: quando o segundo par de olhos não ajuda

O MAS-ProVe (Venkatramani et al., Rutgers/Salesforce, arXiv 2602.03053) é o primeiro estudo sistemático de verificação de processo em MAS: seis frameworks multiagente, três paradigmas de verificação (LLM-as-a-judge, reward models e process reward models), cinco verificadores, quatro estratégias de contexto, benchmarks de matemática e de busca agêntica. Os achados que importam para quem roda agentes em produção:

| Achado | Número |
|---|---|
| LLM-as-a-judge supera reward models escalar | em 24 de 36 configurações |
| Verificador treinado (FARE-20B) supera juiz generalista | em vários benchmarks (ex.: AIME24, GAIA) |
| Contexto mínimo (só o passo) vence histórico cru | eficiência 33-39 vs 7-10 pts/1000 tokens |
| Overhead de contexto cru | 3-4× mais tokens, com acurácia igual ou pior |
| Verificação recupera query fundamentalmente insolúvel | quase nunca |

Duas leituras se destacam. Primeira: **o limiar de raciocínio exigido para verificar uma trajetória é menor do que para gerá-la**. A diferença de desempenho entre um juiz pequeno (GPT-4o-mini) e um juiz de raciocínio (GPT-5-mini) é significativamente menor quando ambos atuam como verificadores do que quando atuam como resolvedores. Isso é uma boa notícia econômica para quem roda on-premise: o verificador não precisa ser o modelo maior, pode ser um modelo menor e dedicado, idealmente afinado para a tarefa (o FARE-20B, treinado para verificação, superou os generalistas).

Segunda: **há um teto de solubilidade que nenhum verificador atravessa**. Em queries onde a política de base gera 0% de sucesso em todas as trajetórias amostradas, a verificação quase nunca produz ressurreição completa: ela poda caminhos errados que existem, não sintetiza caminhos certos que não existem. Quem dimensiona um gate de verificação esperando que ele transforme um agente fraco em agente forte está comprando estabilidade, não capacidade.

## A fragilidade silenciosa: o veredito muda quando a representação muda

O achado mais desconfortável do ano veio do estudo de **Verification Transport** (arXiv 2611.18471). A pergunta: quando a mesma execução de agente é exposta ao verificador através de uma abstração diferente (histórico compactado, delegação entre agentes, ferramentas compostas), o veredito correto se mantém?

| Abstração | Taxa de falha de transporte (VTFR) |
|---|---|
| Compactação de histórico | 20,3% |
| Delegação entre agentes | 30,9% |
| Abstração macro | 31,0% |

Em quase um terço dos casos, um veredito que estava **correto na visão nativa da execução** vira incorreto ou deixa de ser emitido quando a evidência atravessa uma fronteira de representação. A recuperação é boa: restaurar a proveniência da execução recupera **85,5% das falhas** com degradação de apenas 5,2% nos vereditos que já sobreviveram. Mas o dado de calibragem é brutal para quem desenha pipeline: se o seu verificador roda sobre o histórico compactado que o agente de produção carrega, ele está auditando uma versão da execução na qual os próprios vereditos não se sustentam.

## O desenho de gate que sobrevive a esses números

Com essa evidência, um gate de verificação que se sustenta em produção precisa de cinco decisões conscientes:

**1. Rubrica estruturada, não julgamento livre.** A mitigação com maior evidência é decompor o julgamento em critérios e pesos explícitos (redução de 31,5% de viés de autopreferência). O verificador recebe schema, não pergunta aberta. Isso também mata parte do viés de estilo, porque o juiz responde por dimensão em vez de votar no todo.

**2. Verificador pequeno e dedicado, não o modelo maior.** O MAS-ProVe mostra que o limiar de verificação é menor que o de geração, e que juízes afinados superam generalistas. Em desenho on-premise, isso significa um segundo modelo menor residente na mesma GPU ou num servidor auxiliar, com custo marginal de inferência e latência previsível.

**3. Verificar o passo, não o histórico cru.** A estratégia de contexto só-com-o-passo empata ou supera o histórico completo em acurácia com uma fração dos tokens. Enviar a conversa inteira ao juiz é pagar 3-4× mais para introduzir ruído que degrada o próprio veredito.

**4. Proveniência como contrato.** O Verification Transport mostra que vereditos não sobrevivem a mudanças de representação sem a evidência original. Se o seu pipeline compacta histórico ou delega entre agentes, o gate precisa rodar sobre o trace nativo ou sobre uma proveniência restaurável, nunca sobre o resumo que o agente carrega.

**5. Métrica de gate com custo contabilizado.** Um verificador que bloqueia 8% das respostas e acerta 85% da concordância com humanos precisa ter o custo por requisição no mesmo dashboard que o valor do erro que evita. Gate sem contabilidade de custo vira religião: ninguém sabe se paga a própria conta.

## O que isso muda para o recorte institucional brasileiro

O contexto onde esse desenho fica mais relevante é o agente institucional que não pode mandar dado sensível para API externa. Lá, o juiz externo de Frontier não existe como opção: o verificador é **outro modelo open-source rodando na sua infraestrutura**, e todo o trade-off acima se materializa em hardware que você dimensionou. A boa notícia é que a evidência favorece exatamente o desenho on-premise: juiz menor e dedicado, rubrica estruturada, verificação por passo com contexto mínimo e trace nativo como fonte de verdade. Nada disso exige um modelo de fronteira; tudo exige disciplina de arquitetura.

No BaXiJen, essa é a diferença entre um gate de qualidade que é item de contrato (com métrica de concordância, custo por requisição e taxa de bloqueio reportadas) e um verificador decorativo que consome 30% da conta de inferência e ninguém consegue dizer se reduziu erro de verdade. Agentes que auditam agentes são a pilha certa; só não são a pilha barata de desenhar, e o barato que parece barato é o verificador rodando às cegas sobre a representação errada.

## Referências

1. Zheng, L. et al. *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. NeurIPS 2023. Disponível em: https://arxiv.org/abs/2306.05685
2. Mettu, A. *How much you can trust an LLM as a judge*. Análise de concordância com ceiling humano, 2025. Disponível em: https://www.abhaymettu.com/research/judge-reliability/
3. Venkatramani, V.; Shi, H.; Ke, Z.; Xu, A.; He, X.; Zhou, Y.; Yavuz, S.; Wang, H.; Joty, S. *MAS-ProVe: Understanding the Process Verification of Multi-Agent Systems*. arXiv:2602.03053, 2026. Disponível em: https://arxiv.org/abs/2602.03053
4. Disha, D. et al. *Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation*. arXiv:2611.18471, 2026. Disponível em: https://arxiv.org/abs/2611.18471
5. *Judging the Judges: A Systematic Evaluation of Bias Mitigation Strategies in LLM-as-a-Judge Pipelines*. arXiv:2604.23178, 2026. Disponível em: https://arxiv.org/html/2604.23178
6. Panickssery, A.; Bowman, S.; Feng, S. *Self-Preference Bias in LLM-as-a-Judge*. arXiv:2410.21819, 2024. Disponível em: https://arxiv.org/abs/2410.21819
7. *Quantifying and Mitigating Self-Preference Bias of LLM Judges*. arXiv:2604.22891, 2026. Disponível em: https://arxiv.org/abs/2604.22891
8. Gu, J.; Jiang, X. et al. *A survey on LLM-as-a-judge*. The Innovation, 2026. Disponível em: https://www.sciencedirect.com/science/article/pii/S2666675825004564
