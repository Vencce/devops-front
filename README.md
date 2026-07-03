# Frontend - Projeto DevOps

## Descrição
Este repositório contém o código-fonte da aplicação Frontend do projeto acadêmico desenvolvido no IFC - Campus Araquari. O sistema foi conteinerizado utilizando Docker e está integrado a uma esteira de CI/CD automatizada com GitHub Actions.

## Tecnologias Utilizadas
* HTML / CSS / JavaScript
* Docker
* GitHub Actions

## Integração Contínua e Entrega Contínua (CI/CD)
A esteira de automação foi configurada para seguir os princípios de integração e entrega contínua. A cada push realizado na branch `main`, o GitHub Actions executa os seguintes passos:
1. Realiza o build de uma nova imagem Docker da aplicação.
2. Faz o push da imagem versionada para o Docker Hub.
3. Acessa o repositório GitOps e atualiza a tag da imagem no manifesto de deployment.
4. O ArgoCD identifica a alteração no repositório e sincroniza o ambiente de produção automaticamente.
