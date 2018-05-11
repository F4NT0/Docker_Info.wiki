[Retornar](home)
|---|

# COMO INSTALAR DOCKER NO ARCH LINUX

Como eu uso Arch Linux em casa sem Interface Gráfica eu fiz esta página para aqueles que forem se aventurar

### Antes de começar:
* Docker somente suporta Sistemas de 64-bits e que a versão do sistema seja acima de 3.8
* Para verificar qual a versão e sistema utilize o comando: `uname -r`

### Parte 1: Iniciar o Módulo de Loop
* É um device em bloco que mapeia os dados dos blocos dentro do sistema,arquivos e sistemas de arquivos
* Docker as vezes Inicia o Módulo de Loop automaticamente depois de instalado, mas é melhor manter ativo antes de instalar
* Para verificar se o Módulo de Loop está ativo, utilize o seguinte comando: `lsmod | grep loop`
* Se não estiver ativo, utilize os comandos abaixo para ativar:
    * Comando 1: `tee /etc/modules-load.d/loop.conf <<< "loop"`
    * Comando 2: `modprobe loop`
    * O primeiro comando serve para passar os comandos depois de `tee` para a palavra loop
    * O segundo comando serve para adicionar o Módulo de loop no Kernel do Linux

### Parte 2 : Instalar  o Docker
* Esta parte é bem complicada por alguns fatores
* Existem duas formas de baixar Docker no Arch:
     * **Modo 1**: pelo repositorio básico do Arch: `sudo pacman -S docker`
     * **Modo 2**: pelo reporitorio da comunidade do Arch: `sudo yaourt -S docker`
* Se aparecer que o Sistema não consegue se conectar com o servidor, ele vai procurar um servidor que possua o pacote e tentar baixar de alguma forma

### Parte 3: Iniciar e Permitir o Docker no Sistema
* Para poder usar o docker agora precisamos ativar ele no sistema e permitir que ele fique ativado
   * **Iniciar o Docker**: `systemctl start docker.service`
   * **Permitir o Docker**: `systemctl enable docker.service`