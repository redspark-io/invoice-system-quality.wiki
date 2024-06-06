
## Resumo do Testes

Feito teste manual com comportamento de adicionar/editar cliente preencher o campos devidamente corretos ,salvando modal o cadastro aparece na página conforme video abaixo
---
## Resultados

Segue a evidência no link :https://jam.dev/c/d19f76f9-33f6-43b4-958d-95342c805ca1

**Verificado em  ambiente local de FE em DEV**


# FE

# June 05, 2024

## Feedback de Desenvolvimento

O comportamento relatado acontecia ao recuperar dados por chamada da API, uma vez que havia uma chamada paginada para um contexto da interface do usuário não-paginada. Nesse caso, como não foi passado nenhum parecer sobre o uso de tabelas paginadas no projeto, foi alterado o tipo de chamada da API, de forma que não haja tal parâmetro de busca. Com essa alteração, todos os dados serão exibidos na tabela.