# User Stories Essenciais (MUST) e Cenários BDD

## 1. Cadastro e Aprovação de ONGs

### User Story
**Como ONG, quero cadastrar minha organização para submeter projetos ambientais.**

#### Cenário BDD
```gherkin
Funcionalidade: Cadastro de ONG

  Cenário: ONG realiza cadastro com sucesso
    Dado que acesso a tela de cadastro de ONG
    Quando preencho todos os dados obrigatórios da organização
    E envio o formulário de cadastro
    Então a ONG deve ser registrada com status "Pendente de Aprovação"
    E devo receber uma mensagem informando que o cadastro será avaliado pelo admin
```
---

**Como admin, quero aprovar ou reprovar o cadastro de uma ONG para garantir a legitimidade da instituição.**

#### Cenários BDD
```gherkin
Funcionalidade: Aprovação de cadastro de ONG

  Cenário: Admin aprova o cadastro de uma ONG
    Dado que estou autenticado como admin
    E existe uma ONG cadastrada com status "Pendente de Aprovação"
    Quando acesso a lista de ONGs pendentes
    E aprovo o cadastro da ONG
    Então o status da ONG deve ser alterado para "Aprovada"
    E a ONG deve receber uma notificação de aprovação

  Cenário: Admin reprova o cadastro de uma ONG
    Dado que estou autenticado como admin
    E existe uma ONG cadastrada com status "Pendente de Aprovação"
    Quando acesso a lista de ONGs pendentes
    E reprovo o cadastro da ONG
    Então o status da ONG deve ser alterado para "Reprovada"
    E a ONG deve receber uma notificação de reprovação
```
---

## 2. Cadastro de Usuário e Autenticação

### User Story
**Como usuário, quero me registrar na plataforma para acessar suas funcionalidades.**

#### Cenário BDD
```gherkin
Funcionalidade: Registro de usuário

  Cenário: Usuário realiza registro com sucesso
    Dado que estou na tela de registro de usuário
    Quando informo todos os dados obrigatórios
    E envio o formulário
    Então devo receber uma mensagem de confirmação de registro
    E devo receber um e-mail para ativar minha conta
```
---

**Como usuário, quero autenticar meu acesso para garantir segurança das informações.**

#### Cenário BDD
```gherkin
Funcionalidade: Autenticação de usuário

  Cenário: Usuário realiza login com sucesso
    Dado que sou um usuário registrado e ativado
    Quando informo meu e-mail e senha na tela de login
    E clico em "Entrar"
    Então devo ser autenticado e redirecionado para o painel principal
```
---

## 3. Cadastro de Projeto Ambiental

### User Story
**Como ONG, quero cadastrar um novo projeto ambiental para participar do processo de avaliação.**

#### Cenário BDD
```gherkin
Funcionalidade: Cadastro de projeto ambiental

  Cenário: ONG cadastra um novo projeto ambiental com sucesso
    Dado que estou autenticado como ONG
    E acesso a tela de cadastro de projeto
    Quando preencho os dados obrigatórios do projeto
    E anexo documentos e fotos necessários
    E envio o formulário
    Então o projeto deve ser registrado com status "Pendente de Avaliação"
    E devo ver uma mensagem de confirmação
```
---

## 4. Acompanhamento de Projetos

### User Story
**Como ONG, quero visualizar o status atual dos meus projetos para acompanhar o processo.**

#### Cenário BDD
```gherkin
Funcionalidade: Acompanhamento do status do projeto

  Cenário: ONG visualiza o status de seus projetos
    Dado que estou autenticado como ONG
    Quando acesso a tela de meus projetos
    Então devo ver a lista de todos meus projetos
    E o status atual de cada projeto
```
---

## 5. Avaliação de Projetos

### User Stories
**Como avaliador, quero acessar a lista de projetos pendentes para avaliar e emitir parecer técnico.**

#### Cenário BDD
```gherkin
Funcionalidade: Avaliação de projetos

  Cenário: Avaliador acessa lista de projetos pendentes
    Dado que estou autenticado como avaliador
    Quando acesso a tela de projetos pendentes de avaliação
    Então devo ver a lista de projetos com status "Pendente de Avaliação"
```
---

**Como avaliador, quero anexar recomendações e comentários ao parecer para orientar a ONG.**

#### Cenário BDD
```gherkin
Funcionalidade: Emissão de parecer técnico

  Cenário: Avaliador emite parecer para projeto
    Dado que estou autenticado como avaliador
    E acesso um projeto pendente de avaliação
    Quando preencho o parecer técnico com recomendações e comentários
    E envio o parecer
    Então o projeto deve ser atualizado com o parecer técnico
    E o status deve refletir a situação após a avaliação
```
---

**Como ONG, quero receber o parecer do avaliador para saber se meu projeto foi aprovado ou não.**

#### Cenário BDD
```gherkin
Funcionalidade: Notificação de parecer

  Cenário: ONG recebe parecer de avaliação
    Dado que um avaliador enviou um parecer para meu projeto
    Quando acesso o projeto na plataforma
    Então devo visualizar o parecer técnico enviado pelo avaliador
    E ser notificado por e-mail sobre o resultado da avaliação
```
---

## 6. Notificações

### User Story
**Como ONG, quero receber notificações por e-mail sempre que o status do projeto mudar para acompanhar o andamento.**

#### Cenário BDD
```gherkin
Funcionalidade: Notificações de status de projeto

  Cenário: ONG recebe notificação de mudança de status
    Dado que sou responsável por um projeto ambiental
    Quando o status do meu projeto é alterado (ex: aprovado, reprovado, pendente de complementação)
    Então devo receber uma notificação por e-mail informando a alteração
```
