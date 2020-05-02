O Hyper-v é a maquina virtual nativa do Windows, ela poderá rodar qualquer OS (Mac, linux, windows, etc) e tem diversos recursos, vamos dizer que ela está entre a VMWare (mais completa) e o VirtualBox (o mais simples), com ela é possível escolher processador, memória, utilizar nativamente sua placa de vídeo nas maquinas virtuais, etc.

**Desvantagem:**
Infelizmente nem todo hardware e versões do Windows 10 suportam Hyper-v, alguns processadores bem antigos e versões do windows podem não ser suportado, ele vem desde o Windows 7. (Suportado pelo Windows pro, enterprise, LTS entre alguns outros)

Se quiser saber, abra o prompt de comando do windows e digite: `systeminfo` e veja se tem suporte.
![](https://pplware.sapo.pt/wp-content/uploads/2017/12/hyper_01-1.jpg)


# Primeira etapa, adicionar o Hyper-V
![](https://pplware.sapo.pt/wp-content/uploads/2017/12/hyper_04.jpg)
Marque a opção Hyper-V e de OK, o processo irá instalar e reiniciar seu PC.

![](https://ibb.co/hm9gjVh][img]https://i.ibb.co/x7L206P/ubuntu1.png)


# Criando a máq. Virtual Ubuntu Server..

Inicie o Hyper-V
![](https://pplware.sapo.pt/wp-content/uploads/2017/12/hyper_06.jpg)

O Hyper-V já tem várias VM-pré prontas, windows, Ubuntus, mas não tem o que precisamos, Ubuntu Server, então infelizmente não poderemos usar essas pré imagens, vamos configurar uma na mão.

Faça download do .iso do Ubuntu
Acesse o link e faça o download do .iso do Ubuntu Server 18.04 LTS
Aqui está o [link](https://releases.ubuntu.com/18.04.4/ubuntu-18.04.4-live-server-amd64.iso)

No menu a direita, clique em **Novo** > **Máquina Virtual** Conforme imagem abaixo, coloque o nome que desejar
![](https://ibb.co/hm9gjVh][img]https://i.ibb.co/x7L206P/ubuntu1.png)

Escolha geração 1. Apesar que geração 2 também ter suporte.
![](https://pplware.sapo.pt/wp-content/uploads/2017/12/hyper_10-1024x768.jpg)

Deixe a opção de RAM (1024mb) se tiver mais de 8gb no seu PC, poderá colocar 2048mb, OBS: Não desmarque a opção de memória dinâmica.

Coloque internet na sua VM (Virtual Machine, máq. virtual)
![](https://i.ibb.co/frwc3qL/Ubuntu-Internet.png)

Na próxima tela, Disco, de next

Na próxima tela, selecione o .iso do Ubuntu (download acima)
![](https://pplware.sapo.pt/wp-content/uploads/2017/12/hyper_14-1024x804.jpg)

Depois clique Avançar > Concluir.
Pronto! sua VM estará criada.

No menu a esquerda clique em Iniciar para ligar a VM, e também depois clique em conectar.
OBS: Você poderá ter uma VM ligada e não estar conectada nela (visualmente)


Agora que conseguiu, veja o passo-a-passo da instalação do Ubuntu, [clique aqui](https://github.com/dorathoto/LinuxUnivesp/wiki/Instalando-o-Ubuntu)