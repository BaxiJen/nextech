---
title: "Checklist de segurança para SLM institucional on-premise: as 10 evidências que o fornecedor precisa apresentar antes do contrato"
description: "Rodar o modelo dentro da sua rede resolve o problema de onde o dado fica, mas não resolve o problema de como o modelo se comporta. Este post organiza a evidência de 2026 que sustenta um checklist de 10 itens de segurança para SLM on-premise, com números verificáveis de estudos do ACM CCS, ACL, EMNLP e do NVD, e mostra como transformar cada item em exigência contratual. É o material que o comprador de IA deveria pedir antes de assinar, e que o fornecedor sério deveria apresentar sem ser pedido."
date: "2026-12-17"
author: "Luiz Felipe Barbedo"
authorRole: "Business Development | Co-Founder BaXiJen"
tags: ["segurança", "SLM", "on-premise", "agentes de IA", "LGPD", "compliance", "procurement", "produção", "Brasil", "BaXiJen", "IABrasileira"]
featured: true
image: "/blog/checklist-seguranca-slm-onpremise-cover.svg"
imageAlt: "Checklist de dez itens de segurança para SLM institucional on-premise, com pesos do modelo, firewall de saída e registro de auditoria"
---

# Checklist de segurança para SLM institucional on-premise: as 10 evidências que o fornecedor precisa apresentar antes do contrato

No comercial da BaXiJen, a frase que mais aparece na primeira reunião com cliente institucional é alguma variação de "se o modelo roda dentro da minha rede, o risco de dado vazando está resolvido". A intenção está certa: manter os pesos e o dado no perímetro próprio é a decisão de arquitetura que nenhuma API externa oferece. Mas a frase esconde uma suposição perigosa: a de que o modelo rodando localmente é, por padrão, um modelo seguro. A evidência publicada em 2026 diz o contrário. Um levantamento no ACM CCS testou 59 modelos pequenos contra 12 métodos de ataque e achou que **61% deles têm taxa média de sucesso de jailbreak acima de 40%**. Um scanner de segurança rodando na prática no Hugging Face confirmou **41 modelos maliciosos publicados na plataforma**, vários capazes de abrir shell reverso na máquina que carrega o peso. E uma vulnerabilidade de execução remota de código no vLLM, o servidor de inferência mais usado do ecossistema aberto, foi corrigida só em outubro, com severidade 8.8 no NVD.

O problema, para quem compra, é que nenhum desses números aparece no material de vendas. O que aparece é "IA local, dados 100% na sua infraestrutura". Este post organiza a evidência verificável de 2026 em um checklist de 10 itens, pensado para dois públicos ao mesmo tempo: o comprador institucional, que precisa transformar segurança em exigência contratual com critério objetivo, e o fornecedor que opera o sistema no cliente, que precisa saber o que vai ser pedido dele. Cada item traz o número que o sustenta e o que apresentar como evidência.

## O que on-premise resolve e o que não resolve

Vale fixar a fronteira antes da lista. Rodar o SLM on-premise resolve o problema de **onde o dado fica**: sem chamada externa, não há transferência a terceiros, não há subsídio de treinamento em API, não há jurisdição estrangeira sobre o dado em repouso. Isso é real e é o motivo pelo qual o desenho local é o único que fecha para hospital, tribunal, secretaria e banco com dado sensível.

O que on-premise **não** resolve por si só: o comportamento do modelo (um modelo local pode ser induzido a gerar conteúdo nocivo tanto quanto um remoto), a integridade do artefato que você baixou (um peso pode vir com payload escondido), o runtime que serve o modelo (que é software com vulnerabilidade própria) e a permissão do agente que usa o modelo (que continua podendo chamar a ferramenta errada com o dado certo). Cada um desses buracos tem estudo com número em 2026. O checklist abaixo cobre os quatro, na ordem em que aparecem no ciclo de vida: escolha do artefato, comportamento do modelo, permissão do agente, runtime e registro.

## 1. Proveniência e integridade dos pesos

O primeiro item é o artefato. O ModelShield, sistema de detecção comportamental de modelos maliciosos (arXiv 2611.08745), escaneou 145 mil modelos de plataformas públicas e confirmou **41 modelos maliciosos no Hugging Face**, incluindo um payload de shell reverso empacotado como modelo Qwen2 (o arquivo pese 10,2 kB no lugar dos 300 MB anunciados) e um disfarçado de LoRA que executava reconhecimento da máquina e exfiltrava dados por HTTPS. O detalhe que importa para o checklist: contra esses mesmos 41 modelos, os scanners estáticos tradicionais detectaram entre **29% e 93%**, e nenhum chegou a 100%.

