# Instalação projeto

## Backend
### Pré requisitos:

Possuir o docker instalado

1.  Iniciar o container docker

a) remover containers

No diretório: qualquer
Executar os comandos:
docker kill $(docker ps -q)
docker rm $(docker ps -a -q)

b) iniciar container da api

No diretório: portal-colaborativo
Executar o comando: docker-compose up -d --build

2.  Aceder ao container backend-app

No diretório: qualquer
Executar o comando: docker exec -it backend-app bash

3.  Realizar instalações necessárias dentro do container

No diretório: /home/source/main
Executar o comando: 

a) composer install 
b) cp .env.example .env
c) php artisan key:generate

4.  Configurar database
No diretório portal-colaborativo localize o ficheiro ".env" (o mesmo foi criado no passo 3.b)

a)  - substitua o seguinte conteúdo:

        DB_CONNECTION=mysql
        DB_HOST=127.0.0.1
        DB_PORT=3306
        DB_DATABASE=laravel
        DB_USERNAME=root
        DB_PASSWORD=

    - por este conteúdo:

        DB_CONNECTION=oracle
        DB_HOST=192.168.80.41
        DB_PORT=1521
        DB_DATABASE=orcl
        DB_USERNAME=crhonusjt
        DB_PASSWORD=sutcatnoc

b) Teste a conexão com o database oracle
    - Na imagem do backend-app (passo 2)

    Executar os comandos: 
    b.1) php artisan cache:clear
    b.2) php artisan tinker
    b.3) DB::connection()->getPdo();

    - Caso obtenha o seguinte retorno a sua conexão oracle foi realizada com sucesso: 

    = Yajra\Pdo\Oci8 {#4820
        inTransaction: false,
        attributes: {
        CASE: LOWER,
        ERRMODE: EXCEPTION,
        TIMEOUT: null,
        PREFETCH: null,
        AUTOCOMMIT: null,
        PERSISTENT: null,
        DRIVER_NAME: "oci8",
        SERVER_INFO: null,
        ORACLE_NULLS: NATURAL,
        CLIENT_VERSION: null,
        SERVER_VERSION: null,
        STATEMENT_CLASS: null,
        EMULATE_PREPARES: null,
        CONNECTION_STATUS: null,
        STRINGIFY_FETCHES: null,
        DEFAULT_FETCH_MODE: null,
        },
    }

5.  Sair do container

No diretório: /home/source/main
Executar o comando: exit

### Observações: 
1.  usar esse esquema até ser criado o específico para o projeto.
2.  é possível que seja necessário alterar as permissões para a pasta do projeto:
        No diretório: backend
        Executar o comando: sudo chmod -R 777 portal-colaborativo/*
3.  erro:
    file_put_contents(/home/source/main/storage/framework/sessions/iwbACivRIM1v1duryyn8QYQDcGV9n4IuD3BjYCxy): Failed to open stream: Permission denied

    Solução:  Na imagem do backend-app (passo 2)
    chmod -R gu+w storage 
    chmod -R guo+w storage 
    php artisan cache:clear
4. a api laravel estará disponível na porta 8000
## Frontend 

### Pré requisitos

NodeJs com versão superior  a 14

1. instalar a pasta nodeModules 
        No diretório: frontend
        Executar o comando: npm install