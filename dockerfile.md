# Criando Dockerfiles

* Como visto quando [Criamos Imagens](docker_imagens)
* Aqui iremos entrar mais a fundo em como criar um Dockerfile

### Criando um Dockerfile
1. Vá em um diretório onde irá ficar sua imagem
2. Crie um arquivo `Dockerfile` como escrito, desta exata forma
3. Dentro dele iremos construir a lógica do nosso Dockerfile

### Instruções dentro de um Dockerfile

* **FROM**: Especifica a imagem base a ser utilizada pela nova imagem
    * EX: [_`FROM nomeImagemOrigem`_]()
* **LABEL**: Especifica vários metadados para a imagem
    * `version=" "`: adiciona a versão da imagem
    * `description=" "`: adiciona uma descrição para a imagem
    * `maintainer=" "`: adiciona o autor da imagem
* **ENV**: Especifica variáveis de ambiente a serem utilizadas durante a build
* **ARG**: Define argumentos que poderão ser informados ao build através de parâmetros
* **COPY**: copia um arquivo e diretório do _Host_ para dentro da imagem
    * Ex: [_`COPY *.extensao caminho/dir/imagem`_]()
* **RUN**: Executa ações/comandos dentro da imagem
    * EX: [_`RUN echo 'Hello World'`_]()


# Usando Instruções para execução de Containers
* 