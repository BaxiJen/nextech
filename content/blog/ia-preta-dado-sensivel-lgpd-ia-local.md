---
title: "IA Preta: quando o dado racial vira dado sensível e por que a IA local é o único desenho que fecha"
description: "O Censo 2022 conta 55,5% de pretos e pardos, a LGPD classifica origem racial como dado sensível e o mundo já viu o que acontece quando o dado racial encontra algoritmo sem governança: o oxímetro que superestima oxigênio em pele escura e a fórmula do eGFR que inflava função renal em pacientes negros. Este post destrincha por que políticas públicas racialmente recortadas exigem um desenho técnico específico, com dado sensível tratado em infraestrutura local, auditoria de viés documentada e revisão humana, e por que esse desenho não é preferência ideológica: é exigência da própria lei."
date: "2026-11-19"
author: "Leonardo Camilo"
authorRole: "CEO & Tech Lead, BaXiJen"
tags: ["IA Preta", "dados sensíveis", "LGPD", "origem racial", "viés algorítmico", "políticas públicas", "equidade racial", "IA local", "on-premise", "soberania de dados", "ANPD", "avaliação de impacto", "BaXiJen", "IABrasileira"]
featured: true
cta: "workspace-bxat"
ctaOrigem: "blog-ia-preta-49"
image: "/blog/ia-preta-dado-sensivel-lgpd-cover.svg"
imageAlt: "IA Preta: 55,5% da população é preta ou parda segundo o Censo 2022, origem racial é dado sensível pela LGPD e o desenho técnico precisa de IA local com auditoria de viés"
---

Todo debate público sobre uso de dado racial em inteligência artificial começa no lugar errado: na ideologia. Ele deveria começar em três fatos. O primeiro é demográfico: o Censo 2022 do IBGE contou 92,1 milhões de pessoas pardas (45,3% da população) e 20,7 milhões de pretas (10,2%), somando 55,5% do país. Pela primeira vez desde 1991, a maioria do Brasil se declara preta ou parda. O segundo é jurídico: a LGPD classifica origem racial ou étnica como **dado pessoal sensível** (art. 5º, II), com regras de tratamento mais restritas que as de dado comum. O terceiro é histórico, e é o que o debate costuma ignorar: o mundo já documentou, com dados, o que acontece quando o dado racial encontra algoritmo sem governança. Não é hipótese, é registro.

Este post é sobre o desenho técnico que esses três fatos exigem. Não sobre se o Estado deve medir raça para corrigir desigualdade: essa é uma decisão política, tomada pelo legislador há décadas em ações afirmativas e no SUS, e não é o meu escopo de engenheiro. É sobre **como** tratar esse dado quando ele precisa ser tratado. Aí a LGPD, a literatura de viés algorítmico e a própria história da medicina baseada em dados dizem bastante, e quase nada disso é examinado no debate público brasileiro.

## O dado que a lei chama de sensível

A LGPD (Lei 13.709/2018) não trata dado racial como dado comum. O art. 5º, II, define como dados pessoais sensíveis aqueles "relativos à origem racial ou étnica, convicção religiosa, opinião política, filiação a sindicato ou a organização de caráter religioso, filosófico ou político, dados referentes à saúde ou à vida sexual, dados genéticos ou biométricos, quando vinculados a uma pessoa natural". A razão, explicada pela própria ANPD em suas orientações oficiais, é que esses dados tocam os aspectos mais íntimos da personalidade e, vazados ou mal usados, permitem discriminação.

A diferença prática está nas bases legais. Para dado comum, o art. 7º oferece dez hipóteses de tratamento, incluindo o elástico **legítimo interesse**. Para dado sensível, o art. 11 corta justamente essa saída: o legítimo interesse não vale, salvo proteção da vida ou uso não discriminatório com acesso público. O tratamento exige consentimento específico e destacado, obrigação legal ou regulatória, ou execução de políticas públicas previstas em lei ou em contratos. E mais duas travas institucionais se aplicam: o art. 26 limita o compartilhamento de dados do poder público com entidades privadas às hipóteses da lei, e o art. 38 permite à ANPD exigir o **Relatório de Impacto à Proteção de Dados** (RIPD) quando o tratamento puder gerar riscos aos direitos dos titulares, caso clássico de dado sensível em larga escala.

