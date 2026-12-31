---
title: "Distilação de modelos: como transformar um modelo frontier em um SLM que roda na sua GPU"
description: "Um modelo de 1,5 bilhão de parâmetros destilado do DeepSeek-R1 pontuou 28,9 no AIME 2024, contra 9,3 do GPT-4o e 16,0 do Claude 3.5 Sonnet. A distilação deixou de ser curiosidade acadêmica e virou o caminho mais barato para levar capacidade de raciocínio para dentro da sua infraestrutura. Este post organiza os números de 2024 a 2026: benchmarks dos modelos destilados, comparação com treinamento por RL puro, a conta de dólares por mil requisições, os buracos que os release notes não contam e um playbook de cinco passos para iterar no modelo frontier e servir o SLM na sua GPU."
date: "2026-12-31"
author: "Leonardo Camilo"
authorRole: "CEO & Tech Lead, BaXiJen"
tags: ["distilação", "SLM", "LLM", "agentes de IA", "on-premise", "soberania de dados", "fine-tuning", "custo de inferência", "produção", "Brasil", "BaXiJen", "IABrasileira"]
featured: true
image: "/blog/destilacao-frontier-slm-local-cover.svg"
imageAlt: "Diagrama de um modelo professor grande transferindo conhecimento, por meio de um dataset de 800 mil exemplos, para um modelo estudante pequeno que roda localmente em uma GPU"
---

Um modelo de **1,5 bilhão de parâmetros** pontuou **28,9 no AIME 2024**, uma prova de matemática de nível olímpico. No mesmo benchmark, o **GPT-4o** fez 9,3 e o **Claude 3.5 Sonnet** fez 16,0. Não é um modelo novo de laboratório bilionário: é o DeepSeek-R1-Distill-Qwen-1.5B, um Qwen2.5-Math-1.5B retreinado com as saídas de um modelo maior. O paper que descreve o experimento é de janeiro de 2025, e o resultado continua sendo uma das demonstrações mais desconfortáveis para a narrativa de que qualidade exige tamanho e API paga.

A distilação deixou de ser uma técnica de datalogger de visão computacional de 2015 e virou o mecanismo central da economia de IA de 2026: os modelos pequenos que você roda hoje em uma única GPU na sua sala de servidores devem parte considerável da inteligência ao conhecimento transferido de modelos frontier que ninguém consegue hospedar. Neste post, eu organizo os números, mostro a conta em dólares e aponto os buracos que os release notes não contam.

## A técnica que virou o motor dos SLMs

A formulação moderna vem de Hinton, Vinyals e Dean (2015): treinar um modelo estudante para reproduzir o comportamento de um modelo professor, geralmente aproximando as distribuições de probabilidade que o professor atribui a cada token. A intuição é que o professor carrega informação que a resposta final (o rótulo) descarta: quando ele diz "gato" com 90% e "cachorro" com 9%, a relação entre esses números ensina mais ao estudante do que o rótulo sozinho.

Em LLMs, a survey de Yang et al. (2025) na ACM TIST divide o campo em duas famílias. Na **destilação white-box**, você tem acesso aos logits ou aos estados internos do professor, o que permite transferir a distribuição completa. Na **destilação black-box**, o professor é uma API fechada e o estudante aprende apenas com as saídas textuais, tipicamente em três formas: exemplos gerados, cadeias de raciocínio e instruções seguidas. A grande maioria dos casos práticos de 2025 e 2026 é black-box: você coleta ou gera respostas do professor, monta um dataset e faz um fine-tuning supervisionado no estudante.

O que mudou recentemente é a escala e a formalização. A mesma survey registra que os laboratórios incorporaram a técnica direto no pré-treinamento: o Gemma 3 usa amostragem de logits do professor durante o treino, e o Qwen3 emprega destilação weak-to-strong nos seus estágios finais. Ou seja, a técnica que os SLMs usam em produção não é um truque de nicho: é parte do processo padrão de fabricação dos modelos open-weight mais implantados do mundo.

## O experimento que mudou o jogo

O DeepSeek-R1 (DeepSeek-AI, 2025) fez o experimento mais citado da década em destilação black-box. A receita é simples de descrever e brutal de executar: geraram **800 mil exemplos** com o DeepSeek-R1, sendo 600 mil de raciocínio matemático e de código e 200 mil de tarefas gerais de escrita e pergunta e resposta, e fizeram um SFT em seis modelos-base open-source, de 1,5B a 70B parâmetros. Sem estágio de reinforcement learning nos estudantes, sem arquitetura nova: só SFT com dados de qualidade.

O resultado está na Tabela 5 do paper (DeepSeek-AI, 2025):

