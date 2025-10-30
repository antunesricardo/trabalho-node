# trabalho-node

Este é um projeto Node.js baseado no repositório [carlosjaimeandrade/faexpos](https://github.com/carlosjaimeandrade/faexpos). Ele utiliza o framework Express para o servidor, Sequelize como ORM e MySQL para o banco de dados.

## Pré-requisitos

Para executar este projeto, você precisará ter instalado:

*   [Node.js](https://nodejs.org/) (versão 18 ou superior)
*   [pnpm](https://pnpm.io/) (gerenciador de pacotes)
*   Um servidor de banco de dados [MySQL](https://www.mysql.com/) em execução.

## Instalação e Configuração

Siga os passos abaixo para configurar e rodar o projeto em sua máquina local.

### 1. Clonar o Repositório

Como o projeto foi entregue em um arquivo ZIP, descompacte-o em um diretório de sua preferência.

### 2. Instalar Dependências

Navegue até o diretório raiz do projeto (`trabalho-node`) e execute o comando:

```bash
pnpm install
```

### 3. Configuração do Banco de Dados

O projeto utiliza variáveis de ambiente para a configuração do banco de dados.

1.  Crie um arquivo chamado `.env` na raiz do projeto.
2.  Copie o conteúdo do arquivo `.env-exemplo` para o seu novo arquivo `.env`.
3.  Preencha as variáveis com suas credenciais do MySQL.

Exemplo de `.env`:

```
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASS=sua_senha_mysql
DB_NAME=trabalho_node
```

> **Nota:** Certifique-se de que o banco de dados (`trabalho_node` no exemplo) esteja criado no seu servidor MySQL. O Sequelize cuidará da criação das tabelas.

## Executando o Projeto

Para iniciar o servidor em modo de desenvolvimento com `nodemon` (ou equivalente via `--watch`), use o script `dev`:

```bash
pnpm dev
```

O servidor estará rodando em `http://localhost:3000` (ou na porta que você configurou no `.env`).

## Scripts Disponíveis

*   `pnpm dev`: Inicia o servidor em modo de desenvolvimento com *hot-reloading*.
*   `pnpm db`: Executa o script de sincronização do banco de dados (o mesmo que é executado na inicialização do servidor).
*   `pnpm test`: Script de teste (atualmente não implementado).
