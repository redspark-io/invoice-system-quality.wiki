
# Detalhamento de História de Usuário


### HU02- Adicionar/Editar Cliente

### Projeto: InVoice System

### Versão :0.1


***


## **Histórico de Alterações**

| **Versão** | **Data** | **Descrição** | **Autor** |
| --- | --- | --- | --- |
| **1.0** | **24/04/2024** | **Criação** | **Alberto/Arthur** |


***


## **Sumário**

###  **1 Descrição da Interface**

1.1 Tela: Cliente

1.2 Modal Adicionar Cliente

1.2.1 Modal Editar Cliente

1.3 Protótipo

1.4 Regras de Apresentação

1.5 Ações na tela principal

1.5.1 Ações tela modal adicionar cliente

1.5.2 Ações tela modal editar cliente


### **2 Detalhamento da História de Usuário**

2.1 Formas de acesso

2.2 Pré- condição

2.3 HU01 Adicionar/Editar Clientes

***


### **1 Descrição da Interface**

1.1 Tela: Cliente

![tela cliente](https://github.com/redspark-io/invoice-system-quality/assets/140550968/163e8312-479f-4da3-bfdb-1441e2690dd9)

***


1.2 Modal Adicionar Cliente

![Add Cliente](https://github.com/redspark-io/invoice-system-quality/assets/140550968/3e62a40e-9b9c-4025-8ccf-c92ad4b0dab5)

1.2.1 Modal Editar Cliente



![edit cliente correto](https://github.com/redspark-io/invoice-system-quality/assets/140550968/fe148bdf-96c9-4d2b-bb49-43af46f7a7ad)

***


**1.3** [**Protótipo**](https://www.figma.com/proto/7E5PhSNkDOULc7ppw1yx3M/InVoice-System?type=design&node-id=454-2722&t=sxh1W44qdHp3sgJX-0&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=548%3A9942)

**1.4 Regras de Apresentação**

**RA1.** A tela principal será apresentada com seguintes campos:

- Procurar por cliente
- Filtrar por Status
- Adicionar Cliente
- Editar

**RA2.** Tela modal será apresentada com seguintes campos:

- Upload do Avatar (logo)
- ID do cliente
- Nome da empresa
- Status
- Salvar 
- Cancelar

***


**1.5 Ações na tela principal clientes**

| **Ação** | **Hint** | **Descrição** |
| --- | --- | --- |
| ![btn_add_cliente](https://github.com/redspark-io/invoice-system-quality/assets/140550968/346176fb-ebf5-4e0f-9102-0d4760b8a1a8) |     | Abre o Modal de cadastro de Cliente |
| ![procurar_por_id](https://github.com/redspark-io/invoice-system-quality/assets/140550968/10bcfd16-0cb2-45ff-9fd2-c12a714ab677) |     | Permite encontrar cliente pelo nome da empresa |
| ![status (1)](https://github.com/redspark-io/invoice-system-quality/assets/140550968/f6f22440-3b0c-4992-a699-5ef076dc3beb) |     | Permite filtrar o cliente pelo status |
| ![editar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/05c3949e-9251-4e78-8f77-145229b996c3) |     | Permite editar um cliente já criado |


**1.5.2 Ações tela modal adicionar clientes**

| **Ação** | **Hint** | **Descrição** |
| --- | --- | --- |
| **![Avatar logo empresa](https://github.com/redspark-io/invoice-system-quality/assets/140550968/c707153c-80b4-4d4d-8c37-144de75a49b4)** | **\-** | Permite adicionar um Avatar (logo) perfil do cliente |
| **![Invoice ID](https://github.com/redspark-io/invoice-system-quality/assets/140550968/75e867f5-dc43-45f3-a491-817371446f66)** | **\-** | Permite adicionar um invoice ID no perfil do cliente |
| ![Nome da empresa](https://github.com/redspark-io/invoice-system-quality/assets/140550968/9a25a874-1746-4c5d-a2d7-d21a8a1c016e) | **\-** | Permite adicionar o nome da empresa |
| **![status (1)](https://github.com/redspark-io/invoice-system-quality/assets/140550968/73f27983-d701-40ee-b37d-3d39f3290276)** | **\-** | Permite selecionar status do cliente |
| **![btn_salvar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/016472f8-e6e1-42d3-8733-61be9853fb57)** | **\-** | Permite salvar cadastro do cliente |
| **![btn_cancelar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/8a36865f-6e40-4260-9651-25f14b12a3f6)** | **\-** | Permite cancelar o cadastro do cliente |

**1.5.2 Ações tela modal editar cliente**

| **Ação** | **Hint** | **Descrição** |
| --- | --- | --- |
| **![Avatar logo empresa feito upload](https://github.com/redspark-io/invoice-system-quality/assets/140550968/6079bfb0-6008-4677-b236-9408cac59e24)** | **\-** | Permite editar um Avatar (logo) perfil do cliente |
| **![campo_invoiceid](https://github.com/redspark-io/invoice-system-quality/assets/140550968/885563f3-edb0-4146-a060-64a743de609a)** | **\-** | Permite editar o invoice ID no perfil do cliente |
| **![campo_nome_empresa](https://github.com/redspark-io/invoice-system-quality/assets/140550968/a6474d9e-3ea3-4d15-b72e-8c4bd6510627)** | **\-** | Permite editar o nome do cliente |
| ![status (1)](https://github.com/redspark-io/invoice-system-quality/assets/140550968/1ee2c534-65e5-4ccb-955c-85a11290e6fd) | **\-** | Permite editar o status do cliente |
| **![btn_salvar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/eb03f42e-9830-4228-a2ff-934177719722)** | **\-** | Permite salvar as alterações do cliente |
| **![btn_cancelar](https://github.com/redspark-io/invoice-system-quality/assets/140550968/41f22702-b85b-4714-9675-8eb0682598ba)** | **\-** | Permite cancelar as alterações do cliente |


***


###  **2 Detalhamento da História de Usuário**

**2.1 Formas de acesso**

- **Home >> Clientes**

**2.2 Pré- condição**

- **O usuário deve estar autenticado e deve possuir permissão para acessar a funcionalidade.**



**2.3 HU01 Adicionar/Editar Clientes**

| **SENDO** um usuário com permissão.<br><br>**EU QUERO** adicionar/editar o perfil de um cliente<br><br>**PARA** adicionar um projeto |
| --- |
| **Critérios de aceite** |


| CA01.Adicionar Sparker | **DADO QUE** o usuário deseja adicionar/editar o perfil de um cliente<br><br>**E** que o usuário acesse a funcionalidade através do caminho de acesso, Home >> Clientes>> Adicionar/Editar Cliente<br><br>**QUANDO** ele preencher o modal de cadastro/edição<br><br>**ENTÃO** o sistema cadastra/edita o novo cliente |
| --- | --- |