| Modelo | AIME 2024 (pass@1) | MATH-500 (pass@1) | GPQA Diamond (pass@1) | LiveCodeBench (pass@1) |
|---|---|---|---|---|
| GPT-4o-0513 | 9.3 | 74.6 | 49.9 | 32.9 |
| Claude-3.5-Sonnet-1022 | 16.0 | 78.3 | 65.0 | 38.9 |
| OpenAI o1-mini | 63.6 | 90.0 | 60.0 | 53.8 |
| R1-Distill-Qwen-1.5B | 28.9 | 83.9 | 33.8 | 16.9 |
| R1-Distill-Qwen-7B | 55.5 | 92.8 | 49.1 | 37.6 |
| R1-Distill-Qwen-14B | 69.7 | 93.9 | 59.1 | 53.1 |
| R1-Distill-Qwen-32B | 72.6 | 94.3 | 62.1 | 57.2 |
| R1-Distill-Llama-70B | 70.0 | 94.5 | 65.2 | 57.5 |

Três leituras importam para quem opera em produção:

**Leitura 1: o gancho de tamanho não é linear, é de queda.** O modelo de 7B já bate o GPT-4o-0513 na maioria das métricas da tabela, e o de 14B supera o QwQ-32B-Preview em todas. O salto de 1,5B para 7B é enorme (28,9 para 55,5 no AIME), o de 14B para 32B é menor (69,7 para 72,6). Para uma instituição que escolhe o tamanho do modelo pelo orçamento de GPU, isso diz que a região de 7B a 14B é onde a destilação entrega o melhor retorno por parâmetro.

**Leitura 2: destilar venceu o RL puro no mesmo orçamento de modelo.** A equipe treinou o Qwen2.5-32B-Base com RL em larga escala, mais de 10 mil passos, sem dados do professor. O resultado (Qwen2.5-32B-Zero) alcançou 47,0 no AIME 2024. O R1-Distill-Qwen-32B, destilado, alcançou 72,6 no mesmo benchmark. A conclusão do paper é explícita: destilar modelos mais fortes em modelos menores produz resultados excelentes, enquanto o RL em larga escala em modelos menores exige poder computacional enorme e pode nem chegar ao desempenho da destilação.

**Leitura 3: para além do professor, só com mais professor.** A segunda conclusão do paper é o contraponto honesto: avançar a fronteira da inteligência ainda exige modelos-base mais poderosos e RL em maior escala. A destilação espalha capacidade existente com eficiência inédita; ela não cria capacidade que o professor não tem.

## A conta em dólares

Os benchmarks convencem o engenheiro; a conta convence o CFO. Três estudos independentes mediram a economia, com resultados consistentes.

Shirgaonkar et al. (2024), da Microsoft, destilaram o Llama-3.1-405B-Instruct em estudantes de 8B e 70B e compararam o custo de inferência por mil amostras (1 mil tokens de entrada, 80 de saída, preços Azure):

| Modelo | Custo por 1k amostras |
|---|---|
| Professor Llama-3.1-405B (prompt vanilla) | $6.74 |
| Professor Llama-3.1-405B (prompt com cadeia de raciocínio) | $8.74 |
| Estudante destilado 70B | $3.03 |
| Estudante destilado 8B | $0.36 |

O estudante de 8B entrega **uma redução de custo de mais de 18 vezes** mantendo precisão comparável ao professor nas tarefas testadas, e o de 70B mais de 2 vezes. O custo de destilação é one-time e ficou fora dessa comparação: o argumento do paper é que ele se paga conforme o volume de inferência cresce.

Park et al. (2024) mediram o outro lado da equação no LlamaDuo, um pipeline de migração de LLM de serviço para modelo local. O fine-tuning QLoRA de um Gemma 7B com 256 mil amostras sintéticas leva cerca de 1 hora em 8 GPUs A100 e custa aproximadamente **US$ 50 por experimento**, com o custo total de todas as iterações de otimização abaixo de US$ 800. Do lado do serviço, 10 milhões de tokens de entrada e 1 milhão de saída por dia no GPT-4o custavam cerca de US$ 65 diários em 2024. No desenho deles, o custo acumulado da API ultrapassa o do modelo local em poucos meses, mesmo considerando o investimento inicial no fine-tuning.

O resultado mais recente e mais cirúrgico vem do "Iterate on an LLM, Serve on an SLM" (Wang, 2026), aceito no NeurIPS 2026. O caso é um agente de agendamento de cuidado domiciliar que decide, para cada dupla cuidadora-turno, uma única decisão binária de segurança. O fluxo proposto: desenvolver o comportamento no espaço de prompt, num modelo frontier, com feedback de tráfego real; depois que o comportamento converge, destilar o **comportamento de produção gravado** (não imitações sintéticas dele) num SLM via SFT. Números do caso:

