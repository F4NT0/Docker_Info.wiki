[Retornar](home)
|---|

# Mexendo com containers no Docker

O Docker oferece um leque de opções que o deixa bem interativo com containers

Eis alguns comandos e informações para se mexer com os Containers

* [_`docker ps`_](): comando que **verifica se tem um container em execução**, apresentando seu ID
* [_`docker stats ID`_](): comando que informa o **tempo de execução,consumo de um container** pelo seu ID(só precisa das 4 primeiras posições do ID)
* [_`docker images`_](): comando que **apresenta todas as imagens baixadas** no seu sistema pelo docker
* [_`docker rm ID`_](): comando para **deletar uma imagem de seu sistema** pelas 4 primeiras posições do ID dela
 
# Baixando Imagens e iniciando um Container

Comando para baixar e iniciar um Container do Ubuntu 16.04:

[_`docker run -ti ubuntu:16.04`_]()

* run: inicia uma imagem, criando assim um container da imagem
* t: essa letra significa que queremos linkar o terminal do container
* i: essa letra diz ao docker que queremos interatividade com o container
* ubuntu:16.04: é o nome da imagem que queremos baixar

* Com esse comando temos acesso ao **shell do container**

# Controlando Containers

* [_``_]():


 