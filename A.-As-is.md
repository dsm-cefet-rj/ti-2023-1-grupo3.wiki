# Estilo Arquitetural identificado
O estilo arquitetural identificado é o cliente servidor, um tipo específico da arquitetura em camadas, onde há uma camada cliente (FrontEnd) que faz chamados para o servidor (BackEnd), é característica também deste estilo o fato de que o cliente não faz chamadas com outros clientes.
Outro fato importante é que a arquitetura da aplicação pode ser definida também como uma SPA (_single page application_) onde é carregada uma única página e o conteúdo é dinamicamente gerado invés de carregamento de outras páginas, isso é feito utilizando o _React e Axios_.

## Facade

Esse padrão estrutural foi identificado dentro dos dois campos do projeto, tanto no Front-End como no Back-End encontram-se arquivos ***index.js*** que são utilizados como ponto de entrada para um sistema mais complexo (no caso, a exportação dos módulos).

## Proxy

Esse padrão foi encontrado dentro dos campos de validação do projeto, os ***validationSchema.js***.
O Proxy fornece um objeto intermediário para controlar o acesso a outro objeto.
Permite adicionar funcionalidades extras, como controle de acesso, validações ou caching, sem modificar o objeto real.
Ajuda a melhorar a segurança, desempenho e modularidade do sistema.

# Organização de módulos
_Na confecção deste trabalho foi percebido um atraso no backend do código, no dia 17/06 na confecção deste item, o backend continua incompleto_

## Camada de visão

* frontend/src/pages/
* frontend/src/components/

## Camada de controle

* frontend/src/helpers
* frontend/src/services
* frontend/src/store
* backend/routes/
* backend/authenticate.js

## Camada de modelo

* backend/models/


# Lista de componentes

| **Módulo**   | **Responsabilidade**                                                                                                                                                          |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| index        | Tem a função de renderizar o principal elemento da aplicação                                                                                                                  |
| AppRouter    | É onde estão concentradas as rotas paras as diferentes páginas da aplicação                                                                                                   |
| Pages        | Onde estão localizadas páginas que contém diferentes informações e componentes visuais                                                                                        |
| Components   | Para evitar redundâncias durante a criação da aplicação, é feito o uso de componentes que são chamados para serem renderizados sempre que necessário.                         |
| Services     | Interage com o Store para gerenciar o estado dos dados da aplicação, inclui métodos como inclusão, exclusão, atualização e obtenção.                                          |
| Store        | O Store é responsável por salvar o estado atual dos dados da aplicação.                                                                                                       |
| Helpers      | Aqui estão localizados validadores para as informações importantes para aplicação como CPF e horários.                                                                        |
| Routes       | Esta é uma parte do back-end responsável por fazer as rotas de dados entre o front end e o back end                                                                           |
| Models       | Esta parte tem a responsabilidade de definir quais são os atributos das diferentes entidades da aplicação                                                                     |
| Authenticate | Este código é responsável pela autenticação do usuário, uma medida de segurança que utiliza jwt e passport para impedir invasões de terceiros num usuário logado na aplicação |

# Diagrama de componentes
## Backend
![BackendAsIs](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/3d28240f-4c70-4641-a404-2770c6beaed6)

## Frontend
![DiagramaFrontEnd3](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/92016d63-d50c-41da-8429-ded4f015bdbd)

# Diagrama de atividades
O diagrama de atividades tem como objetivo demonstrar as atividades
executadas pelo sistema através de um fluxograma. As atividades realizadas
nos diagramas abaixo são referentes ao "Login/Cadastro do Usuário", "Ações
na Tela de Perfil do Usuário" e "Marcar uma Consulta".

## Login/cadastro do Usuário
Na tela inicial do software, o usuário possui a funcionalidade de
selecionar o ícone de perfil, com o intuito de realizar o login através do
preenchimento de suas informações requisitadas e a confirmação destes para
acessar completamente as funcionalidades do usuário no site. Caso o usuário
selecione o ícone de perfil e ainda não tenha um cadastro, ele pode realizá-lo
através do preenchimento de suas informações cadastrais.

![DiagramaAtividadeCadastroLogin-AsIs drawio](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/f2475fdf-7643-460b-8d93-2bdf45cd1eac)

## Ações na Tela de Perfil do Usuário
Na tela inicial do software, o usuário possui a funcionalidade de
selecionar o ícone de perfil para acessar as informações de perfil e as
atividades relacionadas. Estas só podem ser acessadas caso o usuário esteja
logado, caso contrário é necessário realizar o login. Na tela de perfil do
usuário, há três atividades funcionalidades possíveis: Visualizar perfil,
Visualizar seus agendamentos (havendo a possibilidade de cancelá-los ou
não) e a opção de sair da conta.

![DiagramaAtividadeAcoesPerfil-AsIs drawio](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/4d8a945d-5508-42cf-a364-0fabf4e96acb)

## Marcar uma Consulta
Na tela inicial do software, o usuário pode visualizar a sessão
"Conhecer especialistas" (estando logado ou não), que apresenta diversos
especialistas e há a possibilidade de marcar uma consulta ou, antes disso,
ver informações completas do especialista. Após escolhida uma das
atividades anteriores, o usuário pode preencher os dados do agendamento,
porém a devida marcação de consulta só pode ser concluída caso o usuário
esteja logado em sua conta. Se não, é necessário realizar o login e preencher
os dados do agendamento novamente.

![DiagramaAtividadeMarcarConsulta-AsIs drawio](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/3a0174fd-5d9d-42a1-a303-22c3a387fb2b)