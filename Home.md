# Instalação e Configuração do Terraform

## Índice
- [Introdução](#introdução)
- [Pré-requisitos](#pré-requisitos)
- [Instalação no Windows](#instalação-no-windows)
- [Instalação no Linux](#instalação-no-linux)
- [Configuração](#configuração)
- [Uso Básico](#uso-básico)
- [Referências](#referências)

## Introdução
Terraform é uma ferramenta de infraestrutura como código (IaC) que permite definir e provisionar infraestrutura de forma declarativa. Este guia aborda como instalar e configurar o Terraform em máquinas Windows e Linux.

## Pré-requisitos
- Acesso à internet para baixar o Terraform.
- Permissões administrativas na máquina para instalar o Terraform.

## Instalação no Windows
1. Acesse o site oficial do [Terraform](https://www.terraform.io/downloads).
2. Na seção de download, selecione a versão apropriada para Windows e faça o download do arquivo ZIP.
3. Após o download, extraia o conteúdo do arquivo ZIP em uma pasta de sua escolha.
4. Adicione o diretório onde você extraiu o Terraform à variável de ambiente `PATH`. Você pode fazer isso seguindo os passos abaixo:
    - Abra o menu iniciar e procure por "Editar variáveis de ambiente do sistema".
    - Clique em "Variáveis de ambiente".
    - Na seção "Variáveis do sistema", localize a variável `PATH` e clique em "Editar".
    - Adicione o caminho para o diretório onde o Terraform está localizado e clique em "OK".
5. Para verificar se a instalação foi bem-sucedida, abra um terminal (Prompt de Comando ou PowerShell) e execute o comando:
    ```shell
    terraform version
    ```

## Instalação no Linux
1. Acesse o site oficial do [Terraform](https://www.terraform.io/downloads).
2. Na seção de download, selecione a versão apropriada para Linux e faça o download do arquivo ZIP.
3. Após o download, extraia o conteúdo do arquivo ZIP com o comando:
    ```shell
    unzip terraform_*.zip
    ```
4. Mova o arquivo executável do Terraform para um diretório que esteja no seu `PATH`. Por exemplo:
    ```shell
    sudo mv terraform /usr/local/bin/
    ```
5. Para verificar se a instalação foi bem-sucedida, execute o seguinte comando no terminal:
    ```shell
    terraform version
    ```

## Configuração
1. Crie um diretório para o seu projeto Terraform.
2. Dentro do diretório, crie um arquivo com extensão `.tf` para definir sua infraestrutura.
3. Utilize o Terraform para iniciar e gerenciar sua infraestrutura com os seguintes comandos básicos:
    - `terraform init`: Inicializa o diretório com arquivos Terraform.
    - `terraform plan`: Mostra o plano de execução para sua infraestrutura.
    - `terraform apply`: Aplica as mudanças à infraestrutura.
    - `terraform destroy`: Remove a infraestrutura criada.

## Uso Básico
- Os arquivos Terraform usam a extensão `.tf`.
- Defina os recursos e a infraestrutura em seus arquivos `.tf`.
- Utilize `terraform init` para inicializar o projeto.
- Utilize `terraform plan` para visualizar as alterações planejadas.
- Utilize `terraform apply` para aplicar as alterações.
- Utilize `terraform destroy` para destruir a infraestrutura.

## Referências
- [Documentação oficial do Terraform](https://www.terraform.io/docs/index.html)
- [Downloads do Terraform](https://www.terraform.io/downloads)

