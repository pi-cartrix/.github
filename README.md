[README.md](https://github.com/user-attachments/files/33385768/README.md)
<div align= "center">

# Projeto **"Cartrix"**

![Diagrama-de-classes](images/logo_dark.jpeg)

**Autores:**

[Arthur Cabral](https://github.com/Abcabral) e [Gabriel Campanhã](https://github.com/GabrielCampas)

</div>

<hr>

# Sumário:

- [Objetivo](#objetivo)
- [Metodologias](#metodologias)
- [Requisitos](#requisitos-do-projeto)
  - [Requisitos Funcionais](#requisitos-funcionais)
  - [Requisitos Não-Funcionais](#requisitos-nao-funcionais)
- [Estudo de Viabilidade](#estudo-de-viabilidade-do-projeto)
  - [Viabilidade Técnica](#1-viabilidade-técnica)
  - [Viabilidade Financeira](#2-viabilidade-financeira)
  - [Viabilidade Operacional](#3-viabilidade-operacional)
  - [Viabilidade de Mercado](#4-viabilidade-de-mercado)
- [Regras de Negócio](#regras-de-negócio)
- [Diagramas UML](#diagramas-uml)
  - [Diagrama de Casos de Uso](#-diagrama-de-casos-de-uso)
  - [Diagrama de Classes](#-diagrama-de-classes)
- [Design](#design-do-projeto)
  - [Paleta de Cores](#-paleta-de-cores)
  - [Tipografia](#-tipografia)
- [Referências e Fontes](#referências-e-fontes-utilizadas)

<hr>

<div align="center">

# **Objetivo**

O projeto Cartrix tem como objetivo desenvolver um sistema web para o gerenciamento e acompanhamento de frotas de veículos, visando facilitar o controle das informações e auxiliar na organização das atividades relacionadas à manutenção e conservação dos veículos de uma empresa.

A plataforma busca centralizar informações como dados cadastrais dos veículos, quilometragem, condições de uso, danos identificados e histórico de revisões, permitindo que os usuários realizem consultas e atualizações de maneira prática e organizada.

Além disso, o sistema pretende contribuir para o planejamento das manutenções preventivas e corretivas, proporcionando maior controle sobre a disponibilidade dos veículos e auxiliando na redução de falhas decorrentes da falta de acompanhamento.

O projeto tem como público-alvo principalmente pequenas e médias empresas que necessitam de uma solução acessível e simplificada para administrar suas frotas, sem depender de sistemas complexos de gestão empresarial.

</div>

<div align="left">

# **Metodologias**

O desenvolvimento do Cartrix será realizado de maneira incremental, dividido em etapas que permitem organizar as atividades e acompanhar a evolução do projeto.

Inicialmente, será realizado o levantamento e a análise dos requisitos funcionais e não funcionais, identificando as necessidades dos usuários e as principais funcionalidades que deverão ser implementadas.

Em seguida, serão elaborados os diagramas UML e os protótipos das interfaces, utilizando ferramentas de modelagem e design para estruturar as funcionalidades e definir a experiência de utilização do sistema.

Durante a implementação, serão utilizadas tecnologias de desenvolvimento web e ferramentas de controle de versão, permitindo a organização do código-fonte e a colaboração entre os integrantes da equipe.

O desenvolvimento será dividido nas seguintes etapas:

- **Levantamento de requisitos:** identificação e documentação das necessidades e funcionalidades do sistema.
- **Modelagem do sistema:** elaboração dos diagramas UML e definição da estrutura da aplicação e do banco de dados.
- **Prototipação:** criação dos wireframes e protótipos das interfaces.
- **Implementação:** desenvolvimento das funcionalidades, interfaces e integração com o banco de dados.
- **Testes e validação:** verificação do funcionamento das funcionalidades e identificação de possíveis falhas.
- **Documentação:** registro das características, funcionalidades e decisões técnicas do projeto.

A equipe utilizará o Git e o GitHub para o controle de versão e compartilhamento do código-fonte, facilitando o desenvolvimento colaborativo e o acompanhamento das alterações realizadas.

</div>
<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>

<hr>

# **Requisitos do Projeto.**
## Requisitos Funcionais

### RF01 – Realizar cadastros
O sistema deve permitir que os usuários realizem o cadastro de **Veículos**.

- Marca
- Modelo
- Placa
- Chassi
- Quilometragem
- Status
- Danos

### RF02 – Realizar logins
O sistema deve permitir guardar informações dos usuários e utilizá-las para realizar o login dos mesmos.

- CNPJ
- Senha
- Email

### RF03 – Visualizar veículos
A página inicial deve exibir ao usuário a **lista de veículos** na frota da empresa e seus respectivos status.

### RF04 – Registrar revisões
O sistema deve permitir que os usuários registrem **revisões dos veículos**.

- Data da revisão
- Quilometragem
- Tipo de revisão
- Descrição
- Peças substituídas
- Valor
- Responsável

### RF05 – Consultar histórico de revisões
O sistema deve permitir que os usuários consultem o **histórico de revisões de cada veículo**.

- Data
- Tipo de revisão
- Quilometragem
- Descrição
- Responsável

### RF06 – Atualizar dados dos veículos
O sistema deve permitir que os usuários autorizados **alterem os dados cadastrados dos veículos**.

- Modelo
- Placa
- Quilometragem
- Status
- Danos

### RF07 – Registrar danos
O sistema deve permitir que os usuários registrem **danos identificados nos veículos**.

- Descrição do dano
- Data
- Gravidade
- Localização do dano
- Observações

### RF08 – Atualizar status dos veículos
O sistema deve permitir que os usuários **alterem o status dos veículos**.

- Disponível
- Em revisão
- Danificado
- Em manutenção
- Indisponível

### RF11 – Pesquisar veículos
O sistema deve permitir que os usuários **pesquisem veículos cadastrados**.

- Placa
- Marca
- Modelo
- Status
- Chassi

### RF12 – Filtrar veículos por status
O sistema deve permitir que os usuários **filtrem a lista de veículos** de acordo com seu status.

- Disponível
- Em revisão
- Danificado
- Em manutenção
- Indisponível

<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>

## Requisitos Nao Funcionais

### RNF01 – Desempenho
O sistema deve apresentar as páginas e informações solicitadas pelos usuários em um **tempo adequado**, evitando atrasos durante consultas, cadastros e atualizações.

### RNF02 – Disponibilidade
O sistema deve permanecer **disponível durante o horário de funcionamento da empresa**, permitindo o acesso às funcionalidades de gerenciamento da frota.

### RNF03 – Usabilidade
O sistema deve possuir uma **interface simples e intuitiva**, permitindo que os usuários realizem cadastros, consultas e registros de revisões sem dificuldades.

### RNF04 – Compatibilidade
O sistema deve ser compatível com os **principais navegadores web**.

- Google Chrome
- Mozilla Firefox
- Microsoft Edge

### RNF05 – Responsividade
O sistema deve possuir uma **interface responsiva**, adaptando-se adequadamente a diferentes tamanhos de tela.

- Computadores
- Tablets
- Celulares

### RNF06 – Integridade dos dados
O sistema deve garantir a **integridade e consistência das informações** cadastradas, evitando:

- Registros incompletos
- Registros duplicados
- Informações inconsistentes

### RNF07 – Manutenibilidade
O sistema deve possuir uma **estrutura organizada e modular**, facilitando a realização de:

- Correções
- Atualizações
- Futuras implementaçõess.

<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>

<hr>

# Estudo de Viabilidade do Projeto.

## 1. Viabilidade Técnica.

Projeto viável, com tecnologias gratuitas open source que suprem todas as necessidades.

## 2. Viabilidade Financeira.

Projeto viável, com médio ou pouco investimento.

## 3. Viabilidade Operacional.

Projeto viável, que visa melhorar o controle interno de empresas relacionadas a veículos

## 4. Viabilidade de Mercado.

Projeto viável considerando seu uso por empresas menores, visto que as mais consolidadas ja possuem grande parte dessas funcionalidades em seus ERP

<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>

<hr>

# **Regras de Negócio.**

## – Modelo de negócio Canvas

![ModeloCanvas](images/)

<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>

<hr>

# **Diagramas UML.**

## – Diagrama de Casos de Uso

![Casos-de-uso](images/casos_de_uso.png)

## – Diagrama de Classes

![Diagrama-de-classes](images/Diagrama_classes.png)

<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>

# **Design do Projeto.**

## – Paleta de cores:

|           | Nome             | Código HEX | Preview |
|----------:|------------------|------------|---------|
| **Cor 1** | Vermelho         | #e22718    | ![#e22718](https://singlecolorimage.com/get/e22718/30x30) |
| **Cor 2** | Cinza escuro     | #262626    | ![#262626](https://singlecolorimage.com/get/262626/30x30) |
| **Cor 3** | Azul             | #1c69d4    | ![#1c69d4](https://singlecolorimage.com/get/1c69d4/30x30) |
| **Cor 4** | Cinza            | #6b6b6b    | ![#6b6b6b](https://singlecolorimage.com/get/6b6b6b/30x30) |

## – Tipografia:

O projeto Cartrix utiliza duas famílias tipográficas para garantir uma identidade visual consistente, moderna e de fácil leitura.

| Fonte | Utilização | Estilo |
|-------|------------|--------|
| **Inter** | Títulos, cabeçalhos e elementos de destaque | Bold (700) |
| **Open Sans** | Textos, descrições, formulários e conteúdos gerais | Regular (400) |

### – Exemplos:

**Inter Bold**

# Cartrix
## Gerenciamento de Frotas
### Controle e organização de veículos

**Open Sans**

O Cartrix é uma plataforma desenvolvida para facilitar o gerenciamento de frotas, permitindo o acompanhamento de veículos, revisões e manutenções de maneira simples e organizada.


<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>

<hr>

# **Referências e Fontes Utilizadas:**

- BRASIL. Lei Geral de Proteção de Dados (LGPD): Lei nº 13.709, de 14 de agosto de 2018.

- SEBRAE. Disponível em <https://canvas-apps.pr.sebrae.com.br>.

<div align= "end">

[Voltar ao sumário ↑](#sumário)

</div>
