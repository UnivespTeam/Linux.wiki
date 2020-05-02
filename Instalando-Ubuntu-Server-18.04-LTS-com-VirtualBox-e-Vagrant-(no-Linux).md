Vou assumir que você está usando Linux instalado no seu hardware e que a distribuição que está usando é baseada no Debian (Ubuntu, Mint, etc)  e não é uma versão muito antiga.

## VirtualBox

Primeira coisa que precisamos fazer é instalar o VirtualBox. Há diferentes formas de se fazer isso. A mais simples seria a de verificar se o pacote está nos repositórios da sua distribuição e ele está minimamente atualizado. Abra o terminal e digite:

```bash
apt search virtualbox
```

Você deveria procurar algo do tipo:

```bash
virtualbox/focal,now 6.1.6-dfsg-1 amd64
  x86 virtualization solution - base binaries
```

Seria desejável que a versão fosse a 6.x.x.

Instala o VirtualBox com o comando:

```bash
sudo apt install virtualbox
```

## Vagrant

Segundo passo, instalar o Vagrant. O Vagrant gerencia as nossas máquinas virtuais de forma automatizada, facilitando muito a sua criação.

Faça download do instalador do Vagrant aqui: https://www.vagrantup.com/downloads.html

Verifique que o instalador seja o apropriado para a arquitetura da sua máquina (32 ou 64 bits) e a extensão seja da família Debian: `.deb`.

Instale com os comandos:

```bash
cd diretório/onde/fez/download/do/instalador
sudo dpkg -i vagrant_2.2.7_x86_64.deb
```

Perceba que o nome do instalador tem a versão e a arquitetura do pacote. Verifique que seja o mesmo que você tem. Se não for, mude o nome para ficar igual ao que você fez download.

Uma vez instalado, crie um diretório para sua máquina virtual:

```bash
mkdir UbuntuBionic64
cd UbuntuBionic64
```

E inicialize com:

```bash
vagrant init ubuntu/bionic64
```

A primeira vez que for rodar esse comando vai ser um pouco demorado. O Vagrant vai procurar a imagem do Ubuntu, vai fazer o download e vai inicializar a máquina virtual. As próximas vezes já não vai precisar fazer o download, então, vai ser bem mais rápido.

Para acessar a máquina virtual:

```bash
vagrant ssh
```

O seu usuário é `vagrant` e ele já tem permissões de `sudo`.

Agora já pode começar a digitar comandos que nem louco.