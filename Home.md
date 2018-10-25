# Bem vindo a wiki de Informações de Docker
![Docker gif](https://github.com/F4NT0/Docker_Info/wiki/imagens/docker.gif)
### Páginas desta Wiki:
* [Instalação de Docker no Linux](https://github.com/F4NT0/Docker_Info/wiki/docker_linux)
* [Docker HUB](https://github.com/F4NT0/Docker_Info/wiki/docker_hub)
* [Containers do Docker](https://github.com/F4NT0/Docker_Info/wiki/container_docker)
* [Comandos de CLI de docker](https://github.com/F4NT0/Docker_Info/wiki/cli_docker)
* [Mexendo e Criando uma Imagem Docker](https://github.com/F4NT0/Docker_Info/wiki/docker_imagens)

## O que é Docker?
* Docker é uma ferramenta para criar e manter _containers_, ele é responsável por armazenar vários serviços de forma isolada do sistema Operacional do "Host"
* Esses serviços podem ser um Servidor Web,banco de dados,aplicações,etc...
* o _Back-end_ de um docker é baseado em **LXC**(LinuX Containers)
* **LXC** é uma especie de virtualização bastante leve, pois não faz uso de uma emulação ou suporte para um Hardware
* LXC proporciona a execução de vários sistemas Linux de forma isolada(de onde vem a palavra _Container_)
* o LXC utiliza o mesmo Kernel Linux do servidor que é o Host, tornando tudo mais rápido
* **Docker é uma alternativa para virtualização completa e leve se comparado a Máquinas Virtuais**

## Diferença entre Docker e Máquinas Virtuais:
* Maquinas Virtuais funciona com dois tipos de virtualização, o _Bare Metal_ e _Hosted_.
* No _Bare Metal_ o software que proporciona a virtualização é instalado diretamente no Hardware.Este tipo de virtualização proporciona um isolamento maior e uma sobrecarga, pois cada máquina virtual que é criada executará seu próprio Kernel e as instâncias de um sistema operacional(ex: VMware)
* No _Hosted_ o software que proporciona a virtualização é executado sobre um sistema operacional.(ex: VirtualBox)

* Docker usa o sistema de virtualização de _Containers_.
* no _Containers_ a virtualização ocorre de forma menos isolada, pois compartilha algumas partes do Kernel do Host, fazendo com que tenha pouca sobrecarga
* _Containers_ são extremamente mais leves, já que não precisam de um ambiente virtual completo, pois o Kernel do Host proporciona total gerenciamento de Memória,I/O,CPU etc..., isso significa que o processo total de inicialização pode levar **poucos segundos**
