# Projeto Initializer RNP Code Generator

## Estrutura do projeto

Todos os projeto inicializados através do App Starter seguem a mesma estrutura, seja Java ou Kotlin o que garante o funcionamento da CLI.  

## Gitlab 

É feito clone do projeto no site https://gitlab.rnp.br/ 

## Configuração 

Segue passo a passo a configuração dos comandos program arguments
link: https://jam.dev/c/953d6441-1541-4282-a2e1-8078fabca5dc

Segue o caminho da main class :br.rnp.codegenerator.CodeGeneratorApplication


## Comandos 

### Kotlin Init Back


Comando que inicializa projeto:

`init -u -p "C:\pasta-caminho\backend"`

### Kotlin Annotation

Comando que gera novas anotações que devem ser tratadas na geração de arquivos.

`annotation -f -p "C:\pasta-caminho\backend"`


### Kotlin Validate

Comando que valida todas as entidades ,com base na nomenclatura base do projeto.

`validate -p "C:\pasta-caminho\backend"`

### Kotlin Generate Back

Comando Generate gera código de Backend baseado nas anotações declarada nas entidades.

`generate -f -p "C:\pasta-caminho\backend"`

### Kotlin Init Front

Comando init front 
- "u" ou "update" é opcional, caso seja passado a configuração de inicialização do projeto será atualizada.
- "p" ou "path" opcional, caso não seja passado deverá ser buscado na raiz a pasta de entidades.

`init front: init -u -p "C:\pasta-caminho\backend" -fe "C:\pasta-caminho\frontend"`

### Kotlin Generate Front

O commando generate gera os códigos de backend e frontend baseado nas anotações declaradas nas entidades.

- "f" ou "force" é opcional, caso seja passado irá sobrescrever as annotations existentes.
- "p" ou "path" opcional, caso não seja passado deverá ser buscado na raiz a pasta de entidades.

`generate -f -p "C:\pasta-caminho\backend" -pf "C:\pasta-caminho\frontend"`


# Projeto de Frontend


### Configuração de Token e variáveis de ambiente






