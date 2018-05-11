[Retornar](home)

# Aula sobre Docker dado pelo Vinicius!

* Docker não é uma Máquina virtual
* Boot rápido (2 segundos)
* pode se usar um sistema operacional dentro do docker
* como sair do container sem sair do container: CTRL + p + q
* todos os comandos de um sistema operacional funcionam dentro de um container
* docker images mostram todas as imagens dentro do sistema
* como baixar a imagem do ubuntu 16.04 dentro do seu docker:
    * sudo docker run -it ubuntu:16.04
* como rodar a imagem do ubuntu dentro do docker:
    * sudo docker run -it ubuntu:16.04


* docker container ls lista todos os containers e informações dele
* Voce baixa uma imagem e o que roda é um container dessa imagem
* para se conectar de volta no container:
   * docker container attach primeirosCodigosDoID
   * para ler o id, use o comando `docker container ls`

* Para fechar um container:
   * docker container stop primeirosCodigosDoID 

* Para renomear o container na hora de baixar
    * docker run --name nomeNovo
    * --name serve para alterar o nome

* Imagens- Aplicações ou serviços empacotados prontos para serem distribuidos
* para ver os layers de uma imagem: `docker history nomeImagem`
* Sistema de Arquivos AUFS

* Volumes
* Usando volumes dentro de um Container
* Volumes servem para retirar informações de dentro do container
* para retirar as informações devemos mapear o container 

* Portas
* Containers usando portas