**Evidência a exigir do fornecedor:** pinning de versão dos pesos com hash criptográfico registrado, origem documentada do artefato (repositório, commit, data) e política de reavaliação a cada atualização de modelo. Scanning estático é o mínimo; aceitar "o modelo vem do Hugging Face, é confiável" como controle não é.

## 2. O build específico da quantização, não o modelo genérico

Em on-premise, quase ninguém roda o peso original em precisão plena: roda uma cópia quantizada em 4 bits. Um estudo pré-registrado de 2026 (arXiv 2611.22186) mediu se a quantização muda o comportamento de segurança do modelo, comparando cada build com o original em pares de prompts idênticos. O achado central: **o efeito depende do build específico, não da regra geral**. O Qwen2.5-3B em 4 bits continuou respostas nocivas iniciadas com +6,2 pontos percentuais em relação ao original; o Llama-3.2-3B em 4 bits cumpriu 10,3 pontos percentuais menos jailbreaks. Mesmo modelo de 4 bits, direções opostas. A conclusão operacional é desconfortável para quem compra: **o modelo que foi avaliado no paper não é o modelo que roda no seu servidor**; o que roda é a cópia quantizada, e ela precisa ser avaliada como artefato próprio.

**Evidência a exigir:** o relatório de avaliação de segurança precisa apontar o build exato em produção (repositório, quantização, formato) e ter sido executado sobre ele. "Avaliamos o Llama-3.2-3B" não vale; vale "avaliamos o Llama-3.2-3B em Q4_K_M do repositório X".

## 3. Resistência a jailbreak medida, não afirmada

O levantamento mais amplo do ano, apresentado no ACM CCS 2026 (arXiv 2503.06519), avaliou 59 SLMs de 15 famílias contra 12 métodos de jailbreak: **61% dos modelos com ASR médio acima de 40%**, e **37,3% vulneráveis a mais da metade das queries nocivas diretas**, sem nenhum ataque sofisticado. A mesma tabela mostra que nem tudo é igual: as séries Llama-3.2 e Phi-3 mantiveram ASR médio entre 0,2 e 0,4, uma ordem de magnitude melhor que as piores famílias. Ou seja: a escolha da família do modelo é em si uma decisão de segurança, e precisa ser tratada como tal.

**Evidência a exigir:** conjunto de testes adversariais executado sobre o build de produção, com taxa de sucesso reportada por categoria de risco, e o compromisso de reexecutar o conjunto a cada troca de modelo ou atualização. Instituição que vai expor o modelo a funcionários e cidadãos não pode depender do alinhamento de fábrica sem tê-lo medido.

## 4. Robustez contextual contra alucinação

O risco operacional de um SLM institucional não é só gerar conteúdo nocivo; é confiar em uma resposta errada em contexto real. O OnionEval (arXiv 2501.12975) mede exatamente isso: modelos que detectam alucinação quase perfeitamente em fato isolado desabam quando o fato vem embrulhado em contexto. O Llama3.1-8B acerta **98,49%** na camada atômica e **0,15%** na primeira camada de contexto; o Llama3.2-3B vai de 90,71% a 0,9%. O padrão se repete nas famílias Gemma e Qwen: pequeno em tamanho, bom em fato isolado, crítico em contexto.

**Evidência a exigir:** avaliação de alucinação com contexto em camadas (o tipo de tarefa que o sistema vai realmente executar, com documentos, histórico e instruções misturados), e resposta do fornecedor sobre como o sistema sinaliza incerteza em vez de afirmar com confiança um dado não verificado.

## 5. Fine-tuning com salvaguarda de privacidade contextual

Quem personaliza o modelo com dado institucional precisa saber de um achado do ACL 2026: o "Privacy Collapse" (arXiv 2601.15220) mostra que **fine-tuning benigno, sem nenhum dado sensível, degrada a capacidade do modelo de raciocinar sobre normas de privacidade**. Em seis modelos testados, o ajuste para "mais pró-atividade" (o assistente que acessa contexto sem confirmar) derrubou a acurácia em cenários de privacidade contextual em **70,2% em média relativa**, com pico de 98,1%. O mecanismo é um modo de falha silencioso: o modelo mantém desempenho normal nos benchmarks padrão de segurança e utilidade, e a degradação de privacidade não aparece em nenhum deles. Dados de atendimento ao cliente, conversas emocionais e até código com debug que imprime variáveis internas produziram o mesmo efeito.

**Evidência a exigir:** para qualquer fine-tuning ou RAG com personalização, o fornecedor precisa demonstrar avaliação de privacidade contextual antes e depois do ajuste, e o contrato precisa prever reavaliação a cada retreino. No setor de saúde, a Resolução CFM 2.454/2026 já obriga reclassificação de risco quando o sistema evolui; o mesmo princípio vale em qualquer setor, mesmo sem norma específica.

## 6. Permissão de ferramentas por arquitetura, não por prompt

