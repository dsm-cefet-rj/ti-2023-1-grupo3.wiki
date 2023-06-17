# Arquitetura sugerida

# Padrões sugeridos

## Observer

Define uma dependência um para muitos entre objetos, de modo que quando um objeto muda de estado, todos os seus dependentes são notificados e atualizados automaticamente.
Permite a comunicação e sincronização eficiente entre componentes.
Será útil para atualizar componentes da interface do usuário quando o estado subjacente é alterado.

## DAO (Data Access Object):

Separa a lógica de acesso aos dados do restante da aplicação.
Fornece uma abstração para interagir com a camada de armazenamento de dados (banco de dados, API, etc.), onde será utilizado certamente para armazenar credenciais dos logins.
Simplifica a manipulação e recuperação de dados, permitindo a reutilização do código.




# Organização sugerida
## Camada de visão
* frontend/src/pages/
* frontend/src/components/

## Camada de controle
* backend/controllers/
* backend/middlewares/
* backend/routes.js
* backend/DAO.js

## Camada de modelo
* backend/models/

## Motivação
No Backend sugerimos separar em diferentes módulos (Controllers e Middlewares) e ter um routes.js para que as rotas não fiquem sobrecarregadas, seguindo a ideia de que cada módulo tenha a sua própria responsabilidade e de fácil localização para futuras manutenções


# Diagrama de componentes
## Backend
![BackendToBe](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/5963f9d1-37e9-4814-b285-3fc67829d4d5)
## Frontend
# Diagrama de atividades
