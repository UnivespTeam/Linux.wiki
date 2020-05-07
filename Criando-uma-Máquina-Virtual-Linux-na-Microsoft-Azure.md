 # Vamos criar uma Máquina Virtual  Ubuntu Server 18.4 LTS na Nuvem da Microsoft (Azure),  para ser acessado remotamente via SSH usando PuTTy.

__PuTTy é um software de emulação de terminal grátis e de código livre. Suporta SSH, destinado a suportar o acesso remoto a servidores__
 
1. Precisaremos que você tenha uma conta microsoft( hotmail, outlook, live). Crie aqui- https://signup.live.com 

2. O programa PuTTy instalado em seu computador disponível neste  link .https://www.putty.org ,                           
   Tutorial de instalação:https://www.youtube.com/watch?v=RWRa-LxzUqA 

# 1. Obtendo uma Assinatura na Microsoft Azure 

Com sua conta Microsoft criada acesse https://azure.microsoft.com/pt-br/ e clique em "inicio Gratuito"

![]        (https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(49).png?raw=true)

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(50).png?raw=true)

Voce será direcionado para uma tela de inscrição onde terá que informar seus dados pessoais e de cartão de crédito . Se você nunca usou o Azure antes , receberá um bônus em  R$ 900 reais para utilizar os serviços na nuvem , descontando assim desse bônus por trinta dias , após esse período a plataforma usará seu cartão de crédito como cobrança, caso tenha algum serviço ativo , senão , não haverá nenhuma cobrança. No meu caso eu já havia passado do período de gratuidade e já tinha acesso a plataforma . Para mais dúvidas siga esse tutorial:
https://www.youtube.com/watch?v=4hfBby2evGg

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(51).png?raw=true)

Ao entrar na Plataforma podemos ver nossa Subscription( Assinatura ) e o nosso painel.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(52).png?raw=true)

## 2. Criando uma Máquina Virtual 
***
Trabalharemos com o nosso painel em Inglês , mas é possível realizar a mudança para português clicando em cima do seu avatar , perto do seu e-mail no canto superior direito. 
Digite "Virtual Machines" ou clique na no menu da esquerda e acesse a opção "Virtual Machines".


![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(53).png?raw=true)
***
Clique em "Add" , para adicionar uma nova Maquina Virtual

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(54).png?raw=true)
***
Então estaremos no nosso painel de criação.Clique em "Create New" , para criar um novo "Resource Group" , que é onde nossa maquina virtual ficará alocada dentro da Azure.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(55).png?raw=true)
***
Crie um nome para o seu "Resource Group".

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(57).png?raw=true)

***
Escolha um nome e a região onde sua Maquina será criada .Por padrão escolhi (US)East Us


![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(58).png?raw=true)
***

Agora por padrão  escolheremos  "no infrastructure rendundancy required" e a image que queremos usar , no caso "Ubuntu Server 18.4 LTS". Azure spot podemos deixar como "NO" e agora escolheremos o tamanho "Size". Escolhi a primeira opção mais barata somente para teste.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(61).png?raw=true)

***
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(60).png?raw=true)
***
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(61).png?raw=true)
***
Agora criaremos um usuário e uma senha de acesso em "Administrator Account" e em "Inbound port Rules" selecionaremos "Allow selected Ports" e escolheremos SSH(22) como nossa porta de acesso a maquina Linux.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(62).png?raw=true)
***
No próximo passo escolheremos nosso Disco.Deixaremos todas as outras opções como padrão e só mudaremos o tipo de disco , mas você pode experimentar qualquer um ao seu gosto. Lembrando que a Primeira Opção  Standard HDD é um disco magnético, as outras duas opções são  Standard SSD e Premium SSD , consequentemente são mais caras que o HDD.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(63).png?raw=true)

***
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(64).png?raw=true)

***
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(65).png?raw=true)

***
Seguiremos os outros passos clicando em "Next" e deixando as opções como padrão na plataforma.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(66).png?raw=true)
***
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(67).png?raw=true)
***
Aqui podemos definir um horário para o qual a máquina ser desligada , clique em Next.
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(68).png?raw=true)
***
Em Advanced deixaremos como Padrão e iremos para a parte de "TAGS" onde colocaremos uma tag para melhor identificar nossa máquina futuramente.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(69).png?raw=true)
***
Chegamos a parte de revisão e criação da maquina 
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(70).png?raw=true)
***
Clicamos em "Create" para dar inicio a inialização da máquina virtual.
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(71).png?raw=true)
***
Então se iniciará o processo de "DEPLOYMENT "

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(72).png?raw=true)
***
Em poucos minutos estará ponto e poderemos acessar nosso recurso pronto.
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(73).png?raw=true)
***
Então nossa maquina virtual estará criada , voce pode vê-la voltando em em "Virtual Machines".
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(74).png?raw=true)

***
# 3- Acessando a Máquina Virtual Linux via Putty
***
Clique sobre a maquina virtaul que criamos e vamos ate a opção Connect 

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(76).png?raw=true)

***
Escolheremos a opção SSH
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(78).png?raw=true)

***

Conforme a Imagem copiaremos o caminho que nos disponibilizaram para acessar a maquina
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(79).png?raw=true)

***
Acessamos o menu iniciar do Windows e procuraremos pelo aplicativo Putty.
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(80).png?raw=true)
***
Ao Abrir , em Session coloremos o caminho que copiamos anteriornmnete em Host name e clicaremos em ok .
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(81).png?raw=true)
***
Então o terminal será inicializado e uma caixa de mensagem aparecerá , clique em SIM

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(82).png?raw=true)
***
Nesse momento ele pededirá nossa senha que definimos para a Maquiná , digite a senha , ela não aparecerá , mas se digitar corretamente e clicar em Enter , voce irá obtter acesso a maquina na nuvem da azure

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(83).png?raw=true)

***

Sucesso! Conseguimos logar na maquna linux na nuvem da microsoft azure e agora é so fazer nossos testes.
![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(84).png?raw=true)

***
Digite `sudo su` para ter acesso Root a Maquina.

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(85).png?raw=true)