- Um **Qwen3-8B ajustado com LoRA** em 11,6 mil decisões reais gravadas alcançou **0,913 de concordância** com as decisões registradas, enquanto o próprio professor, reexecutado nos mesmos prompts, concordou consigo mesmo em apenas **72,7%** das vezes. O aluno ficou mais consistente que o professor.
- Quando aluno e professor divergiram, uma agendadora profissional avaliou às cegas: deu razão ao **estudante 48 vezes contra 29**.
- Contra rótulos humanos, o estudante ajustado alcançou 0,888 de acurácia, acima dos 0,866 do professor reexecutado.
- Custo: cerca de **US$ 0,19 a 0,38 por mil decisões** rodando em GPU dedicada com utilização plena, contra US$ 1,9 a 7,7 do professor via API dependendo do cache de prompt. Cerca de **7 vezes mais barato e 2,5 vezes mais rápido** na latência mediana.
- O contraste com o modelo-base sem ajuste é o alerta central: o Qwen3-8B zero-shot produziu **23% de chamadas de ferramenta malformadas** com latência mediana de 14,9 segundos. O SLM só viabiliza o caso depois do fine-tuning.

Uma limitação que o próprio paper declara: o modelo destilado ainda não serve tráfego de produção, todos os números são de replay offline, e o resultado cobre uma subtarefa, um domínio e um professor. O ganho de consistência é forte, mas generalize com parcimônia.

## Os buracos que ninguém te conta

Se a destilação fosse só vitória, este post terminaria na seção anterior. Não é.

**Buraco 1: o ganho é concentrado e às vezes negativo.** Zhao et al. (2025) avaliaram a família DeepSeek em tarefas aplicativas reais e mediram o efeito da destilação com precisão: ganho médio de 1,63% na família Qwen e 2,65% na Llama, com os ganhos concentrados em raciocínio lógico (+9,50% e +19,92% respectivamente) e degradação em compreensão e geração de texto em vários modelos. O mesmo estudo mostra que aprimoramento de raciocínio **pode piorar o desempenho em problemas simples**: o modelo aprende a pensar demais. Se a sua carga de produção é extração estruturada e resumo, destilar de um modelo de raciocínio pode ser tiro no pé.

**Buraco 2: distância demais entre professor e aluno estraga a transferência.** O BRIDGE (Le, Tran e Nguyen, 2025) formalizou o que chamam de capacity-budget trap: para estudantes com menos de 1B de parâmetros, o gap de capacidade de até 1000 vezes impede a transferência direta. A solução deles é um professor assistente intermediário (cerca de 7B) que aprende do teacher com 3 a 5% dos dados e depois amplifica a supervisão para o estudante minúsculo com inferência local gratuita. Resultado: ganhos de 28 a 41% sobre a destilação direta, fechando 12 a 16% da distância para o professor com 10 vezes menos consultas à API. A regra prática: quanto menor o estudante, mais vale intermediar.

**Buraco 3: o teto é o professor.** Nenhum estudante ultrapassa a capacidade do professor em tarefas que excedem o repertório dele. E o professor que você acessa por API pode ser retreinado, deprecado ou ter o comportamento alterado sem aviso, o que transforma seu dataset de destilação num artefato valioso que você não consegue regenerar identicamente. Registre versão, data e parâmetros de geração de cada lote de dados.

**Buraco 4: licença e termos de uso.** Antes de usar saídas de um modelo como dado de treino, verifique a licença do modelo de origem e os termos do provedor da API. Algumas licenças comunitárias e termos comerciais têm cláusulas específicas sobre uso de saídas para treinar modelos concorrentes. Em contexto institucional, essa verificação vai no mesmo lugar da avaliação de LGPD: na due diligence documentada antes do contrato.

## O playbook de cinco passos

O desenho do Wang (2026) é, na prática, um procedimento replicável. A versão institucional que recomendo:

**Passo 1: prototipe o comportamento no frontier.** Use o melhor modelo disponível por API para desenhar o prompt e a estrutura de saída da tarefa estreita, com feedback de tráfego real. Custo alto por requisição, mas volume baixo nessa fase.

**Passo 2: grave produção, não sintetize.** Registre os prompts e as respostas aceitas. O diferencial do método é destilar comportamento que já passou pelo mundo real, não imitações geradas em massa por sintético puro.

**Passo 3: escolha o estudante pelo orçamento de GPU.** A evidência do DeepSeek-R1 indica que a região de 7B a 14B tem o melhor retorno por parâmetro; abaixo disso, considere o professor assistente do BRIDGE. Um 8B ajustado com LoRA roda e treina em GPU única de 24 GB, e a quantização 4 bits adiciona perda média de 1,93% (Zhao et al., 2025) em troca de metade da memória.

