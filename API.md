Nossa API interage com o Firebase Realtime Database para gerenciar perguntas, respostas, logs e dados de solicitação. Esta seção fornece uma breve visão geral das principais funções disponíveis na API.

## **Criar e Modificar**

* ```
  cria_pergunta(pergunta, resposta)
  ```
  Crie um novo par pergunta-resposta no banco de dados.

* ```
  edita_pergunta(id, pergunta, resposta)
  ```

  Edita uma pergunta ou resposta existente no banco de dados.

* ```
  deleta_pergunta(id)
  ```

  Exclui um par pergunta-resposta do banco de dados.

## **Pegar e consultar**

* ```
  le_perguntas()
  ```

  Pega uma lista de perguntas e respostas do banco de dados.

* ```
  get_id(pergunta)
  ```

  Pega o Id da pergunta usando seu texto.

* ```
  le_requisicao()
  ```

  Pega uma lista de solicitações armazenadas para análise.

* ```
  get_id_resposta(resposta)
  ```

  Pega o ID de uma resposta usando seu texto.

* ```
  get_id_resposta(resposta)
  ```

  Pega uma resposta específica usando seu texto.

## **Registro e análise**

* ```
  cria_log(log)
  ```

Crie uma entrada de log no banco de dados.

* ```
  guardar_requisicao(resposta, id_pergunta, data, contador)
  ```

  Armazene os dados da solicitação junto com a resposta, ID da pergunta, data e contador.

* ```
  contagem(id, contador)
  ```

  Atualize o contador de uma solicitação armazenada.

* ```
  verificar_id(resposta)
  ```

  Verifique a presença de uma resposta em solicitações armazenadas.

## **Manipulação de erros**

* ```
  guardar_requisicao_erro(resposta, data)
  ```

  Armazene dados de solicitação de erro para análise.