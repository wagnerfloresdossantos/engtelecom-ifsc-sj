**= Capa**:


Bom dia! Eu sou o Wagner, graduando de nona fase do curso de Engenharia de Telecomunicações do IFSC, Campos São José e estou aqui para aparesnetar meu Pré projeto, sob orienação do Professor Arliones.

Meu pré projeto compara duas formas de organizar um chatbot de atendimento de um provedor de internet: uma com agente único e outra com mutiplos agentes. Quero entender como elas se comportam quando o volume de informações aumenta.



**= Slide 1- Problema da pesquisa:**


**== Especializar agentes pode melhorar o atendimento, mas tem custo**


**Em um atendimento típico, o cliente pode começar perguntando sobre os planose, depois, dizer que já é cliente e está conexão. O sistema precisa identificar a demanda atual e manter os fatos que ainda são relevantes. É esse tipo de conversa que eu quero coparar as duas arquiteturas. Minha pergunta é:**

**“Como agente único e multiagente diferem em qualidade do atendimento, encaminhamentos e consumo de recursos? Como essas diferenças variam com o tamanho da base de conhecimento?”**

**Ambas vão utilizar LLM, linguagem em larga escala.**


**= Slide 2 – Justificativa:**


**== A escolha da arquitetura afeta qualidade e recursos**


**Com um agente único, todas as regras ficam reunidas no contexto do mesmo agente.**


**Com especialistas, o contexto de cada agente pode ser mais focado, mas o sistema precisa tomar decisões sobre quem deve responder e quais as informações precisam acompanhar o atendimento.**


**A base pequena, terá o conteúdo necessário para resolver os cenários.**

**A grande incluirá esse mesmo conteúdo e documentos sobre outros procedimentos. Assim as respostas continuam disposníveis nos dois tamanhos.**


**= Slide 3 – Trabalhos relacionados**


**Os estudos revisados deixam a avaliação conjunta em aberto**


**Moncada e co-autores, mostraram uma divisão do processamento de chamados entre agentes especializados, mas sem comparação de vários turnos ou agente único.**

**Lee e  co-autores, uma aplicação multiagente em telecomunicações, onde discutem modularidade, flexibilidade na escolha dos modelos e possibilidade de execução paralela.**

**Amri e co-autores, coparam arquiteturas em diálogos, mas com foco na transferência para humanos.**


**No conjunto de estudos que realizei, ficou em aberto avaliar conjuntamente a qualidade da conversa, a conclusão da tarefa, os encaminhamentos e o consumo de recursos, observando também o efeito do tamanho da base. Esse é o recorte da minha comparação.**


**= Slide 4 – Objetivos**


**== O objetivo é comparar as arquiteturas sob condições comuns**

**O objetivo é comparar experimentalmente as duas arquiteturas no atendimento textual de um provedor de internet. Para isso, vou implementar os protótipos, as bases e os roteiros, avaliar as respostas e os encaminhamentos e medir as chamadas, tokens e custo. A comparação será feita com o mesmo modelo e com o mesmo acervo total em cada tamanho de base.**


**= Slide 5 – Agente único**


**== Um único agente concentra as regras das quatro áreas**


**A mensagem passa pelo orquestrador, implementado em Python, e segue ao agente únco. Esse agente concentra as regras do primeiro atendimento, comercial, suporte e ouvidoria. O orquestrador consulta e atualiza o histórico e os fatos da conversa. O registro da execução guarda os eventos para a análise. Quando o agente muda para o comercial para o suporte técnico por exemplo, continua sendo o mesmo agente que responde. A área identificada é registrada na saída estruturada.**


**= Slide 6 – Multiagente**


**== A triagem e os especialistas são coordenados pelo orquestrador**


**Nesta arquitetura, a triagem tem o papel de identificar qual especialista deve atuar. O orquestrador controla os acionamentos e recebe de volta as respostas e decisões. O conhecimento é dividido entre uma parte comum e partes específicas por área. O acervo total é o mesmo do agente único para aquele tamanho de base. Uma decisão de encaminhamento afeta qual especialista responde e quais instruções e informações ele recebe. O histórico e os fatos ajudam a preservar o contexto quando a demanda muda de área.**


**= Slide 7 – Cenários e execuções**


**== 12 situações-base geram 48 roteiros de teste**


**São quatro áreas com três situações base cada, situação vou prepara quatro versões de redação, mantendo os fatos, a sequência das demandas e os critérios de conclusão. Isso gera 49 roteiros. Cada roteiro será executado nas duas arquiteturas, dois tamanhos de base e por trÊs vezes. Chegando a 576 conversas previstas.**


**Neste exemplo, o cliente começa perguntando sobre planos de internet e informa o CEP, depois diz que já é cliente e diz que está sem conexão e que a luz de LOS está vermelha. A área esperada passa do comercial para suporte. No último turno ele pede para registrar uma reclamação formal. A área esperada passa a ser a ouvidoria. Esse roteiro permite observar se o sistema acompanha a mudança de assunto e preserva os fatos úteis do atendimento.**


