# Arquitetura sugerida

# Padrões sugeridos

Como só existe o Frontend, não tem muitas maneiras de se aplicar um padrão de software para facilitar e descomplicar o código.

## Observer

Define uma dependência um para muitos entre objetos, de modo que quando um objeto muda de estado, todos os seus dependentes são notificados e atualizados automaticamente.
Permite a comunicação e sincronização eficiente entre componentes.
Será útil para atualizar componentes da interface do usuário quando o estado subjacente é alterado.

Iremos trazer sugestões também para padrões de software úteis no desenvolvimento do backend, caso aplicável.

## DAO (Data Access Object):

Separa a lógica de acesso aos dados do restante da aplicação.
Fornece uma abstração para interagir com a camada de armazenamento de dados (banco de dados, API, etc.), onde será utilizado certamente para armazenar credenciais dos logins.
Simplifica a manipulação e recuperação de dados, permitindo a reutilização do código.


## Proxy

Fornece um objeto intermediário para controlar o acesso a outro objeto.
Permite adicionar funcionalidades extras, como controle de acesso, validações ou caching, sem modificar o objeto real.
Ajuda a melhorar a segurança, desempenho e modularidade do sistema.



# Organização sugerida

# Diagrama de componentes
![BackendToBe](https://github.com/dsm-cefet-rj/ti-2023-1-grupo3/assets/72893497/578737b4-b606-4305-9ad7-7047568f4282)


# Diagrama de atividades
