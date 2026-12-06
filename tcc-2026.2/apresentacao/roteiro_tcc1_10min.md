# Guia de fala do pré-projeto — Seminário TCC1

Wagner Flores dos Santos · Engenharia de Telecomunicações · IFSC Câmpus São José  
Orientador: Prof. Arliones Stevert Hoeller Júnior

**Meta de ensaio: 9min20s, com 40 segundos de margem.** Os tempos incluem as transições. A capa vem antes dos slides numerados de 1 a 10. Use a frase em negrito de cada seção como lembrete e desenvolva a ideia com suas palavras. Os exemplos de fala podem ser ampliados durante o ensaio.

## Capa · 0:00 a 0:25
**Apresente o recorte em uma frase.**

“Bom dia. Meu nome é Wagner Flores dos Santos. Meu pré-projeto compara duas formas de organizar um chatbot para o atendimento de um provedor de Internet: uma com agente único e outra com múltiplos agentes. Quero entender como elas se comportam quando o volume de informações disponíveis aumenta.”

## Slide 1 · Problema de pesquisa · 0:25 a 1:15
**O cliente fornece dados aos poucos e pode mudar de assunto.**

“Em um atendimento típico, o cliente pode começar perguntando por um plano e, depois, dizer que já é assinante e está sem conexão. O sistema precisa identificar a demanda atual e manter os fatos que ainda são relevantes. É nesse tipo de conversa que quero comparar as duas arquiteturas. Minha pergunta é como elas diferem em qualidade, encaminhamento e consumo de recursos, e se essa diferença muda quando a base de conhecimento cresce. As duas vão utilizar um LLM, ou seja, um modelo de linguagem em grande escala.”

## Slide 2 · Justificativa · 1:15 a 2:00
**Centralizar ou especializar traz consequências diferentes.**

“Com um agente único, todas as regras ficam reunidas no contexto do mesmo agente. Com especialistas, o contexto de cada agente pode ser mais focado, mas o sistema passa a tomar decisões sobre quem deve responder e quais informações precisam acompanhar o atendimento. A base pequena terá o conteúdo necessário para resolver os cenários. A grande incluirá esse mesmo conteúdo e documentos sobre outros procedimentos. Assim, as respostas necessárias continuam disponíveis nos dois tamanhos.”

## Slide 3 · Trabalhos relacionados · 2:00 a 2:45
**Explique a lacuna com dois exemplos da tabela.**

“Lee e colegas mostram uma aplicação multiagente em telecomunicações. Amri e colegas comparam arquiteturas em diálogos com foco na transferência para atendimento humano. No conjunto de estudos que revisei, ficou em aberto avaliar conjuntamente a qualidade da conversa, a conclusão da tarefa, os encaminhamentos e o consumo de recursos, observando também o efeito do tamanho da base. Esse é o recorte da minha comparação.”

## Slide 4 · Objetivos · 2:45 a 3:25
**Dois protótipos, dois tamanhos de base e os mesmos cenários.**

“O objetivo é comparar experimentalmente as duas arquiteturas no atendimento textual de um provedor. Para isso, vou implementar os protótipos, preparar as bases e os roteiros, avaliar as respostas e os encaminhamentos e medir chamadas, tokens e custo. A comparação será feita com o mesmo modelo e com o mesmo acervo total em cada tamanho de base.”

## Slide 5 · Agente único · 3:25 a 4:15
**Aponte o caminho do usuário ao agente e o papel do histórico.**

“A mensagem passa pelo orquestrador, implementado em Python, e segue ao agente único. Esse agente concentra as regras de primeiro atendimento, comercial, ouvidoria e suporte técnico. O orquestrador consulta e atualiza o histórico e os fatos da conversa. O registro da execução guarda os eventos para a análise. Quando o assunto muda de comercial para suporte, continua sendo o mesmo agente que responde. A área identificada é registrada na saída estruturada.”

## Slide 6 · Multiagente · 4:15 a 5:10
**Aponte a triagem, os especialistas e o retorno ao orquestrador.**

“Nesta arquitetura, a triagem ajuda a identificar qual especialista deve atuar. O orquestrador controla os acionamentos e recebe de volta as respostas e decisões. O conhecimento é dividido entre uma parte comum e partes específicas por área. O acervo total é o mesmo do agente único para aquele tamanho de base. Uma decisão de encaminhamento afeta qual especialista responde e quais instruções e informações ele recebe. O histórico e os fatos ajudam a preservar o contexto quando a demanda muda de área.”

## Slide 7 · Cenários e execuções · 5:10 a 6:25
**Use o exemplo da tabela para contar uma história curta.**

“São quatro áreas com três situações-base cada. Para cada situação, vou preparar quatro versões de redação, mantendo os fatos, a sequência das demandas e os critérios de conclusão. Isso gera 48 roteiros. Cada roteiro será executado em duas arquiteturas, dois tamanhos de base e três repetições, chegando a 576 conversas previstas.

