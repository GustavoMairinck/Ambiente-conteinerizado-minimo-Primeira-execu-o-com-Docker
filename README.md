# Atividade Prática com Docker

## Objetivo

Esta atividade teve como objetivo executar um contêiner Docker utilizando a imagem `nginx:alpine`, acessar a aplicação pelo navegador e praticar comandos de gerenciamento de contêineres.

## Execução do contêiner

O contêiner foi criado e iniciado com o seguinte comando:

```bash
docker run -d --name leds-web -p 8080:80 nginx:alpine
```

<img width="959" height="349" alt="Captura de tela 2026-06-12 184900" src="https://github.com/user-attachments/assets/2033d678-691d-4f5c-bddd-7515df077089" />

## Contêiner em execução

Para listar os contêineres em execução, foi utilizado:

```bash
docker ps -a
```

<img width="943" height="132" alt="Captura de tela 2026-06-12 185556" src="https://github.com/user-attachments/assets/818b8a76-8920-4928-ad02-0bd3a76e2898" />

## Aplicação no navegador

A aplicação foi acessada pelo endereço:

```text
http://localhost:8080
```

<img width="1919" height="984" alt="Captura de tela 2026-06-12 191143" src="https://github.com/user-attachments/assets/7b24f3b1-83a6-4e4a-9900-2636cfb01347" />


## Logs do contêiner

Os registros de execução foram consultados com:

```bash
docker logs leds-web
```

<img width="1919" height="614" alt="Captura de tela 2026-06-12 185713" src="https://github.com/user-attachments/assets/6c7be7ec-f631-4c81-a94d-538ebda66304" />

## Parada do contêiner

O contêiner foi interrompido com:

```bash
docker stop leds-web
```

Após a parada, o comando `docker ps -a` foi utilizado para confirmar seu estado.

<img width="1110" height="71" alt="Captura de tela 2026-06-12 185842" src="https://github.com/user-attachments/assets/ce1094b1-6fc0-4c9b-838a-c3c106a292d8" />

## Remoção do contêiner

O contêiner foi removido com:

```bash
docker rm leds-web
```

O comando `docker ps -a` foi executado novamente para confirmar a remoção.

<img width="1101" height="69" alt="Captura de tela 2026-06-12 190129" src="https://github.com/user-attachments/assets/86d7a84d-b419-4f3c-b91d-978a792a5f57" />

## Explicação do comando

O comando utilizado foi:

```bash
docker run -d --name leds-web -p 8080:80 nginx:alpine
```

* `docker run`: cria e inicia um contêiner;

* `-d`: executa o contêiner em segundo plano;
* `--name leds-web`: define o nome do contêiner;
* `-p 8080:80`: direciona a porta `8080` da máquina para a porta `80` do contêiner;
* `nginx:alpine`: imagem utilizada para criar o contêiner.

## Diferença entre imagem e contêiner

Uma **imagem Docker** é um modelo que contém os arquivos, dependências e configurações necessárias para executar uma aplicação. Nesta atividade, foi utilizada a imagem `nginx:alpine`.

Um **contêiner** é uma instância criada a partir de uma imagem. Neste caso, o contêiner recebeu o nome `leds-web`.

A remoção do contêiner não remove automaticamente a imagem utilizada.






![Uploading Captura de tela 2026-06-12 184900.png…]()





