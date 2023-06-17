# Estilo Arquitetural sugerido
Como identificado anteriormente o estilo arquitetural de Cliente - Servidor é bom para esta aplicação e não precisa de mudanças, além disso o single page application também é um ponto forte e agiliza o usuário em trafegar por poucas páginas com conteúdo gerado dinamicamente. No sentido de estilos não há sugestões.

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

* frontend/src/helpers
* frontend/src/services
* frontend/src/store
* backend/controllers/
* backend/middlewares/
* backend/routes.js
* backend/DAO.js

## Camada de modelo
* backend/models/

## Motivação
No Backend sugerimos separar em diferentes módulos (Controllers e Middlewares) e ter um routes.js para que as rotas não fiquem sobrecarregadas, seguindo a ideia de que cada módulo tenha a sua própria responsabilidade e de fácil localização para futuras manutenções.

O código do frontend utiliza demasiados index.js para cada componente e página da aplicação para export destes, algo desnecessário. Sendo assim é recomendado que o export seja feito dentro do componente para diminuir o número de módulos da aplicação. Além disso foi adicionado os padrões sugeridos Observer e DAO.

# Lista de componentes sugeridos
| Módulo      | Responsabilidade                                                                                                                                                                                              |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Controllers | Módulo que serve para ser chamado pelas rotas e chamar os diferentes Models para realizar transações no banco de dados                                                                                        |
| Middlewares | Módulo onde ficam os diferentes códigos responsáveis por interagir com autenticações e front end                                                                                                              |
| DAO         | Este padrão é responsável por fornecer uma abstração para interagir com a camada de armazenamento de dados (banco de dados, API, etc.), onde será utilizado certamente para armazenar credenciais dos logins. |
| Observer    | Permite a comunicação e sincronização eficiente entre componentes.                                                                                                                                            |


# Diagrama de componentes
## Backend

![BackendToBe](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/c18137c4-f775-42d4-bffe-ab97e472506c)

## Frontend

![FrontEndToBe](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/71afaa4d-592f-454b-a0b1-7cb7001d5b47)



# Diagrama de atividades
O diagrama de atividades tem como objetivo demonstrar as atividades
executadas pelo sistema através de um fluxograma. As sugestões de
alterações são referentes às atividades realizadas "Ações na Tela de Perfil
do Usuário" e "Marcar uma Consulta" nos diagramas abaixo.

## Ações na Tela de Perfil do Usuário
Como alteração do diagrama As-Is, o usuário poderá escolher também
se deseja editar os seus dados do perfil após visualizar o perfil. Caso o
usuário opte por editar perfil ou cancelar agendamento, após concluído
retorna-se para a página anterior. Além disso, seria adicionada a
funcionalidade do usuário ter a opção de retornar à tela inicial caso não
quisesse mais realizar uma das atividades disponíveis no menu do usuário.

![DiagramaAtividadeAcoesPerfilUsuarioToBe drawio](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/bd2d8b6c-93df-406a-8a29-dea865cf7f19)


## Marcar uma Consulta
Como alteração do diagrama As-Is, o usuário poderia buscar um
especialista específico através de uma barra de pesquisa com filtro de busca.

![DiagramaAtividadeMarcarConsulta-ToBe drawio](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/b3cb3b2a-f482-449a-a9a3-1f35d5af8cd4)


