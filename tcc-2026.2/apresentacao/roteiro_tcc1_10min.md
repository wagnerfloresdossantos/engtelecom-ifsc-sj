# Roteiro de fala — Seminário TCC1
## Capa · 0:00–0:15
Olá, sou Wagner Flores dos Santos, do curso de Engenharia de Telecomunicações do IFSC, câmpus São José. Sob orientação do professor Arliones Hoeller, vou apresentar meu pré-projeto sobre duas arquiteturas de chatbot para atendimento de provedores de Internet.

## 1 — Problema de pesquisa · 0:15–1:10
Imagine um cliente que começa perguntando sobre planos de Internet. Na mesma conversa, ele informa que já é assinante e que está sem conexão. O chatbot precisa perceber que a necessidade mudou e aproveitar o que o cliente já informou.  

Neste trabalho, o chatbot usa um modelo de linguagem em grande escala, também chamado de LLM. Esse modelo pode operar como um agente que atende todas as áreas ou como parte de um sistema que distribui o atendimento entre especialistas. Cada configuração pode afetar a continuidade da conversa e os recursos consumidos. A pergunta do trabalho é: como essas duas arquiteturas diferem em qualidade, encaminhamentos e consumo de recursos ao longo de uma conversa?

Faça uma pausa curta antes da pergunta de pesquisa.
## 2 — Justificativa · 1:10–1:55
No agente único, as regras das quatro áreas ficam concentradas em um só agente. Isso simplifica a coordenação, mas faz com que as instruções de várias áreas precisem coexistir. No multiagente, cada especialista trabalha com instruções mais focadas. Em contrapartida, o sistema precisa decidir quem assume o atendimento e garantir que as informações relevantes cheguem a esse especialista. A comparação vai mostrar se aparecem ganhos de qualidade, qual é o consumo associado e em quais situações essas diferenças ficam mais claras.

## 3 — Lacuna na literatura · 1:55–2:50
Entre os trabalhos revisados, Moncada e colaboradores estudam classificação e resposta a chamados. Lee e colaboradores apresentam uma arquitetura aplicada a telecomunicações. Amri e colaboradores já comparam agente único e multiagente em diálogos, com foco no encaminhamento para atendimento humano.  

A questão que fica aberta nesse conjunto de trabalhos é como avaliar, dentro do mesmo experimento, a qualidade da conversa, a preservação das informações, a conclusão da tarefa, os encaminhamentos e o consumo de recursos. É esse o recorte do meu pré-projeto, aplicado a conversas de atendimento de um provedor de Internet.

Olhe para a câmera na frase sobre a lacuna. Use a tabela como apoio para citar os três trabalhos.

## 4 — Objetivos · 2:50–3:30
O objetivo geral é comparar experimentalmente uma arquitetura de agente único e uma multiagente no atendimento textual de um provedor de Internet. Para isso, vou definir a base de conhecimento e as regras comuns, implementar dois protótipos e preparar os mesmos cenários para ambos. Em seguida, vou avaliar as respostas, a conclusão das tarefas e os encaminhamentos. Também vou registrar o número de chamadas e os tokens consumidos para estimar o custo de cada conversa.

## 5 — Arquitetura de agente único · 3:30–4:20
Neste primeiro diagrama, a mensagem do usuário chega ao orquestrador, que é o componente de controle implementado em Python. Ele organiza o histórico e os fatos coletados, disponibiliza essas informações ao agente e registra a execução.  

O agente recebe a base completa, com as regras de primeiro atendimento, comercial, suporte técnico e ouvidoria. A cada mensagem, esse mesmo agente identifica a área e produz a resposta. Se o assunto mudar de comercial para suporte, muda a regra que ele precisa aplicar, mas a conversa continua com o mesmo agente.

Aponte, nesta ordem, para usuário, orquestrador e agente. Depois indique onde fica o histórico.
6 — Arquitetura multiagente · 4:20–5:25
No multiagente, o orquestrador também mantém o histórico e os registros. Aqui, a triagem identifica a área, e o orquestrador aciona o especialista responsável. Há uma base comum e informações específicas para cada área.  

Enquanto o cliente continuar no mesmo assunto, o especialista permanece ativo. Por exemplo, se o cliente está em suporte e informa que uma luz do equipamento está vermelha, essa mensagem complementa o diagnóstico e pode seguir com o mesmo especialista. Se o cliente passa a tratar de outro assunto, o sistema pode solicitar uma nova triagem.  

As conexões do desenho mostram os caminhos possíveis. Na prática, o experimento vai registrar quais agentes foram acionados e como as informações da conversa foram aproveitadas após uma mudança de área.