A consequência arquitetural é direta: uma base com o campo cor/raça de cidadãos é uma base de dados sensíveis em sentido legal pleno. Tudo o que toca essa base herda a classificação. A base legal precisa estar documentada antes do primeiro registro. O pipeline que a processa está no escopo do RIPD. A transferência internacional (art. 33) precisa de hipótese própria. E qualquer modelo de IA treinado ou que infira sobre esses dados trata dado sensível, com tudo o que isso implica.

## O oxímetro e o rim: dois casos documentados

Quem acha que "viés algorítmico em saúde" é paranoia de academia precisa conhecer dois registros. Eles são importantes aqui por um motivo específico: mostram que o problema não é usar dado racial em algoritmo. O problema é usar **mal**, sem governança, e aí o dado ausente ou mal calibrado também causa dano.

O primeiro caso é o **oxímetro de pulso**. Equipamento básico de qualquer pronto-socorro, estima a saturação de oxigênio no sangue pela absorção de luz pela pele. Foi calibrado majoritariamente em populações de pele clara. O estudo de Sjoding et al. no NEJM (2020) mediu a consequência com 48.097 pares de medições em duas grandes coortes: entre pacientes com leitura de 92% a 96% no oxímetro, 11,7% dos pacientes negros tinham saturação arterial real abaixo de 88% (a chamada **hipoxemia oculta**), contra 3,6% dos brancos. Três vezes mais erro invisível na mesma tela do aparelho. Uma revisão sistemática de 42 estudos consolidou o padrão: oxímetros superestimam a saturação em tons de pele mais escuros, justamente nas faixas baixas, onde a decisão clínica é mais sensível. A reação regulatória veio: em janeiro de 2025, a FDA publicou diretriz exigindo estudos clínicos com grupos diversamente pigmentados.

Em 2026, o círculo se fechou no PNAS. Um estudo com 3,5 milhões de atendimentos de emergência do Veterans Health Administration (2014 a 2018) acompanhou o que os médicos faziam com a leitura na mão: pacientes negros com a **mesma** leitura de oximetria recebiam menos cuidado que pacientes brancos. Com leitura de 89% ou menos, cerca de 6 pontos percentuais (20%) menos gasometria arterial e 4 pontos (7%) menos oxigênio suplementar. E o detalhe cruel: como o aparelho superestima a saturação na pele escura, o paciente negro tinha, na realidade fisiológica, **mais** indicação clínica de cuidado, não menos. O viés do sensor se propagou e ampliou na decisão a jusante. O título do próprio paper é uma lição de engenharia: o comportamento do clínico quando o tom de pele afeta o resultado do teste.

O segundo caso é o **eGFR**, a fórmula que estima função renal a partir da creatinina e decide encaminhamento, diálise e fila de transplante. A equação de referência incluía um multiplicador racial que inflava a função renal estimada de pacientes negros em até 21%. Consequência prática: diagnóstico tardio de doença renal crônica e menos elegibilidade a transplante, porque a fila exige eGFR abaixo de um limiar que o multiplicador empurrava para cima. A National Kidney Foundation e a American Society of Nephrology removeram a correção racial da equação em 2021. A análise da KFF de novembro de 2026 documenta o efeito da correção: pacientes negros foram reclassificados para doença mais grave, com diagnóstico e encaminhamento mais precoces, e o sistema de transplantes mandou recalcular retroativamente o eGFR de pacientes negros já na fila.

Dois casos, duas lições que se aplicam a qualquer sistema de IA que toque dado sensível:

