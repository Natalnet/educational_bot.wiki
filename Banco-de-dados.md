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

**Representação Json.** 
 * ```
   [
	   {     
		  "nome": "Augusto dos Santos",
		  "matricula": "20230076970",
		  "id": 0649804861,
		  "turma": 02A,
		  "frequencia":
                    { "data" : "1" }
           }  
   ]
    ```

  * ```
    {URL_FB}/minitestes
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