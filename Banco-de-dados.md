o Firebase Realtime Database é um banco de dados em tempo real baseado em nuvem que oferece sincronização automática e recursos poderosos para o desenvolvimento de aplicativos móveis e da web interativos e colaborativos. Ele ajuda os desenvolvedores a criar experiências de usuário mais dinâmicas e envolventes, permitindo que os dados sejam compartilhados e atualizados em tempo real entre todos os dispositivos e usuários conectados.

# Inicializando
  * ```
    {URL}rtdb.firebaseio.com
    ```
# Coleções de Documentos

## Alunos
  * ```
    {URL_FB}/alunos
    ```
Esta URL é responsável por armazenar os dados dos alunos. Os dados incluem informações como o nome do aluno, seu ID único, a turma a que pertence, os resultados dos minitestes que ele realizou, o número de matrícula e sua frequência nas aulas. Essa URL provavelmente é usada para rastrear o desempenho acadêmico e a participação dos alunos nas atividades escolares.

**Representação alunos Json.** 
 * ```
	{
		"-NZTNtjTAZUy0VMJrwvz" {
                     {
			"nome": "Augusto dos Santos",
                        "matricula": 20230076970,
                        "id": "0649804861",
                        "turma": "02A",
                        "frequencia":
                          { "data" : "1" }
		      }
                }
	}
    ```
## Miniteste
  * ```
    {URL_FB}/minitestes
    ```

***
Nesta URL, são mantidos os minitestes, que consistem em perguntas e suas respostas associadas. Cada pergunta possui várias opções de resposta (A, B, C e D), e as respostas corretas estão definidas entre essas opções. Isso indica que essa URL é usada para armazenar o conteúdo dos minitestes, que podem ser usados ​​para avaliar o conhecimento dos alunos em um formato de teste breve.
**Representação miniteste Json.** 
 * ```
	{
		"-NZTNtjTAZUy0VMJrwvz" {
                    {
                        "pergunta": "O que é uma variável, no contexto de uma linguagem de programação?",
                        "teste": "T1",
                        "resposta":
                          { "A" : "Uma função." },
                          { "B" : "B)Um contador."},
                          { "B" : "C)Uma pessoa que varia (inconstante)."},
                          { "B" : "D)Um espaço de memória para armazenar um determinado tipo de dado."}
		   
                     }
               } 
	}
    ```
  * ```
    {URL_FB}/perguntas
    ```
  * ```
    {URL_FB}/logs
    ```
  * ```
    {URL_FB}/consolidads
    ```
  * ```
    {URL_FB}/permissão
    ```