| Caso | O que deu errado | A lição de desenho |
|---|---|---|
| Oxímetro | Sensor calibrado em amostra não representativa; erro invisível no ponto de decisão | Dataset de calibração tem que representar a população que vai usar o sistema, ou o erro fica embutido no hardware |
| eGFR | Variável racial entrando como proxy fisiológico sem mecanismo causal | Corrigir desigualdade exige medir raça onde ela importa, não injetá-la como multiplicador onde o mecanismo é outro |

O oxímetro falhou por **ausência** de dado representativo na calibração. O eGFR falhou pelo uso **acrítico** de dado racial como variável. Esses são exatamente os dois modos de falha de um sistema de IA que trata dado de raça/cor: calibrar na população errada ou usar a variável no lugar errado. Nenhum dos dois se resolve com menos dado. Se resolvem com governança de dado.

## O Brasil já coleta esse dado, em escala

Aqui está o ponto que surpreende quem discute o assunto de longe: o Estado brasileiro já coleta cor/raça em massa, por lei, há anos. A **Política Nacional de Saúde Integral da População Negra** (PNSIPN, Portaria GM/MS 992/2009) estabeleceu o compromisso; a **Portaria MS 344/2017** tornou obrigatório o preenchimento do quesito raça/cor nos formulários dos sistemas de informação em saúde do SUS, pelo critério de autodeclaração do usuário, com as cinco categorias do IBGE. O Ministério da Saúde mapeou 44 sistemas do SUS em diagnóstico publicado em dezembro de 2024 para padronizar o campo.

A qualidade do preenchimento, porém, é heterogênea. A Nota Técnica 30 do IEPS analisou os quatro principais sistemas do DataSUS: SINASC (nascidos vivos) e SIM (mortalidade) têm completude alta; SIH (hospitalares) e SIA (ambulatoriais) evoluíram, mas com lacunas bem maiores, e o IEPS registra que atendimentos em estabelecimentos municipais têm maior probabilidade de campo raça/cor incompleto. Ou seja: o dado sensível já existe, já é coletado por obrigação legal, e a fronteira real não é coletar ou não coletar. É **qualificar o uso**, e é aí que entra a IA.

É essa a definição operacional de IA Preta com que trabalhamos: usar IA para transformar um dado sensível que o Estado já coleta por lei em informação acionável para política pública de equidade, com o desenho técnico que a sensibilidade exige. Nada de espetáculo, nada de painel ideológico: engenharia de dado sensível aplicada a um problema que o SUS já reconheceu como prioritário desde 2009.

## O que acontece quando esse dado encontra um LLM

Um sistema de IA que usa dado de raça/cor tem um ciclo de vida: coleta, armazenamento, treinamento ou contexto, inferência, decisão. Cada etapa tem um modo de falha próprio, e todos já foram observados.

**Na coleta e no armazenamento**, o risco é o vazamento clássico de dado sensível, agravado pelo perfil do dado: uma base com cor/raça cruzada com saúde é um alvo de discriminação se vaza. As regras do art. 46 da LGPD (segurança) e do art. 26 (compartilhamento com privado) se aplicam integralmente.

**No treinamento**, o risco é o que a ANPD já enfrentou na prática: em julho de 2024, a agência **suspendeu** o uso dos dados pessoais de brasileiros pela Meta para treinar seus modelos de IA, exigindo base legal adequada, e a empresa passou a pedir consentimento específico. Para dado sensível, o padrão é mais alto ainda: treinar modelo com dado sensível de terceiros sem hipótese legal é a infração mais grave do rol do art. 52.

**Na inferência**, o risco é a extração involuntária: o modelo pode decorar e regurgitar registros de treino, ou vazar informação sensível no meio de uma resposta. A pesquisa de 2026 sobre pipelines de PII em dispositivos mostra que até sistemas locais precisam de sanitização no ponto de entrada, e a revisão sistemática de SLMs da Wiley registra que nenhum dos estudos de deploy reportava garantias formais de privacidade diferencial: as garantias são **arquiteturais**, de onde o dado fica, não matemáticas.

