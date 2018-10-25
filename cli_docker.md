[Retornar](Home)
|---|


### Comandos de Docker por Linha de Comando

* Baixando um imagem e iniciando um Container
    * [_`docker container run -it nomeImagem`_]()
* Verificando os containers que estão rodando no momento
    * [_`docker container ls`_]()
    * [`_docker container ps_`]()
    * [`_docker container list_`]()
* Verificando todos os containers que já foram iniciados 
    * [_`docker container ls -a`_]()
    * [`_docker container ps -a_`]()
    * [`_docker container list -a_`]()
* Existem 3 tipos de comandos em Docker,desde a versão 1.13:

Comando | Descrição
---|---
[_`docker container`_]()|todos os comandos depois desse serão mexidos com Containers
[`_docker image_`]()| todos os comandos depois desse serão mexidos com Imagens
[`_docker volume_`]()|todos os comandos depois desse serão mexidos com Volumes

* Criando um nome único para o container iniciado
    * [`_docker container run --name nomeNovo nomeImagem_`]()

* Mapeando uma porta especial de saida de um Container web
    * [`_docker container run -p portaHost:portaCont nomeImagem_`]()

* Mapeando um Volume para dentro do Container para fora
    * [`_docker container run -v $(pwd)/dirHost:dirContainer nomeImagem_`]()
    * `$(pwd)` é um comando para pegar todo o caminho onde voce esta no terminal
    * `dirHost` é o diretório que deseja mandar para dentro do container
    * `dirContainer` é o diretório que deseja conectar dentro do container

* Deletando um Container,uma imagem e um volume
    * [_`docker container rm nomeContainer`_]()
    * [_`docker container rm nomeImagem`_]()
    * [_`docker container rm nomeVolume`_]() 


## Docker Deamon

* Iniciando um Docker Deamon, para poder rodar um container no back-end
    * [`_docker container run -d nomeImagem_`]()

* Interagindo com um Container Deamon
    * É preferivel que coloque um nome no Deamon: [`_docker container run -d --name nomeDeamon nomeImagem_`]()
    * Verifique o nome com o comando [`_docker container ls_`]()
    * Existem 3 comandos para se usar com esse Deamon

Comando|Descrição
---|---
[`_docker container start nomeDeamon_`]()| inicia o Container Deamon especificado
[`_docker container restart nomeDeamon_`]()|reinicia o Container Deamon especificado
[`_docker container stop nomeDeamon_`]()|para o Container Deamon especificado

* Verificando informações do Container Deamon em um JSON
    * [`_docker container inspect nomeContainer_`]()
    * Se deseja que ele saia em um arquivo específico de extensão específica:
        * [`_docker container inspect nomeContainer > arquivo.extensão_`]()

* Executando um comando dentro de um Container 
    * [`_docker container exec nomeContainer comando_`]()

* Verificando quantas vezes um container foi chamado
    * [`_docker container log nomeContainer_`]()
