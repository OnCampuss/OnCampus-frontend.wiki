# Changelog

## Versão 1.4.0 - 24 de novembro de 2024
Alterações Importantes:
Adição de Funções DELETE e UPDATE: Implementação das funcionalidades de deleção e atualização para gerenciar dados de viagens, motoristas e usuários.
Correção de Erro: Ajusto na função vouEVolto, que estava apresentando falhas em determinadas condições.
Novo Modelo de Banco de Dados: Inclusão da tabela motorista no banco de dados, além da adição da coluna "matricula" na tabela de usuários.

## Versão 1.3.0 - 23 de novembro de 2024
Melhorias e Correções:
Melhorias no Login: Aprimoramento das funcionalidades de login, incluindo ajustes de segurança e usabilidade.
Correção de Configuração na AWS: Ajuste na configuração de portas para garantir a compatibilidade do aplicativo com a infraestrutura na AWS.
Alterações no Banco de Dados: Remoção de letras maiúsculas no banco de dados para garantir compatibilidade com o ambiente Linux da AWS.
Integração de UserInfo ao Login: Reestruturação do sistema para integrar as informações de UserInfo diretamente no processo de login, simplificando o fluxo de autenticação.

## Versão 1.2.0 - 12 de novembro de 2024
Novas Funcionalidades:
Implementação do UPDATE: Adição da funcionalidade de atualização de registros para permitir edição de viagens, motoristas e informações de usuários.

## Versão 1.1.0 - 4 de novembro de 2024
Melhorias de Integração:
Vinculação das Tabelas: Implementação do vínculo entre as tabelas travels e travelsVote via o parâmetro travelID, garantindo a integridade e consistência dos dados relacionados às viagens e votos.

## Versão 1.0.0 - 23 de outubro de 2024
Funcionalidades Iniciais:
Criação da Tabela de Votação: Desenvolvimento da tabela de votação com a implementação de valores TRUE/FALSE para votação. Este recurso inicial visa permitir que os usuários votem em viagens disponíveis.

## Versão 0.9.0 - 16 de outubro de 2024
Melhorias Administrativas:
Adição da Tabela AuthAdmin: Implementação de uma tabela dedicada para o controle administrativo, possibilitando a gestão de permissões e roles de administração.

## Versão 0.1.0 - 10 de outubro de 2024
Estrutura Inicial do Projeto:
Primeiro Commit: Organização inicial do repositório com a implementação das tabelas de autenticação, perfil e base para futuras funcionalidades.