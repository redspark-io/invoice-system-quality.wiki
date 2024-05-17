# Detalhamento de História de Usuário

### HU03-Adicionar/Editar -Rate Card

### Projeto: InVoice System

### Versão :0.1

***


## **Histórico de Alterações**

| **Versão** | **Data** | **Descrição** | **Autor** |
| --- | --- | --- | --- |
| **1.0** | **25/04/2024** | **Criação** | **Alberto/Arthur** |
| --- | --- | --- | --- |

***


## **Sumário**

### **1 Descrição da Interface**

1.1 Tela: Rate Card

1.2 Modal Adicionar/Editar Rate Card

1.3 Protótipo

1.4 Regras de Apresentação

1.5 Ações na tela principal rate card

1.5.1 Ações tela modal adicionar rate card

1.5.2 Ações tela modal editar rate card

### **2 Detalhamento da História de Usuário**

2.1 Formas de acesso

2.2 Pré- condição

2.3 HU01 Adicionar/Editar Rate Card
***


### **1 Descrição da Interface**

1.1 Tela: Rate Card

![Tela Rate Card](https://github.com/redspark-io/invoice-system-quality/assets/140550968/dc0d511c-eced-4f1b-b995-713fba0ac74b)

1.2 Modal Adicionar/Editar Rate Card

![modal_criar (1)](https://github.com/redspark-io/invoice-system-quality/assets/140550968/de09e389-2d77-4a31-8565-dd3dd78c1921)

![modal_editar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/0dc29916-935e-4ac1-a99a-5cd3d9e1fd4e)

**1.3** [**Protótipo**](https://www.figma.com/proto/7E5PhSNkDOULc7ppw1yx3M/InVoice-System?type=design&node-id=901-10013&t=bt3NKIlbvDH0qjq0-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=548%3A9942)

**1.4 Regras de Apresentação**

**RA1.** A tela principal será apresentada com seguintes campos:

- Procurar por descrição
- Filtrar por Status
- Adicionar Rate Card
- Editar

**RA2.** Tela modal será apresentada com seguintes campos:

- Descrição
- Início de vigência
- Término de vigência
- Número da proposta
- Status
- Salvar
- Cancelar

***


**1.5 Ações na tela principal** **rate card**

| **Ação** | **Hint** | **Descrição** |
| --- | --- | --- |
| ![add rate card (1)](https://github.com/redspark-io/invoice-system-quality/assets/140550968/33032765-e431-4f36-ae6a-7bb67e1b568b) |     | Abre o Modal de cadastro de Rate Card |
| ![procurar_por_id](https://github.com/redspark-io/invoice-system-quality/assets/140550968/c3dd6938-154a-4b12-84ea-fb45abdcf081) |     | **(falar com a Jade!)** |
| ![status (1)](https://github.com/redspark-io/invoice-system-quality/assets/140550968/281f9634-eedd-405c-8162-093dd45ae235) |     | Permite filtrar o cliente pelo status |
| ![editar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/612547f9-4ed2-4ae8-9119-5ee8bfe0804a) |     | Permite editar um cliente já criado |


**1.5.2 Ações tela modal adicionar rate card**

| **Ação** | **Hint** | **Descrição** |
| --- | --- | --- |
| **![descricao_rate_card](https://github.com/redspark-io/invoice-system-quality/assets/140550968/56cfc9fd-3a4e-48ad-bc3c-ae075d82ad15)** | **\-** | Permite criar uma descrição para rate card |
| **![inicio_vigencia](https://github.com/redspark-io/invoice-system-quality/assets/140550968/1a4840e5-e232-4e68-a901-e6ab99cbb5dc)** | **\-** | Permite adicionar inicio da vigência |
| ![termino_vigencia](https://github.com/redspark-io/invoice-system-quality/assets/140550968/4883de3d-1cbe-4bff-a77e-381e38abd975) | **\-** | Permite adicionar término da vigência |
| ![n da proposta ](https://github.com/redspark-io/invoice-system-quality/assets/140550968/e27a02c0-77dc-4375-8062-7d2e696c1e0f) | **\-** | Permite colocar número da proposta |
| ![Status](https://github.com/redspark-io/invoice-system-quality/assets/140550968/12f5861d-a3e6-4fe1-9c9d-fdf585854705) | **\-** | Permite filtrar o rate card pelo status |
| **![btn_salvar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/4ceae2df-d907-470b-8ffb-033c34b9117d)** | **\-** | Permite salvar cadastro do rate card |
| **![btn_cancelar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/c8382cc8-afa6-4c25-bf34-79522aaa019b)** | **\-** | Permite cancelar o cadastro do rate card |

**1.5.2 Ações tela modal editar rate card**


| **Ação** | **Hint** | **Descrição** |
| --- | --- | --- |
| **![descricao_rate_card](https://github.com/redspark-io/invoice-system-quality/assets/140550968/69072d54-d2e3-41d0-bbff-8a78e4924ed7)** | **\-** | Permite editar a descrição do rate card |
| **![inicio_vigencia](https://github.com/redspark-io/invoice-system-quality/assets/140550968/b0452926-904d-487a-9fd0-f8f565e0d4c6)** | **\-** | Permite editar a data do inicio de vigência |
| ![termino_vigencia](https://github.com/redspark-io/invoice-system-quality/assets/140550968/80061820-46b2-4cee-af3e-06d0867cee13) | **\-** | Permite editar a data término de vigência |
| ![n da proposta ](https://github.com/redspark-io/invoice-system-quality/assets/140550968/f85942d6-160e-45c7-8150-dd11bd663c31) | **\-** | Permite editar número da proposta |
| ![Status](https://github.com/redspark-io/invoice-system-quality/assets/140550968/3e720a4b-7d3d-430d-8e5b-af351fa5cb37) | **\-** | Permite filtrar o rate card pelo status |
| **![btn_salvar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/df285b42-9d92-4676-bfb1-616141290c46)** | **\-** | Permite salvar cadastro do rate card |
| **![btn_cancelar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/f879afcd-86aa-48f6-b47d-4674ba0dea74)** | **\-** | Permite cancelar o cadastro do rate card |


### **2 Detalhamento da História de Usuário**

**2.1 Formas de acesso**

- **Home >> Rate Card**

**2.2 Pré- condição**

- **O usuário deve estar autenticado e deve possuir permissão para acessar a funcionalidade.**
- **O usuário tem que estar com perfil de cliente selecionado.**

**2.3 HU01 Adicionar/Editar Clientes**

| **SENDO** um usuário com permissão<br><br>**EU QUERO** adicionar/editar o perfil de um rate card |
| --- |
| **Critérios de aceite** |


| **CA01.** Adicionar/Editar Rate card | **DADO QUE** o usuário deseja adicionar/editar o perfil de um rate card<br><br>**E** que o usuário acesse a funcionalidade através do caminho de acesso, Home >> Rate Card>> Adicionar/Editar Rate Card<br><br>**QUANDO** ele preencher o modal de cadastro/edição<br><br>**ENTÃO** o sistema cadastra/edita o novo Rate Card |
| --- | --- |