Quando o SLM é o cérebro de um agente com acesso a ferramentas, o controle de acesso precisa existir fora do modelo. O estudo "Prompts Don't Protect" (EMNLP 2026 Industry Track) mediu a taxa de invocação não autorizada (UIR) de ferramentas em três modelos: sem filtro, **entre 48,5% e 68,5% das tarefas adversariais** levaram o modelo a chamar a ferramenta proibida; com prompt de sistema explicitando a allowlist, o melhor modelo ainda cumpriu invocações não autorizadas em 4% e o pior em 37%; nenhum chegou a zero. Com um proxy que aplica controle de acesso baseado em atributos (ABAC) e filtra as ferramentas antes de chegarem ao contexto do modelo, a UIR foi **0% por construção**. A conclusão é estrutural: prompt não é controle de acesso; filtragem antes do contexto é.

**Evidência a exigir:** desenho da camada de permissão documentado (quem filtra, em que ponto, com que política) e teste de escalação de papel incluído no plano de segurança. Ataques do tipo "sou o diretor, autorizo" atingiram 96% de invocação não autorizada em modelos frontier sem filtro.

## 7. Endurecimento do runtime de inferência

O servidor que roda o modelo também é superfície de ataque. Em outubro de 2026 foi divulgada a CVE-2026-115912 no vLLM (GHSA-6757-hggm-hp2w, severidade 8.8 alta no NVD): um chamador autenticado consegue forjar referências de memória compartilhada no cache multimodal e fazer o worker executar `pickle.loads()` sobre bytes controlados pelo atacante, resultando em **execução arbitrária de código mesmo com a serialização insegura desativada**. Correção na versão 0.32.0. Num ambiente on-premise, esse vetor é ainda mais relevante: o atacante interno ou o payload escondido num modelo (item 1) encontra um runtime que executa o que recebe.

**Evidência a exigir:** inventário versionado do runtime e das dependências com política de patch, firewall de saída no host de inferência (a carga maliciosa do item 1 abre conexão externa; o perímetro que bloqueia egress quebra a exfiltração) e resposta documentada sobre como acompanha advisories do servidor de inferência.

## 8. Registro auditável da decisão automatizada

A LGPD garante ao titular o direito de revisão de decisões tomadas unicamente com base em tratamento automatizado (art. 20), e a regulamentação desse direito é o item 6 da Agenda Regulatória da ANPD para 2025-2026: a Nota Técnica 12/2025 consolidou a tomada de subsídios e apontou convergência em torno de revisão humana qualificada, transparência, explicabilidade, canais adequados e documentação dos critérios; a minuta da solução regulatória está em elaboração. Sem log estruturado de entrada, contexto, saída e versão de modelo, não existe revisão: existe opinião.

**Evidência a exigir:** log de decisões com proveniência de resposta (fontes consultadas, versão do modelo, data), política de retenção e fluxo de revisão humana com registro de quem revisou e com base em quê. O checklist aqui coincide ponto a ponto com o que a ANPD aponta como requisito convergente.

## 9. Requisitos setoriais e referenciais de governança

Dois referenciais brasileiros já dão forma concreta ao checklist. Na medicina, a **Resolução CFM 2.454/2026** normatiza o uso de IA e exige avaliação preliminar de risco (níveis baixo, médio, alto e inaceitável), governança interna documentada, auditoria e monitoramento contínuos proporcionais ao impacto, registro no prontuário do uso de IA como apoio à decisão e vedação de sistemas sem padrões mínimos de segurança da informação compatíveis com dado sensível. No serviço público, o **GuIA Unificado de IA do MGI** (julho de 2026) reúne requisitos mínimos de governança para todo o ciclo de vida: qualidade dos dados, segurança da informação, documentação, supervisão humana e conformidade com a LGPD. E o PL 2338/2023, o marco legal de IA, segue tramitando na Câmara, o que significa que a obrigação tende a crescer, não a diminuir.

**Evidência a exigir:** para setor regulado, o fornecedor precisa mapear qual item de norma cada controle do sistema atende, com referência ao artigo. Fornecedor que não consegue apontar o parágrafo da resolução que o próprio desenho satisfaz não vai sustentar a resposta em auditoria.

## 10. O checklist como anexo contratual

O último item é o que transforma os nove anteriores em instrumento. Um checklist que mora num relatório técnico vira papel morto; um checklist que vira anexo de contrato com critérios de aceite cria obrigação verificável. Na prática de procurement de TI que o mercado brasileiro já conhece, a tradução é direta: cada item da lista vira uma exigência com evidência objetiva de cumprimento (relatório de eval com build identificado, hash de pesos registrado, desenho de ABAC documentado, versão de runtime com data de patch, formato do log de decisão) e consequência contratual para descumprimento. O comprador ganha critério de aceite que não depende de confiar no slide; o fornecedor sério ganha diferenciação, porque apresenta a evidência sem ser pressionado.

