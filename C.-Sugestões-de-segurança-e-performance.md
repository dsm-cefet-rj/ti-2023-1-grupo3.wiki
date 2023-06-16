# Segurança

## Requisitos

*** Vocês identificaram os recursos confidenciais contidos no sistema?**

R: No momento, a aplicação ainda não possui nenhum tipo de login para que cada usuário possua uma senha de acesso. O grupo pretende realizar isso ainda na parte do backend que está incompleto, mas não sabe se conseguirá usar a autenticação jwt pra gerar um token no server side.

Sugestão: Finalizar o backend pelo menos com a arquitetura BASIC para possuir um tipo de login, caso não consiga finalizar a implementação da autenticação jwt.


*** Vocês identificaram os conjuntos de entidades (principais) que precisam ter acesso a esses recursos?**

R: Sim, o grupo identificou que apenas a entidade usuário possuirá acesso a esse recurso por meio da sua senha de acesso que será implementada.

Sugestão: No caso da aplicação do grupo, como existe o usuário principal que será o paciente, não vejo a necessidade de outras entidades precisarem de acesso a esse recurso. Sem sugestões.


*** Vocês identificaram as necessidades do sistema para garantias de integridade da informação?**

R: Sim, cada usuário tem sua conta, por meio disso ele não conseguirá ter acesso a nenhuma informação além da sua própria conta.

Sugestão: adicionar jwt para gerar token de autenticação e garantir maior integridade.


*** Vocês identificaram as necessidades de disponibilidade do sistema?**

R: Não foi discutido especificamente, mas foi pensado para funcionar plenamente durante horário comercial (8h – 20h) devido ao o que aplicativo deve entregar.

Sugestão: Fazer o sistema funcionar 24h por dia, pois como é uma aplicação que de certa promete entregar ao usuário funcionalidades como checar agendamentos,, não faz sentido funcionar somente em horários definidos do dia.


*** Existe uma política de segurança, incluindo controle de acesso e necessidades de integridade da informação?**

R: Login, porém ainda sem funcionamento completo

Sugestão: Incluir autenticação jwt para proteger a senha do usuário de acesso ao sistema e privar as rotas necessárias.


*** A política de segurança é o mais simples possível? Dá para simplificar?**

R: Sim, pois o aplicativo possui a política de segurança mais simples que existe, no caso o login. Não daria, por já utilizar somente o login sem nenhum tipo de autenticação como jwt ou Passport.js.

Sugestão: Para a simplificação, o login propriamente dito, apesar de mais simples não é a tecnologia mais segura para se utilizar. Poderiam ter utilizado o Passport.js, que é bastante utilizado para criar o sistema de segurança do projeto e possui um fácil uso.


*** Vocês trabalharam com um modelo de ameaça formal para identificar os riscos de segurança? Ou apenas decidiram as regras de segurança improvisadamente conforme foi desenvolvido o projeto?**

R: Não, o grupo foi decidindo as regras a partir que surgiram as necessidades durante o desenvolvimento do projeto.

Sugestão: O grupo poderia realizar um modelo de ameaças com o intuito de analisar possíveis ameaças para alguns recursos, como, acessar tarefas restritas e obter login de acesso

*** Vocês revisaram seus requisitos de segurança com especialistas externos?**

R: Sim, o professor Diogo ensinou a equipe de PSW a utilizar autenticação jwt e com a equipe de arquitetura e padrões.

## Arquitetura

*** Vocês abordaram cada ameaça identificada no modelo de ameaça da maneira necessária? (Caso tenha feito um modelo de ameaça)**

R: Não foi realizado nenhum tipo modelo de ameaça.

Sugestão: Não havia um modelo de ameaças. Os desenvolvedores da aplicação devem verificar esse modelo e implementar as políticas de segurança conforme as necessidades da aplicação



# Performance