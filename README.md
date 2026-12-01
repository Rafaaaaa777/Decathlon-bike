# Decathlon Bike — Automação de publicação de arquivos

Repositório de estudo de automação com GitHub Actions. O workflow acompanha alterações na branch principal e envia um arquivo de imagem para um servidor remoto utilizando SCP.

## Fluxo automatizado

1. Uma alteração é enviada para a branch `main`.
2. O GitHub Actions inicia o workflow definido em `main.yml`.
3. O runner prepara o arquivo de imagem.
4. A action SCP envia o arquivo para o diretório configurado no servidor.

## Tecnologias

- GitHub Actions
- YAML
- SCP
- SSH
- GitHub Actions Secrets

## Configuração necessária

O workflow espera que as seguintes credenciais estejam cadastradas como **Actions secrets** no repositório:

| Secret | Finalidade |
| --- | --- |
| `SCP_HOST` | Endereço do servidor |
| `SCP_USERNAME` | Usuário SSH |
| `SCP_PRIVATE_KEY` | Chave privada SSH |
| `SCP_PORT` | Porta SSH |

Não coloque chaves privadas, senhas ou outros dados de acesso diretamente nos arquivos do repositório.

## Objetivo

Praticar pipelines de CI/CD, gerenciamento de secrets e transferência automatizada de arquivos para ambientes remotos.
