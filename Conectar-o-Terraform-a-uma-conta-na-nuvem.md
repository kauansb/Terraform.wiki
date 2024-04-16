# Conectar o Terraform a uma conta na cloud

## Índice
- [Introdução](#introdução)
- [Pré-requisitos](#pré-requisitos)
- [Configuração na AWS](#configuração-na-aws)
- [Configuração na Azure](#configuração-na-azure)
- [Configuração no Google Cloud](#configuração-no-google-cloud)
- [Referências](#referências)

## Introdução
Este guia oferece instruções sobre como conectar o Terraform a uma conta em uma plataforma de cloud. O guia abrange as configurações necessárias para AWS, Azure e Google Cloud.

## Pré-requisitos
- Ter uma conta ativa na plataforma de cloud que deseja usar.
- Instalar o Terraform seguindo o [guia de instalação](#instalação-e-configuração-do-terraform).

## Configuração na AWS

1. **Obtenha suas credenciais de acesso**: 
    - Faça login no [AWS Management Console](https://aws.amazon.com/pt/console/).
    - Navegue até o [IAM](https://console.aws.amazon.com/iam/) e crie ou obtenha uma chave de acesso (Access Key ID e Secret Access Key).
    
2. **Configure o arquivo `~/.aws/credentials`**:
    - Abra um terminal.
    - Execute o comando:
    ```shell
    aws configure
    ```
    - Forneça as credenciais e informações solicitadas:
        - Access Key ID
        - Secret Access Key
        - Região padrão (por exemplo, "us-east-1")
        - Formato de saída padrão (por exemplo, "json")

3. **Exemplo de configuração Terraform na AWS**:
    - A seguir, um exemplo de um arquivo de configuração Terraform para a AWS:
    ```hcl
    provider "aws" {
      region = "us-east-1"
    }
    
    resource "aws_instance" "example" {
      ami           = "ami-0c55b159cbfafe1f0"
      instance_type = "t2.micro"
    }
    ```

## Configuração na Azure

1. **Obtenha suas credenciais de acesso**:
    - Faça login no [Azure Portal](https://portal.azure.com/).
    - Crie um [Azure Service Principal](https://learn.microsoft.com/azure/active-directory/develop/howto-create-service-principal-portal) para obter suas credenciais.

2. **Configure as variáveis de ambiente**:
    - Exporte as variáveis de ambiente com suas credenciais:
    ```shell
    export ARM_CLIENT_ID="seu_client_id"
    export ARM_CLIENT_SECRET="seu_client_secret"
    export ARM_SUBSCRIPTION_ID="seu_subscription_id"
    export ARM_TENANT_ID="seu_tenant_id"
    ```

3. **Exemplo de configuração Terraform na Azure**:
    - A seguir, um exemplo de um arquivo de configuração Terraform para a Azure:
    ```hcl
    provider "azurerm" {
      features = {}
    }
    
    resource "azurerm_resource_group" "example" {
      name     = "example-resources"
      location = "East US"
    }
    ```

## Configuração no Google Cloud

1. **Obtenha suas credenciais de acesso**:
    - Faça login no [Google Cloud Console](https://console.cloud.google.com/).
    - Crie uma chave de conta de serviço (Service Account Key) em formato JSON.

2. **Configure a variável de ambiente `GOOGLE_APPLICATION_CREDENTIALS`**:
    - Exporte a variável de ambiente para apontar para o arquivo JSON com suas credenciais de conta de serviço:
    ```shell
    export GOOGLE_APPLICATION_CREDENTIALS="/caminho/para/arquivo/credenciais.json"
    ```

3. **Exemplo de configuração Terraform no Google Cloud**:
    - A seguir, um exemplo de um arquivo de configuração Terraform para o Google Cloud:
    ```hcl
    provider "google" {
      region  = "us-east1"
      project = "seu-projeto"
    }
    
    resource "google_compute_instance" "example" {
      name         = "example-instance"
      machine_type = "e2-medium"
      zone         = "us-east1-b"
    }
    ```

## Referências
- [Documentação oficial do Terraform](https://www.terraform.io/docs/)
- [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Azure Provider Documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Google Cloud Provider Documentation](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