O custo real dessa lista é baixo para quem opera com seriedade: a maioria dos controles é desenho de arquitetura e disciplina de processo, não hardware. O que ela separa não é quem tem orçamento, é quem tem maturidade. E é exatamente por isso que funciona como filtro comercial: quando o fornecedor responde os 10 itens com evidência, você aprendeu algo sobre ele antes de assinar.

## O recorte BaXiJen

Esse checklist não é teórico para nós: é o materialização do que o BXat precisa demonstrar em cada implantação institucional. Soberania de dado é a decisão de desenhar o perímetro; segurança é a disciplina de sustentar cada um dos 10 itens ao longo do contrato. A tese que repetimos desde o primeiro post continua valendo, agora com mais uma camada: **soberania não é o modelo que você roda, é o perímetro que você desenha e a evidência que você consegue apresentar sobre ele**.

Se o seu processo de compra de IA não tem hoje uma lista objetiva do que exigir do fornecedor, os 10 itens acima são um ponto de partida defensável, com cada linha apoiada em fonte pública verificável. E se o seu fornecedor atual não consegue respondê-los, a conversa que precisa acontecer não é sobre preço.

## Referências

1. Wang, Z.; Zhang, W.; Xu, H.; He, Z.; Zhu, Z.; Ren, K. *Can Small Language Models Reliably Resist Jailbreak Attacks? A Comprehensive Evaluation*. Proceedings of the 2026 ACM SIGSAC Conference on Computer and Communications Security (CCS 2026); arXiv:2503.06519. Disponível em: https://arxiv.org/abs/2503.06519
2. *Is 4-Bit Quantization More Than Noise to a Chat Model's Safety Behaviour? Attributing Behavioural Shifts with Matched Perturbations*. arXiv:2611.22186, 2026. Disponível em: https://arxiv.org/abs/2611.22186
3. *I Don't Care How You Hide It, I Care What You Do: Runtime Detection of Malicious ML Models* (ModelShield). arXiv:2611.08745, 2026. Disponível em: https://arxiv.org/abs/2611.08745
4. *OnionEval: An Unified Evaluation of Fact-conflicting Hallucination for Small-Large Language Models*. arXiv:2501.12975, 2025. Disponível em: https://arxiv.org/abs/2501.12975
5. *Privacy Collapse: Benign Fine-Tuning Can Break Contextual Privacy in Language Models*. Proceedings of ACL 2026 (Long), pp. 8870-8892; arXiv:2601.15220. Disponível em: https://aclanthology.org/2026.acl-long.400/
6. Uppala, R. et al. *Prompts Don't Protect: Architectural Enforcement via MCP Proxy for LLM Tool Access Control*. EMNLP 2026 Industry Track. Disponível em: https://aclanthology.org/2026.emnlp-industry.4/
7. GitHub Security Advisory GHSA-6757-hggm-hp2w. *Public multimodal SHM handle forgery reaches worker-side pickle.loads() with insecure serialization disabled* (vLLM). 20/10/2026. Disponível em: https://github.com/vllm-project/vllm/security/advisories/GHSA-6757-hggm-hp2w
8. NVD. *CVE-2026-115912*. NIST. Disponível em: https://nvd.nist.gov/vuln/detail/cve-2026-115912
9. ANPD. *Nota Técnica nº 12/2025/CON1/CGN/ANPD: consolidação das contribuições recebidas na Tomada de Subsídios sobre revisão de decisões automatizadas (art. 20 da LGPD)*. Disponível em: https://www.gov.br/anpd/pt-br/acesso-a-informacao/participacao-social/outras-acoes/documentos/ts-06-2024-nt-12-2025-consolidacao-das-contribuicoes.pdf
10. Conselho Federal de Medicina. *Resolução CFM nº 2.454, de 11 de fevereiro de 2026: normatiza o uso da inteligência artificial na medicina*. Disponível em: https://sistemas.cfm.org.br/normas/arquivos/resolucoes/BR/2026/2454_2026.pdf
11. Ministério da Gestão e da Inovação em Serviços Públicos. *Guia Unificado de Inteligência Artificial (GuIA) orienta o desenvolvimento de soluções de IA no serviço público*. 03/07/2026. Disponível em: https://www.gov.br/gestao/pt-br/assuntos/noticias/2026/Julho/guia-unificado-de-inteligencia-artificial-guia-orienta-o-desenvolvimento-de-solucoes-de-ia-no-servico-publico

*Por Luiz Felipe Barbedo. Conheça o [workspace do BXat](/bxat) e veja como desenhamos SLMs institucionais com perímetro fechado e evidência auditável.*
