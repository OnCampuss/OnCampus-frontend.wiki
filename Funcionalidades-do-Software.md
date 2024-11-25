# Funcionalidades do Software
## 3.1 Cadastro de usuário.

Ator Principal: Usuário
Descrição: O cliente pode criar uma conta fornecendo nome, email e senha.

Fluxo Principal:
- O cliente acessa a tela de registro.
- O cliente insere seu nome, email e senha.
- O sistema valida os dados inseridos.
- O sistema cria a conta e envia um email de confirmação.
- O cliente recebe a confirmação e pode fazer login.

Fluxo Alternativo:
- Se o email já estiver em uso, o sistema notifica o cliente e solicita a correção.

## 3.2 Login de Usuário

Ator Principal: Cliente
Descrição: O cliente pode fazer login usando seu email e senha cadastrados.

Fluxo Principal:
- O cliente acessa a tela de login.
- O cliente insere seu email e senha.
- O sistema valida as credenciais.
- O sistema autentica o cliente e redireciona para a página principal.

Fluxo Alternativo:
- Se as credenciais estiverem incorretas, o sistema notifica o cliente e solicita a correção.

## 3.3 : Inicio de corrida

Ator Principal: Usuário Motorista
Descrição: O usuário motorista poderá iniciar a corrida até a faculdade

Fluxo Principal:
- O motorista acessa a tela de iniciar rota.
- O motorista insere sua localização atual.
- O motorista insere para onde quer ir.
- O sistema cria a rota. 
- O motorista da inicio a corrida. 
- O sistema notifica os usuários estudantes que a rota foi iniciada.

Fluxo Alternativo:
- Se já foi iniciada uma corrida ou a corrida anterior não foi finalizada, o sistema não permite o motorista de iniciar a corrida atual.

## 3.4 Navegação pelo Menu principal

Ator Principal: Usuário estudante
Descrição: O estudante pode navegar pelo menu principal.

Fluxo Principal:
- O estudante acessa a página do menu principal.
- O estudante visualiza sua carteirinha digital com suas credênciais e numero de registro.
- O estudante visualiza um botão para acessar suas faturas e boletos.
- O estudante visualiza um botão para acessar a votação do dia
- O estudante pode conferir suas ultimas notificações.

## 3.5 : Localização

Ator Principal: Usuário Estudante
Descrição: O estudante pode conferir a localização no mapa em tempo real

Fluxo Principal:
- O estudante visualiza o mapa.
- O estudante pode visualizar uma pagina com informações adicionais
- O estudante pode visualizar o Onibus utilizado.
- O estudante pode ver o o tempo em média que vai durar a viagem.
- O estudante pode vizualizar o destino final e a kilometragem total
- O estudante pode ver o horário de saída e o horário de retorno.

## 3.6 Votação

Ator Principal: Usuário Estudante
Descrição: O estudante tem acesso a tela de votação do dia

Fluxo Principal:
- O estudante visualiza uma caixa de votação
- O estudante pode votar entre as opções de "ir e voltar", "somente ir","somente voltar" e "não ir hoje".
- O sistema informa quanto tempo restante existe para realizar a votação
- O sistema recebe a informação com base em qual das opções o estudante selecionou
- O sistema armazena essa informação e notifica o usuário administrador

Fluxo Alternativo:
O usuário ja votou, então pode mudar seu voto se ainda estiver dentro do tempo restante para votar.

## 3.7 Tela de configurações

Ator Principal: Usuário
Descrição: O usuário pode acessar a tela de configurações

Fluxo Principal:
O Usuário visualiza uma caixa com titulo configurações e Ajustes.

## 3.8 Tela "Financeiro"

Ator Principal: Usuário Estudante
Descrição: O estudante tem acesso a tela de de informações financeiras

Fluxo Principal:
- O estudante visualiza uma caixa que informa o dia do vencimento de sua fatura atual.
- O estudante visualiza um histórico de pagamentos anteriores.
- O estudante pode apertar um botão para realizar o pagamento.
- Ao pressionar o botão, abre uma caixa para o estudante selecionar a forma de pagamento.
- As opções de pagamento são pix, boleto ou cartão de débito.
- Se o estudante selecionar a opção pix, será gerado um qrcode e um código para ser copiado.
- O sistema é notificado com o pagamento do estudante.
- O sistema e registra, desconta a fatura do estudante e notifica o usuário administrador.
- O sistema notifica o estudante que sua fatura foi paga
- O sistema atualiza a caixa de que informa a fatura em aberto para a próxima fatura

## 3.9 Tela de notificações

Ator Principal: Usuário
Descrição: O usuário pode visualizar suas notificações

Fluxo Principal:
- O usuário acessa a tela de notificações
- O usuário visualiza suas ultimas notificações do sistema
- O sistema pode notificar o usuário que o onibus iniciou a rota
- O sistema pode notificar o usuário que tem faturas em aberto
- O sistema pode notificar o usuário que ele deve votar na tela de votação.
