# Arquitetura identificada

# Padrões de projeto identificados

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
* backend/routes

## Camada de modelo

* backend/models


# Lista de componentes

| **Módulo** | **Responsabilidade**                                                                                                                                  |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| index      | Tem a função de renderizar o principal elemento da aplicação                                                                                          |
| AppRouter  | É onde estão concentradas as rotas paras as diferentes páginas da aplicação                                                                           |
| Pages      | Onde estão localizadas páginas que contém diferentes informações e componentes visuais                                                                |
| Components | Para evitar redundâncias durante a criação da aplicação, é feito o uso de componentes que são chamados para serem renderizados sempre que necessário. |
| Services   | Interage com o Store para gerenciar o estado dos dados da aplicação, inclui métodos como inclusão, exclusão, atualização e obtenção.                  |
| Store      | O Store é responsável por salvar o estado atual dos dados da aplicação.                                                                               |
| Helpers    | Aqui estão localizados validadores para as informações importantes para aplicação como CPF e horários.                                                |
| Routes     | Esta é uma parte do back-end responsável por fazer as rotas de dados entre o front end e o back end    
| Models     | Esta parte tem a responsabilidade de definir quais são os atributos das diferentes entidades da aplicação                                                  |

# Diagrama de componentes
## Backend
![BackendAsIs](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/3d28240f-4c70-4641-a404-2770c6beaed6)

## Frontend
![DiagramaFrontEnd3](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/92016d63-d50c-41da-8429-ded4f015bdbd)

# Diagrama de atividades



