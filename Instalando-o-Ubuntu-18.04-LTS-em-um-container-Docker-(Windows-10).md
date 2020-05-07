# O que é Docker?
Docker torna mais fácil criar, subir e rodar aplicações através da utilização de containers.  
Docker containers são alternativas mais leves a máquinas virtuais(VMs).

# Por quê utilizar Docker?
* Evita o famoso "na minha máquina funciona".
* Aumenta a produtividade
* Permite rede nativa

# O que é um container docker?  

* Plataforma de uma aplicação isolada
* Contém tudo o que for necessário para rodar a aplicação
* Criado de uma ou mais imagens

Imagine que você está trabalhando em um software e você manda este código para um amigo.  
O seu amigo roda o mesmo código mas obtem resultados um pouco diferentes.  
Isto pode acontecer por várias razões como SOs diferentes, versões de pacotes da linguagem utilizada diferentes, etc.  
Docker tenta resolver problemas como este.  
Um container docker pode ser visto como **um computador dentro do seu computador**.  
O legal sobre este **computador virtual** é que você pode envia-lo para os seus amigos, e quando eles iniciarem este computador e rodarem o seu código eles obtem exatamente o mesmo resultado que o seu.

# O que é uma imagem docker?
* Template somente leitura utilizado para criar containers
* Criada por usuários docker
* Armazenada na docker hub ou no seu registro local

# Passo 1: Instalando o Docker

### Pré-requisitos:
1. Windows 10 64-bit(Pro, Edu, Stu)
2. Hyper-V ativado.
3. Virtualização ativada na BIOS.

Acesse https://www.docker.com/get-started, baixe a versão do Docker para o seu sistema operacional e faça o cadastro na Docker Hub(repositório em nuvem oficial de imagens).

![docker-get-started-img](https://user-images.githubusercontent.com/36454381/81098364-a7a9dd80-8edf-11ea-9d05-15af36a185ac.jpg)

# Passo 2: Verificando instalação e  Primeiros comandos

Após a instalação, ao iniciar o aplicativo **Docker for Windows**, podemos utilizar os comandos docker em qualquer terminal Windows(CMD ou Powershell) rodando em modo Administrativo.

Para checar se a instalação do Docker foi efetuada com sucesso, abra o terminal e digite:  
`docker --version`, o que deve retornar a versão do Docker instalado.  

**Vamos testar o comando docker run com o famoso "hello-world".**   

Digite o seguinte comando: `docker run hello-world`.    

Verificamos que ele não encontra uma imagem local para hello-world, então faz o download desta imagem utilizando o pull e em seguida gera a mensagem "Hello from Docker" no prompt.  

Rode comando: `docker images` para verificar as imagens instaladas em seu sistema.

Para remover uma imagem utilize o comando:  

`docker rmi ID_DA_IMAGEM`

# Passo 3: Instalando o Ubuntu 18.04 LTS 

Podemos instalar a versão mais atual do Ubuntu rodando o comando com a tag latest implícita:  
`docker pull ubuntu`, mas iremos instalar a versão 18.04, então devemos rodar o comando:
`docker pull ubuntu:18.04`.

# Passo 4: Rodando a imagem do ubuntu como um docker container

Para rodar a imagem que baixamos com o comando docker pull, utilizamos o seguinte comando:  
`docker run -it -d ubuntu:18.04`, sendo a ultima tag o nome da imagem a ser utilizada.   
**Caso rodemos o comando com a tag final identificada apenas como ubuntu será baixada automaticamente a versão mais atual do Ubuntu e inicializada em outro container**.  

Podemos verificar os containers criados ao rodar as imagens utilizando o seguinte comando:  

`docker ps -a`

Podemos acessar um container utilizando o **CONTAINER ID** que aparece ao utilizar o comando **docker ps -a**, basta digitarmos:  

`docker exec -it id_do_container bash`, onde podemos utilizar comandos(**para sair digite exit**)

Para parar um container em execução utilizamos o seguinte comando:  

`docker stop id_do_container`

Para remover um container utilize o comando:  

`docker rm ID_OU_NOME_DO_CONTAINER`

Os comandos acima podem ser igualmente utilizados através da interface do Docker Desktop caso você não esteja familiarizado com linha de comando.

Estes são os passos necessários para iniciar com o Docker.  

Para demais dúvidas utilize a documentação oficial do Docker:  

https://docs.docker.com/  

Bons estudos!