**Passo 4: faça SFT com LoRA e meça concordância contra o professor.** O caso de referência usou 11,6 mil exemplos gravados. Meça não só acurácia contra rótulos humanos, mas consistência re executando o professor: se o seu aluno bate a autoconsistência do professor, você já saiu no lucro.

**Passo 5: mantenha um gate de avaliação antes do swap.** Substituir a chamada da API pelo modelo local sem pipeline de eval é trocar um risco conhecido por um desconhecido. O comportamento muda com os dados; o gate precisa rodar a cada atualização do estudante.

## O que isso significa para o Brasil

A distilação é, tecnicamente, o mecanismo mais barato já documentado para converter acesso temporário a inteligência frontier em capacidade permanente instalada. Você paga o professor uma vez, por exemplo, na fase de prototipagem e geração do dataset; a partir daí, a inferência recorrente roda na sua infraestrutura, sem saída de dado e sem fatura de token que escala com o uso.

Para instituições brasileiras que operam sob LGPD e frequentemente sob restrição de conectividade, esse é exatamente o desenho que defendemos na BaXiJen: o conhecimento entra uma vez, o dado sensível nunca sai. A fase de professor exige conectividade e orçamento de API; a fase de operação exige uma GPU e uma equipe que saiba rodar eval. No contexto de orçamento público, onde a fatura recorrente em dólar é o primeiro item cortado na crise fiscal, migrar a conta de opex de token para um ativo que a instituição mantém é uma decisão de soberania tanto quanto de engenharia.

O aviso de higiene fica: destilação não é produto de vantagem automática. O ganho é concentrado em raciocínio, o comportamento precisa de gate de avaliação contínuo, e o dataset de destilação é um ativo que precisa de versionamento e governança como qualquer base de dados institucional. Quem tratar a destilação como receita de bolo vai descobrir o Buraco 1 em produção.

## Próximos passos

Na BaXiJen, o desenho do BXat já separa tarefas estreitas e repetitivas (classificação de intenção, extração de campos, decisão de roteamento) exatamente no perfil que a evidência acima favorece. O plano é aplicar o playbook num caso desses: prototipar no frontier, gravar o comportamento aprovado, ajustar com LoRA o modelo que já validamos em produção na RTX 3090 e medir concordância contra o professor antes do swap. Quando tivermos números próprios em carga brasileira, viram post.

A pergunta que fica para o seu contexto: quantas das suas chamadas de API de IA hoje são uma tarefa estreita e repetitiva que um aluno de 8B poderia ter aprendido?

## Referências

- DeepSeek-AI (Guo, D. et al.). **DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.** arXiv:2501.12948, 2025. Disponível em: https://arxiv.org/abs/2501.12948
- Hinton, G.; Vinyals, O.; Dean, J. **Distilling the Knowledge in a Neural Network.** arXiv:1503.02531, 2015. Disponível em: https://arxiv.org/abs/1503.02531
- Yang, C.; Zhu, Y.; Lu, W.; Wang, Y.; Chen, Q.; Gao, C.; Yan, B.; Chen, Y. **Survey on Knowledge Distillation for Large Language Models: Methods, Evaluation, and Application.** ACM Transactions on Intelligent Systems and Technology, v. 16, n. 6, art. 143, 2025. https://doi.org/10.1145/3699518
- Zhao, K.; Liu, Z.; Lei, X.; Zhao, J.; Long, Z.; Wang, Z.; Wang, N.; An, M.; Meng, Q.; Yang, P.; Hua, M.; Ma, C.; Liu, W.; Wang, K.; Lian, S. **Quantifying the Capability Boundary of DeepSeek Models: An Application-Driven Performance Analysis.** arXiv:2502.11164, 2025. Disponível em: https://arxiv.org/abs/2502.11164
- Shirgaonkar, A.; Pandey, N.; Abay, N. C.; Aktas, T.; Aski, V. **Knowledge Distillation Using Frontier Open-source LLMs: Generalizability and the Role of Synthetic Data.** arXiv:2410.18588, 2024. Disponível em: https://arxiv.org/abs/2410.18588
- Park, C.; Jiang, J.; Wang, F.; Paul, S.; Tang, J. **LlamaDuo: LLMOps Pipeline for Seamless Migration from Service LLMs to Small-Scale Local LLMs.** arXiv:2408.13467, 2024. Disponível em: https://arxiv.org/abs/2408.13467
- Wang, K. **Iterate on an LLM, Serve on an SLM.** arXiv:2610.14576, 2026 (aceito no NeurIPS 2026, workshop AABA4ET). Disponível em: https://arxiv.org/abs/2610.14576
- Le, X.; Tran, M.; Nguyen, S. **BRIDGE: Budget-aware Reasoning via Intermediate Distillation with Guided Examples.** arXiv:2512.20403, 2025. Disponível em: https://arxiv.org/abs/2512.20403