**Na decisão**, o risco é o art. 20 da LGPD: decisões tomadas unicamente com base em tratamento automatizado que afetem interesses do titular garantem direito de revisão. E o projeto de Marco Legal da IA (PL 2338/2023, aprovado no Senado em dezembro de 2024 e em discussão na Câmara desde março de 2025, ainda sem relatório votado na comissão especial) eleva o padrão para uso público: o texto do Senado **proíbe** pontuação social universal de pessoas pelo poder público (art. 13), lista usos de alto risco com avaliação de impacto algorítmico obrigatória (arts. 14 e 25) e garante explicação, contestação e revisão humana aos afetados (art. 6º). Um sistema público que ranqueia cidadãos por raça sem auditoria documentada é, no desenho do PL, um sistema de alto risco sujeito à avaliação mais pesada, quando não um uso proibido.

O detalhe que quase ninguém nota: o PL 2338 não proíbe o uso de dado sensível pelo poder público. Ele proíbe o **abuso** e exige governança para o uso legítimo. A Lei de Alimentos não acabou com a cozinha; estabeleceu o fichário. A direção regulatória brasileira, alinhada com o EU AI Act, é clara: usar IA com dado sensível em política pública é possível, caro em termos de governança, e inexistente sem ela.

## Por que IA local é o único desenho que fecha

Agora o argumento central deste post. Para dado racial em escala pública, o desenho de processamento tem duas famílias: API externa (nuvem de terceiros, tipicamente fora do país) ou **IA local** (inferência em infraestrutura controlada pela instituição, on-premise ou nuvem privada nacional). Para dado comum, as duas famílias podem ser equivalentes com contratos. Para dado sensível racial em política pública, não são. Vejamos por quê, exigência por exigência.

A primeira é a **base legal e a transferência internacional**. Chamar uma API de modelo fora do Brasil com texto contendo cor/raça de cidadãos é transferência internacional (art. 33) de dado sensível: exige cláusulas-padrão da ANPD ou outra garantia, e a Resolução CD/ANPD 32/2026, que reconheceu a União Europeia como jurisdição adequada, não cobre os provedores americanos que dominam o mercado. A infraestrutura local elimina a transferência do desenho: o dado não sai do perímetro, e a hipótese legal do art. 33 simplesmente não é necessária.

A segunda é o **art. 26**: transferência de dados do poder público para entidade privada só nas hipóteses da lei. Um modelo em API externa é, na prática, o compartilhamento mais amplo possível, para o fornecedor com menos controle. No desenho local, o tratamento fica dentro da estrutura pública ou de seu contratado operando sob controle integral, com o registro de operações (art. 37) sob auditoria interna.

A terceira é a **inferência e o RIPD**. O relatório do art. 38 precisa mapear fluxo, risco e mitigação. Num pipeline local, o fluxo é auditável ponta a ponta: prompt, contexto, log de acesso, retenção. Num pipeline de API, o meio de campo é caixa-preta: a política de retenção do provedor, o uso para treino, o acesso de suporte. A revisão da Wiley de 2026 sobre SLMs resume a evidência: deploys locais de modelos pequenos em saúde e jurídico atingiram os escores de privacidade mais altos justamente porque o dado não atravessa fronteira de confiança, enquanto os deploys de LLM em nuvem pontuam na faixa 4 a 6 de 10 no mesmo instrumento. E ressalva honesta: a vantagem é **arquitetural**, não formal; ambiente físico mal protegido devolve o risco pela janela.

A quarta é a **art. 20 e a revisão humana**. Para política pública racial, a decisão assistida por IA precisa de log que sustente explicação e revisão. O desenho local permite log completo do pipeline com granularidade de prompt; o desenho de API não garante acesso ao estado interno do modelo nem ao histórico de versões com o mesmo rigor.

A quinta é a **soberania do ciclo de vida**. A correção do eGFR demorou 22 anos para acontecer (1999 a 2021) porque a equação estava incrustada em sistemas e relatórios de laboratório. Um modelo de API muda de versão do lado do provedor, fora da janela de mudança do órgão, e o viés que você auditou pode não ser o do modelo em produção. No desenho local, o pinning de versão, o rollback e a reprodutibilidade são do órgão: você audita o que roda.

