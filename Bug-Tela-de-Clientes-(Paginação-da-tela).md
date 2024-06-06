
## Resumo do Testes

Feito teste manual com comportamento de adicionar/editar cliente preencher o campos devidamente corretos ,salvando modal o cadastro aparece na página conforme video abaixo
---
## Resultados

Tela de Cliente, Adicionar Cliente abertura do Modal
![Image](https://github.com/redspark-io/invoice-system-frontend/assets/140550968/a3d2daa9-e17d-4fdc-b29d-71af9fe8d4e2)


Preenchimento Modal
![Image](https://github.com/redspark-io/invoice-system-frontend/assets/140550968/e8c8cbe3-3049-409e-bbfe-0f6de1c77591)


Cliente devidamente cadastrado 
![Image](https://github.com/redspark-io/invoice-system-frontend/assets/140550968/0746656e-b926-4412-a9a5-9389e51b377d)

Segue a evidência no link :https://jam.dev/c/d19f76f9-33f6-43b4-958d-95342c805ca1

**Verificado em  ambiente local de FE em DEV**


# FE

# June 05, 2024

## Feedback de Desenvolvimento

O comportamento relatado acontecia ao recuperar dados por chamada da API, uma vez que havia uma chamada paginada para um contexto da interface do usuário não-paginada. Nesse caso, como não foi passado nenhum parecer sobre o uso de tabelas paginadas no projeto, foi alterado o tipo de chamada da API, de forma que não haja tal parâmetro de busca. Com essa alteração, todos os dados serão exibidos na tabela.