A arquitetura do projeto de assistente virtual para professores, utilizando as bibliotecas discord.py, fastapi e nltk, é composta por vários componentes interconectados. A interface do Discord é gerenciada pelo discord.py, permitindo a interação com os professores por meio de mensagens de texto. Um controlador central processa comandos, direcionando ações e coordena as respostas.

A biblioteca nltk é utilizada para processamento de linguagem natural (NLP), capacitando o assistente a entender as mensagens dos professores, realizar análises gramaticais e identificar entidades. Um motor de busca e recomendação, apoiado pela nltk, pode buscar informações relevantes em bancos de dados locais ou online.

A fastapi é empregada para criar uma API web que permite o acesso ao assistente por meio da internet. Um banco de dados armazena informações, enquanto a integração com recursos externos, como bancos de dados acadêmicos e APIs de terceiros, amplia as funcionalidades. A resposta do assistente pode incluir texto ou mídia, de acordo com a consulta.

Um gerenciador de tarefas supervisiona operações em andamento, como pesquisas extensas, e módulos específicos podem ser incorporados para lidar com agendamento, informações sobre disciplinas e acompanhamento de progresso dos alunos. Essa arquitetura, adaptável às necessidades específicas, visa aprimorar a experiência dos professores ao fornecer suporte eficaz por meio de um assistente virtual versátil e interativo.

![arqtetura (1)](https://github.com/Natalnet/educational_bot/assets/108233562/7bafc965-168d-4e8f-942c-4ace536f2a7e)

# **Ferramentas**

* **API**

  * FastAPI - https://fastapi.tiangolo.com


* **Monitor Bot**

  * Discord.py - https://discordpy.readthedocs.io/en/stable/

  * NLTK - https://www.nltk.org