Neste exemplo, o cliente começa perguntando pelos planos e informa o CEP. Depois diz que já é assinante e está sem Internet, e informa que a luz LOS está vermelha. A área esperada passa de comercial para suporte. No último turno, ele pede para registrar uma reclamação formal. A área esperada passa a ser ouvidoria. Esse roteiro permite observar se o sistema acompanha a mudança de assunto e preserva os fatos úteis ao atendimento.”

## Slide 8 · Avaliação · 6:25 a 7:45
**Separe qualidade, conclusão, encaminhamento e consumo na sua fala.**

“Vou avaliar se as respostas são relevantes, se aproveitam fatos informados antes e se a conversa cobre o que era necessário. A rubrica de fidelidade verifica se as afirmações e orientações têm respaldo na base, no histórico e nas regras. Já a conclusão da tarefa depende do cumprimento dos critérios obrigatórios do gabarito.

Também vou verificar a área por turno e se a indicação de atendimento humano foi adequada. Chamadas e tokens serão extraídos dos registros, e o custo será estimado a partir dos tokens de entrada e saída. O Claude Sonnet 4.6 será o avaliador automático. Vou revisar manualmente 48 conversas, em 24 pares de condições equivalentes, para medir a concordância com a avaliação automática.”

## Slide 9 · Piloto, controles e análise · 7:45 a 8:40
**As 576 conversas são execuções. A situação-base é a unidade de análise.**

“As duas arquiteturas vão usar GPT-4.1-mini com temperatura 0,2. Cada roteiro terá as mesmas mensagens, na mesma ordem, em todas as condições. No piloto, vou verificar os roteiros, os registros e os critérios de avaliação. Depois, vou fixar os prompts e as configurações antes de iniciar o experimento principal.

Na análise, as quatro variações e as três repetições serão resumidas por situação-base, arquitetura e tamanho de base. Depois, vou comparar as arquiteturas dentro das mesmas situações. Os resultados serão exploratórios e se referem ao modelo, aos protótipos e aos cenários escolhidos.”

## Slide 10 · Cronograma e fechamento · 8:40 a 9:20
**Feche retomando a pergunta de pesquisa.**

“No TCC2, começo pela implementação dos protótipos e pela preparação dos cenários. Depois vêm o piloto, a execução definitiva, a análise e a redação. Ao final, quero mostrar em quais situações aparecem diferenças de qualidade e consumo entre agente único e multiagente e como essas diferenças variam com o tamanho da base. Obrigado.”

## Consulta rápida para as perguntas da banca

| Se perguntarem | Responda em uma ou duas frases |
|---|---|
| **Como o Transformer entra no projeto?** | A atenção ajuda o modelo a relacionar dados da conversa e regras fornecidas no contexto. Uso o mesmo modelo nas duas condições e comparo a organização dos agentes. |
| **Para que serve o kappa de Cohen?** | Mede a concordância entre a avaliação manual e a automática nos critérios binários, considerando a concordância esperada pelas frequências dos rótulos. Reporto também o percentual de concordância. |
| **Por que Wilcoxon pareado?** | Cada situação-base gera uma diferença entre as médias das duas arquiteturas. Para cada tamanho de base, o Wilcoxon usa o sinal e a ordem das magnitudes dessas diferenças nas pontuações, nos tokens e nas chamadas. |
| **E a conclusão da tarefa e o acerto de área?** | Resumo essas medidas em proporções por situação-base e comparo as arquiteturas com um teste de permutação pareado. Para verificar o efeito do tamanho da base, comparo a diferença entre arquiteturas na base grande com a diferença na base pequena. |
| **Quem decide o número de turnos?** | Eu defino os turnos de cada situação-base conforme os comportamentos que quero observar. As variações preservam a sequência das demandas e cada roteiro é aplicado com as mesmas mensagens em todas as condições. |
| **Por que usar mensagens fixas?** | Para controlar as entradas da comparação. Isso limita a adaptação do diálogo. No τ-bench, um modelo interpreta o cliente e gera as mensagens turno a turno. |
| **Como é feita a seleção dos trabalhos?** | Na busca inicial, 250 registros foram importados para o Zotero, 216 ficaram após a remoção das duplicatas e 153 passaram pela triagem inicial. Cinco trabalhos da busca entraram na revisão e as demais referências vieram de indicações do orientador. Explique o critério efetivamente usado na seleção final. |

**No ensaio:** cronometre uma passagem com os slides. Se passar de 9min20s, resuma a revisão bibliográfica e o cronograma. Preserve o exemplo do slide 7 e a distinção entre as 576 conversas e as 12 situações-base. Os slides reserva entram durante as perguntas.
