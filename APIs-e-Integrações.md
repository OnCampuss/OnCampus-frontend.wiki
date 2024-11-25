# APIs e Integrações
## Lista de Endpoints:
/hello - Teste da aplicação
Método: GET
Descrição: Endpoint para testar se a aplicação está rodando corretamente.
Resposta Esperada: Confirmação de que a aplicação está ativa.

/api/travels - Viagens cadastradas
Método: GET
Autenticação: Requer autenticação via token Bearer.
Descrição: Retorna a lista de todas as viagens cadastradas no sistema.

/api/travels - Criar viagem
Método: POST
Autenticação: Requer autenticação via token Bearer.
Descrição: Permite a criação de uma nova viagem no sistema.

/api/travels/:id - Deletar viagem
Método: DELETE
Autenticação: Requer autenticação via token Bearer.
Descrição: Deleta uma viagem específica utilizando o ID da viagem.

/api/auth/register - Registro de usuário
Método: POST
Descrição: Permite registrar um novo usuário no sistema.

/api/auth/login - Login de usuário
Método: POST
Descrição: Realiza o login do usuário, retornando um token de autenticação.

/api/auth/updateUserInfo - Atualizar informações do usuário
Método: PUT
Autenticação: Requer autenticação via token Bearer.
Descrição: Atualiza as informações de um usuário autenticado.

/api/auth/registerMotora - Registro de motorista
Método: POST
Descrição: Registra um novo motorista no sistema.

/api/auth/loginMotora - Login de motorista
Método: POST
Descrição: Realiza o login de um motorista, retornando um token de autenticação.

/api/travels/:travelId/votes - Votação para viagem
Método: POST
Autenticação: Requer autenticação via token Bearer.
Descrição: Permite registrar uma votação para uma viagem específica.

/api/votes - Listar votações
Método: GET
Autenticação: Requer autenticação via token Bearer.
Descrição: Retorna a lista de todas as votações registradas no sistema.

/api/votes/:id - Atualizar votação
Método: PUT
Autenticação: Requer autenticação via token Bearer.
Descrição: Atualiza uma votação existente.

## Exemplo de Uso
Criar uma Viagem: Envie uma solicitação POST para o endpoint /api/travels com o corpo contendo as informações da viagem. A resposta incluirá os detalhes da viagem criada.

Login de Usuário: Envie uma solicitação POST para o endpoint /api/auth/login com as credenciais do usuário. O sistema retornará um token JWT que deve ser usado para autenticação nas requisições subsequentes.