| Exigência | API externa | IA local |
|---|---|---|
| Base legal do tratamento (art. 11) | Necessária + contrato DPA com terceiro | Necessária, interna |
| Transferência internacional (art. 33) | Exige cláusula-padrão ANPD ou hipótese específica | Eliminada do desenho |
| Compartilhamento público-privado (art. 26) | Elo mais fraco da cadeia | Controle institucional |
| RIPD auditável (art. 38) | Caixa-preta no meio de campo | Fluxo ponta a ponta |
| Revisão e log (art. 20) | Depende da política do provedor | Log nativo do pipeline |
| Auditoria de viés versionada | Modelo muda fora da sua janela | Pinning e rollback próprios |

Somando: para dado sensível racial em uso público, o desenho local não é preferência de arquiteto, é o que faz a pilha de exigências legais caber num sistema operável. É possível montar o desenho de API externa com cláusulas-padrão, DPA, DPIA e auditoria contratual. Mas a essa altura, cada camada contratual está pagando para recriar, em papel, a propriedade que a infraestrutura local entrega por construção: **o dado não sai**.

## O que a IA Preta exige de produto, na prática

Transformando o argumento em checklist de desenho. Um sistema de IA que trate dado racial sensível em contexto institucional precisa, no mínimo, de:

1. **Inferência local**: modelo rodando em infraestrutura controlada pela instituição, com dado sensível nunca atravessando perímetro. Com SLMs de 1B a 8B parâmetros quantizados, isso cabe em servidor de rack padrão ou estação com GPU de consumo, como documentamos em teste anterior nesta casa.
2. **Auditoria de viés documentada**: métricas de desempenho do sistema segmentadas por cor/raça (o equivalente da exigência da FDA de 150 participantes diversamente pigmentados na calibração do oxímetro, aplicada a software), com limiar de disparidade e revisão de recusa.
3. **Registro de modelo**: versão pinada, dataset de treinamento e calibração descritos, reprodutibilidade garantida. O oxímetro e o eGFR falharam porque ninguém conseguia ver dentro da caixa.
4. **Sanitização na fronteira**: mascaramento ou substituição de PII no ponto de entrada do pipeline, com dados de identificação separados do dado analítico por pseudonimização reversível só sob chave custodiada.
5. **Revisão humana no ponto de decisão**: nenhuma ação automática irreversível sobre um cidadão sem trilha de contestação (art. 20 da LGPD e o espírito do art. 6º do PL 2338).
6. **RIPD vivo**: relatório de impacto tratado como documento de engenharia versionado junto com o código, não como peça de compliance parada no drive.

Nenhuma dessas seis exigências é exótica. Todas são engenharia de produto conhecida, e é justamente por isso que a IA Preta é um problema de desenho, não de ideologia.

## A lição que fica

O Brasil tem 55,5% da população preta ou parda, uma lei que classifica origem racial como dado sensível, um SUS que coleta esse dado por obrigação legal desde 2017 e um sistema de saúde cujo próprio ministério reconhece, em política pública desde 2009, que a desigualdade racial precisa ser medida para ser tratada. A pergunta relevante não é se IA vai tratar dado racial no Brasil. Já trata, e vai tratar mais: o dado existe, a política pública existe, e a IA é a ferramenta mais eficiente de transformar coleta em ação.

A pergunta é com qual desenho. A história da medicina deu o aviso de graça: o oxímetro calibrado na amostra errada e o multiplicador racial do eGFR mostram os dois modos de falha, ausência de representatividade e uso acrítico da variável. A LGPD deu a estrutura: base legal restrita, RIPD, revisão humana, limite de compartilhamento. O desenho que fecha as exigências é o mesmo: **dado sensível dentro do perímetro, modelo auditável, viés medido, humano no ponto de decisão**.

