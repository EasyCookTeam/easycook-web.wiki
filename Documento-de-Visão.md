### 1 - Introdução

Esse documento tem por objetivo apresentar o contexto de forma mais detalhada, abordando pontos mais específicos do projeto _EasyCook_. Entre esses pontos estão as necessidades, características e requisitos funcionais do projeto, além de apresentar a descrição de todos os envolvidos e suas principais necessidades.

### 2 - Problema

Esse tópico apresentará de forma detalhada o problema a ser solucionado, bem como o diagrama de causa-efeito e a sentença de posição do produto. A principal função dessa seção é explicar a motivação por trás do projeto.

#### 2.1 - Descrição do problema

Foi utilizado um _framework_ de descrição de problemas para apresentar de forma mais intuitiva, objetiva e organizada o problema.

|   |   |
| :---: |:---|
| **O problema:**| Não conseguir cozinhar|
| **Afeta:**| Pessoas que querem fazer receitas mas não fazem ideia de por onde começar|
| **Cujo impacto é:**| Prejuízo na saúde das pessoas que acabam tendendo a consumir _fast-food_ ou alimentos instantâneos, com muitos elementos nocivos à saúde.|
| **Uma solução bem sucedida seria:**| Um sistema que auxiliasse a pessoa a elaborar um prato com os ingredientes disponíveis em sua casa, diferente de outras opções que apenas listam as receitas.|

#### 2.2 - Diagrama de causa-efeito

O diagrama de causa-efeito, também conhecido como _fishbone_, apresenta as principais causas que levam ao problema. A figura abaixo apresenta as causas e o problema principal que levam ao _EasyCook_.

![](https://github.com/EasyCookTeam/EasyCook-web/wiki/images/fishbone.png)

Figura 1 - _Fishbone_. Fonte: Autores.

#### 2.3 - Sentença de posição do produto

Nesse item é apresentado o objetivo principal do _EasyCook_ e sua importância para seus usuários. Além disso, é apresentada uma breve comparação com outra ferramenta que pode ser considerada uma concorrente.

|   |   |
| :---|:---|
| **Para** | Pessoas que não sabem cozinhar ou com pouca experiência na cozinha |
| **Que** | Tem vontade de preparar novas receitas, mas não sabem o que preparar com os alimentos que possuem |
| **O** | _EasyCook_ |
| **Que** | Auxilia na busca por receitas com os ingredientes disponíveis em casa |
| **Ao contrário do** | [Tudo Gostoso](http://www.tudogostoso.com.br/) |
| **O nosso produto** | Não se limita a ser apenas uma base de dados de receitas. |

### 3 - Descrição dos Envolvidos e Usuários

Essa seção apresenta quem são os _stakeholders_ do projeto, os tipos de usuários e as características e necessidades de ambos.

#### 3.1 - Descrição dos _Stakeholders_

Esse tópico apresenta uma tabela com a descrição de todos os _stakeholders_, isso é, todos os envolvidos no projeto.

| Responsabilidades| Descrição| Nome|
|:---:|:---:|:---:|
| Desenvolvedor| Responsável por desenvolver e testar o sistema de acordo com as regras predefinidas | Augusto V., João E., Leonardo C., Lucas R., Matheus R. e Sannya A. |
| Gerente de projeto| Responsável por gerenciar a equipe, analisar a qualidade dos artefatos elaborados e realizar a integração entre todos os _stakeholders_ | Leonardo C. |
| Revisor| Responsável por avaliar os artefatos produzidos durante o projeto, dando um _feedback_ para os desenvolvedores e o gerente, deste modo, auxiliando na manutenção da qualidade dos artefatos gerados | Lucas R. |

#### 3.2 - Descrição dos usuários

A tabela abaixo determina as principais responsabilidades de cada usuário.

| Nome| Descrição| Responsabilidades|
|:---:|:---:|:---:|
| Usuário registrado| Usuário que possui cadastro e realizou _login_ na aplicação| É responsável por pesquisar receitas disponíveis na aplicação, avalia-las e inserir novas receitas|
| Usuário não-registrado| Usuário que não possui cadastro na aplicação| É responsável por pesquisar receitas disponíveis na aplicação|
| Administrador| Administrador da aplicação| É responsável por manter a integridade dos dados fornecidos pelos usuários registrados|

### 4 - Visão Geral do Produto

O _EasyCook_ é uma aplicação que tem por objetivo facilitar o acesso a receitas, e seu compartilhamento, tendo como diferencial a possibilidade de busca de receitas através dos ingredientes disponíveis no momento.

### 5 - Requisitos

#### 5.1 - Funcionais

| Identificador da Característica | Identificador do Requisito | Descrição                                                                                                                                                                                                                        |
|---------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CR01                            | RF01                    RF02                   RF03                  RF04        | O sistema deverá permitir a criação de um perfil                                O sistema deverá permitir a edição de um perfil                             O sistema deverá permitir a visualização de um perfil           
               O sistema deverá permitir a exclusão de um perfil                      |
| CR02                            | RF05  RF06  RF07  RF08     | O sistema deverá permitir a inserção de um ingrediente  O sistema deverá permitir a edição de um ingrediente  O sistema deverá permitir a visualização de um ingrediente  O sistema deverá permitir a exclusão de um ingrediente |
| CR03                            | RF09                       | O sistema deverá permitir a pesquisa de receitas através da seleção de ingredientes                                                                                                                                              |
| CR04                            | RF10  RF11  RF12  RF13     | O sistema deverá permitir a inserção de uma receita  O sistema deverá permitir a edição de uma receita   O sistema deverá permitir a visualização de uma receita  O sistema deverá permitir a exclusão de uma receita            |
| CR05                            | RF14  RF15  RF16  RF17     | O sistema deverá permitir a inserção de uma lista  O sistema deverá permitir a edição de uma lista  O sistema deverá permitir a visualização de uma lista  O sistema deverá permitir a exclusão de uma lista                     |

#### 5.2 - Não-funcionais

| Identificador do Requisito | Categoria | Descrição |
|:---:|:---:|:---:|
| RNF01| Segurança | O sistema deverá fornecer o acesso dos usuários a seus respectivos tipos de perfis, apenas mediante apresentação de login e senha corretos|
| RNF02 | Usabilidade | O sistema deverá fornecer retorno às ações dos usuários, por meio da exibição de mensagens explicativas |
