# 🖥️ Sistema HelpDesk TI — Ambiente Docker

Sistema web de abertura e controle de chamados técnicos desenvolvido em **PHP 8.2** e **MySQL 8.0**, implantado e orquestrado em contêineres isolados com **Docker** e **Docker Compose**.

## 🛠️ Tecnologias Utilizadas
- **PHP 8.2** com servidor **Apache**
- **MySQL 8.0**
- **Docker** & **Docker Compose**

## 📁 Estrutura do Projeto
- `Dockerfile`: Configuração da imagem PHP + Apache e instalação das extensões `pdo_mysql` e `mysqli`.
- `docker-compose.yml`: Orquestração dos serviços `web` (porta `8080`) e `db` (MySQL `8.0` com volume persistente).
- `banco.sql`: Script SQL para criação automática da tabela `chamados` e carga inicial de dados.
- `config.php`: Arquivo de conexão PDO apontando para o serviço `db` do Docker.
- `index.php`: Interface de cadastro e listagem dos chamados técnicos.

## 🐳 Como Executar o Projeto

### Pré-requisitos
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado e em execução.
- Certifique-se de parar serviços locais (como **XAMPP** ou **Laragon**) e derrubar outros contêineres ativos para evitar conflito na porta `8080`.

### Passo a passo:
1. Clone este repositório para a sua máquina:
   ```bash
   git clone [https://github.com/SEU-USUARIO/projeto-helpdesk-docker.git](https://github.com/SEU-USUARIO/projeto-helpdesk-docker.git)