Aponte primeiro para a triagem, depois para suporte técnico e, por fim, volte ao histórico.

## 7 — Cenários de teste · 5:25–6:25
O conjunto terá quatro áreas, três situações por área e quatro variações de redação por situação. São 12 situações-base que geram 48 cenários. Cada cenário será aplicado uma vez em cada arquitetura, na mesma ordem de mensagens, totalizando 96 conversas completas. Os dados serão fictícios, e as variações preservam os fatos e os critérios de conclusão.  

No exemplo da tabela, o cliente pede informações sobre planos e fornece o CEP. Depois, diz que está sem Internet e informa o sinal que aparece no equipamento. Por fim, quer registrar uma reclamação. A sequência esperada passa por comercial, suporte e ouvidoria. Esse caso permite observar tanto a mudança de área quanto o uso das informações já fornecidas.

Percorra as três áreas com o cursor. Você pode falar “luz vermelha do equipamento” e seguir sem explicar a sigla LOS.

## 8 — Métricas e critérios de avaliação · 6:25–7:35
A avaliação tem quatro partes. Para a qualidade da conversa, vou usar o DeepEval, uma ferramenta que ajuda a avaliar se as respostas foram relevantes, se preservaram informações importantes e se atenderam às necessidades apresentadas. Uma amostra dessas avaliações será revisada manualmente.  

Para verificar a correção e a conclusão da tarefa, cada cenário terá critérios definidos antes do teste. Se o caso exigir atendimento humano, por exemplo, indicar esse encaminhamento com as informações necessárias pode ser a conclusão esperada.  

Para analisar os encaminhamentos, vou comparar a área esperada a cada mensagem com a área registrada pelo agente único ou com a área do especialista acionado no multiagente. Isso permite medir os acertos e identificar quais áreas foram confundidas. Por fim, os registros em Python vão contabilizar chamadas e tokens de entrada e saída para estimar o custo.

Se precisar recuperar tempo aqui, fale em “acertos por área” e avance para o custo. Preserve a explicação de como a área observada é obtida em cada arquitetura.


## 9 — Piloto, controles e limites · 7:35–8:20
As duas arquiteturas vão usar o GPT-4.1 mini com os mesmos parâmetros, o mesmo conteúdo de atendimento, as mesmas regras e as mesmas mensagens de teste. A avaliação também usará o mesmo avaliador e os mesmos limiares. O piloto serve para encontrar ambiguidades e ajustar o procedimento. Depois dele, as configurações serão fixadas, e somente as execuções do experimento principal entrarão na comparação. Como haverá uma execução por cenário em cada arquitetura, a análise fica restrita às condições testadas e não estima a variação do modelo para uma entrada repetida.

##  10 — Cronograma e fechamento · 8:20–9:00
Em fevereiro e março, a previsão é preparar a base, os protótipos e os cenários. O piloto antecede o experimento, previsto para abril, e a análise segue até maio. A defesa está prevista para junho, conforme o calendário da unidade curricular.  

Voltando à pergunta inicial, especializar o atendimento pode ajudar em determinadas conversas e também acrescenta decisões de coordenação. Ao medir qualidade, encaminhamentos e consumo nas mesmas situações, o TCC2 pretende mostrar em que condições cada arquitetura faz sentido para esse tipo de atendimento. Obrigado.

## Perguntas que eu faria como banca
- “Como você evita favorecer uma arquitetura com um prompt melhor?”
  “Vou manter o mesmo conteúdo de atendimento e as mesmas regras. Os prompts serão estruturados de acordo com a responsabilidade de cada agente. Depois do piloto, vou versionar e fixar os prompts, os cenários e as configurações para executar a comparação.”
- “Por que 48 cenários e só uma execução por arquitetura?”
  “O desenho cobre quatro áreas, três situações por área e quatro redações por situação. Isso permite comparar as duas arquiteturas nas mesmas entradas e observar o efeito de diferentes formas de expressão. Medir a variação para uma entrada idêntica exigiria repetições, o que fica como limitação do estudo.”
- “O próprio modelo decide se a resposta foi boa?”
  “O DeepEval apoia a avaliação de relevância, retenção e completude, com o mesmo avaliador para os dois protótipos e revisão manual de uma amostra. A área esperada, as condições de conclusão e o consumo também são verificados com critérios definidos previamente e registros da execução.”
- “Quem define a resposta esperada dos cenários?”
  “O pesquisador define e revisa os comportamentos esperados com base nas regras de atendimento. O Synthesizer do DeepEval pode sugerir descrições e desfechos. As mensagens finais e os critérios são revisados e fixados antes da comparação.”