Em português claro: para dado racial em política pública, IA local não é posicionamento de marca, é o desenho que a lei descreve quando você lê a pilha inteira. Quem vender o contrário está vendendo um risco de compliance com cara de produto. E quem recuar do dado por medo do debate político está deixando a correção de 2009 sem ferramenta, o que o próprio Ministério da Saúde já considera atraso. A engenharia está pronta. O que falta é decisão.

---

**Referências**

1. IBGE. *Censo Demográfico 2022: identificação étnico-racial da população, por sexo e idade*. 22 dez. 2023. Disponível em: https://censo2022.ibge.gov.br/noticias-por-estado/38719-censo-2022-pela-primeira-vez-desde-1991-a-maior-parte-da-populacao-do-Brasil-se-declara-parda
2. BRASIL. *Lei nº 13.709/2018* (LGPD), arts. 5º, II; 11; 20; 26; 33; 37; 38; 46; 52. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
3. ANPD. *Perguntas Frequentes: dados pessoais sensíveis*. Atualizado em set. 2026. Disponível em: https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes
4. ANPD. *Resolução CD/ANPD nº 32, de 26 de janeiro de 2026*: reconhecimento da União Europeia como organismo com grau de proteção adequado. DOU 27/01/2026. Disponível em: https://www.in.gov.br/web/dou/-/resolucao-n-32-de-26-de-janeiro-de-2026-683334547
5. Sjoding, M. W. et al. *Racial Bias in Pulse Oximetry Measurement*. New England Journal of Medicine, 2020. Disponível em: https://www.nejm.org/doi/full/10.1056/nejmc2029240
6. Finkelstein, A. et al. *Clinician behavior when skin tone affects test results*. PNAS, 2026. Disponível em: https://www.pnas.org/doi/10.1073/pnas.2530585123
7. KFF. *The Movement to Remove Race From Clinical Decision-Making Tools: Assessing Progress and Impacts*. Nov. 2026. Disponível em: https://www.kff.org/racial-equity-and-health-policy/the-movement-to-remove-race-from-clinical-decision-making-tools-assessing-progress-and-impacts/
8. BRASIL. Ministério da Saúde. *Portaria nº 344, de 1º de fevereiro de 2017*: preenchimento do quesito raça/cor nos sistemas de informação em saúde. Disponível em: https://bvsms.saude.gov.br/bvs/saudelegis/gm/2017/prt0344%5F01%5F02%5F2017.html
9. BRASIL. Ministério da Saúde. *Levantamento nos municípios e registro de dados raciais do SUS são avanços na política de saúde para os negros*. Dez. 2024. Disponível em: https://www.gov.br/saude/pt-br/assuntos/noticias/2024/dezembro/levantamento-nos-municipios-e-registro-de-dados-raciais-do-sus-sao-avancos-na-politica-de-saude-para-os-negros
10. IEPS. *Nota Técnica 30: o quesito raça/cor no DataSUS, evolução e determinantes da completude*. 2023. Disponível em: https://ieps.org.br/nota-tecnica-30/
11. Institute. *Panorama da Inteligência Artificial no Brasil 2026: regulação e políticas públicas* (edição de outubro). Disponível em: https://institutobrasileiro.ia.br/publicacoes/panorama-regulacao-ia-brasil-outubro-2026/panorama-ia-brasil-2026-outubro.pdf
12. Dikici, M. et al. *Small Language Models: A Systematic Review of Computational Trade-Offs, Privacy Advantages and Deployment in Intelligent Systems*. Expert Systems (Wiley), jun. 2026. Disponível em: https://onlinelibrary.wiley.com/doi/full/10.1111/exsy.70331
13. U.S. FDA. *Pulse Oximeters: premarket notification and labeling recommendations* (draft guidance). Jan. 2025. Disponível em: https://www.fda.gov/medical-devices
14. Sjoding et al. (PMC). *Do Differences in Skin Pigmentation Affect Detection of Hypoxemia by Pulse Oximetry: A Systematic Review*. 2025. Disponível em: https://pmc.ncbi.nlm.nih.gov/articles/PMC12723707/
