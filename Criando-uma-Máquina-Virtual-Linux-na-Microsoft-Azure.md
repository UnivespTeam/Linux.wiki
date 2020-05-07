 # Vamos criar uma Máquina Virtual  Ubuntu Server 18.4 LTS na Nuvem da Microsoft (Azure),  para ser acessado remoto via SSH usando PuTTy.

__PuTTy é um software de emulação de terminal grátis e de código livre. Suporta SSH, destinado a suportar o acesso remoto a servidores__
 
1. Precisaremos que voce tenha uma conta microsoft( hotmail, outlook, live). Crie aqui- https://signup.live.com 

2. O programa PuTTy instalado em seu computador disponivel neste  link .https://www.putty.org ,                           
   Tutorial de instalação:https://www.youtube.com/watch?v=RWRa-LxzUqA 

# 1. Obtendo uma Assinatura na Microsoft Azure 

Com sua conta Microsoft criada acesse https://azure.microsoft.com/pt-br/ e clique em "inicio Gratuito"

![](https://github.com/UnivespTeam/Linux/blob/master/Screenshots/Captura%20de%20Tela%20(49).png?raw=true)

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


![](https://lh3.googleusercontent.com/zMtONdRbFoUlcEY9Pcq-htqWheqRIdV_BhNK52UiDnHThEGaSw6bdzC4_1iBm4gnhrZkNFFR_sX71IGYPW6zXJMtA53OKxUAktzFxvzOW91QXqxgIOqYmmdoFUJFl5avzoC6e4M08hd15BS6PbsKva6NIrwUL3bFoCTwZyW0gMx3lJWMNUWyYreV6-x1N-u1YRyATj3fGPraYOjCdVr1Hc_lsIfb2t54AiOzn7CdMEHlo89e0Ljsq77NpWnS8wdniTxq5jlDuiy4feIVJChHXhw47COg1XcPHG8YIMu49A5Y5HsNiITXwtg5PEvcAxgnucpCEmVr7N2lDjnle4Sj5IKpWbdD9lYAevTtPlz6RvU7CL-GbXrOwLZx8pNfhMHrFvScoiegJfI-72p7Wb3325QRDcQ4EMbLxS7SFzP4C-9q_fsD5Rc97QcANEZnLe7I2X1zcPfNiau9oi-Q2PgjdwFprm3XlzQ2XaW_t0mDB1BVO6Iq1bfJg_C52iCEMUvJ1ls712vMuzvszTC5aOUzjTr2SHcC3EqsuBA3C-U6f5I7aTlecZQYt2f4UZlOArDM2im62mLuN1xqXTT1z6NvilRdoOOo6n5clsrOW7Lj33C4z7tZQFDC00Ecl4tc4sLkxsBTprHgW3dHHzTzihQUIxlzG0VYZgmzQYqd15Gk9oWlEOFqM3DyaE8rrNE7vA=w1061-h658-no)
***
Clique em "Add" , para adicionar uma nova Maquina Virtual

![](https://lh3.googleusercontent.com/4sdAZdeFyVwpxbIelHHT8F58WIHKsj6Up19DYaySQVRml7uRtnsdbJPssGc6w4t3J39B-1W8FUFTHwWs5KUgLF2Bi8K5z-K8QfKwyHsByVsCKDGzz_E7UxX1n0k6AxI2iwXYd541pQ9xCMIBBuhA-Q-PREnT2PHwexGdhwbz5U1MEeMuq-a0y106701Hp3NBnbgHkZJhEY8XhwAuSzP-Uzrr7Xu2TiK1iCGqjfOWt_WVWRN61HBNnqRR3g2hEnleMUE017q-GEv2c912LuIgiAiDyGe69RNAFaD4uY7S9wFU7npRYy9SgxslCbnSJYHAbk4uMhkYX51jG04wVmZOAiJOPGAdZTYnOadAZdmwGgzQSeKKgIA7HlKMMjdrg31QsFDXp6qjuEWshpc8WuZ5Z88KqCtw_NxnaxCRWzEarpiVyDxNeUJ5tCvzJP_RQnLBhQeTt8CZtZ-f6o6XzDIg3WKt3r9QUWl16fL4yBDfn7oINoWsW8fr0M-aJ7mtlm6tuLCSc9moGpfYEGU6bVTm-fm7Ax-AEVQp918kKsnEpxn7cRVTyZtQEk664E8mjpz4ppXJBDrJMaBnIwIAt2k0LAgdoWYcTnIJx8pjGabEsUtP9gJQfizKkb9U7MSCcFEZiwu6UP6ud5QT8oZOTepYxCt6SIbv4KHqyTCYCPhPSF2nYGzf6wwdMfpjz_aAog=w1015-h627-no)
***
Então estaremos no nosso painel de criação.Clique em "Create New" , para criar um novo "Resource Group" , que é onde nossa maquina virtual ficará alocada dentro da Azure.

![](https://lh3.googleusercontent.com/wnJKcqrqAiBmmzxeqyllz7gn43kiC9nPaddFvkIjeNJm2IhbtoDbTLm3thjtonZH0H9Gud_7SVCKKIgoKFrj7pfAM49Xo3i8ZZc7dgqN0fTcJLuSjDsb8unQfWVnRHUoLHgErVVHsmvonztW6Yej4iBGJG7sINQ5pBQQMyqUijC2iVEerH3S6o04Bz2Zqev_xeMM07EC6g2JRnBX7vER1r1Rhao31cR2ApmXcMhKHnucrLkLGsRk-yCWODABuipPjFNhd1TX1Tvggt1RGkKgHP3khG3htuaujxwyf14ma2zDyhcZ2LHkMVjEgRar1O18qKyF2z-z0rNJky9VcIOjJ3HevDf6Vz3veTKeQGf_KWP6kGffK2IcJcL9v0JJ5d-F_TIbfqDSU-qB8Zy-r2qWEzZDZcUMN99W4ImGlzBrx4ApZXKKXT--0V9BAgG1WGdIauW3ivj1chdvZPMw0ocVbFvlELhVr-WFybzdCUWkV6DMv8JEtMKlNZMzi5fNfMJz_tAtZW4GMFtr-6jkhg8JbIMaLAI8DVRAWNatxwXOGzx7FSTS9wuNvXkdqZjjxrHFA-i2Ms9P5V1NCLIAu1A7R1CdAwuz1Va_R3AnXZ8gXVmdbkVEs7JREuTmy7IdXhVn_WcmmkAR0GvDmQFb_zAdxcNv1ZvbzgJrXWrLrOvpIuRZ9lctIvo1lgUHLNgEow=w991-h635-no)

***
Crie um nome para o seu "Resource Group".

![](https://lh3.googleusercontent.com/k8PhP2_R2T4hVtontltWUPdV8KK8I3LSN_ZiGFo204BBO4od-MllEzHX19oQH7WSapEtjftRt8JIFFXHFYyoH8NKYxhbjzEcuFTSC7opE-MFjk_hNYVoAYPEvGKuWGzB4-Xkp2s-Rj_jnvC8eNoHIi5IZQlm-MV71ulRdfVROF5m95wAKrmP_I6XoEpl71rcqct8OBqr7zy26YiAval3uFTHov6fe8HUxzEKaTqZytQCzE21FiRIZ1dLdNnYEsUyQdNSu_jdqJavrth6aWaYeXNSGqTuPdxIpqVaVxl2cMhSiJWSn6ExmW4UifuvcY2NVP-_EFIsSjQwdULhlRVCAreb5kkjZvbPNNJAp2XWxpGTJnpY8GegZpNeuv_9gy4Yg3qVOQ_aqy_JhQSvlCQENuVRx_93nHFY_oUu2CjB6fsirTbKHycqsdtdhzFaSMkzy0GaDk993gm6Cg44Yt3jOHtN9f3hbj-xeayqfhnVAm5FK3WKevbdVxJ2ObBnTMLQehna3S1992AoN4y2ox91QotLB8CJeGFvaHTrOn_n2FAxovGQ03_C6qUFjmyz7ToBtTRw-CjLx_FDn_SMcDqxFFnYKcPD2nUubguk5Hd-vjfSdJJ3dCH-VKDQ-H159YavwbkMgDunji3iK9X-xppKMFqmxGtoui3zartOsAos881b2VEsWaxTqir_Jwk9tw=w923-h649-no)

***
Escolha um nome e a região onde sua Maquina será criada .Por padrão escolhi (US)East Us

![](https://lh3.googleusercontent.com/ZpOF_r9auXPNNbQVj_3R7LEet70t-nv4CTeHzsSdDWruGBt5bw1u0f_524RF9cJzOd4PjOkb8kTALMpRFT89-WWOF18Rwzt4nUEqaDEEjGT0v8AAKfqK1G9foy_JLUAXxjM3z-hcYOJlA-w3wTNwJdJTErJUzCtHFcfsVX8G-M_6XOcAAUroz77pmjFGsbqNcKSGUc3TTEC21miDzNx2RkFBMHN-OX1JeslobE5mQow1oIvm_qynQtNxutpmlROq18fisZmUmxIpYWne9H3UezpawOqIGR-jYt7R5jea5z62GZvtQH6oGMTvnIADheBlWNbkPt4Cl69fyVhimzD3U1nsOIHPT4QBsagHYncxMyeybN4LjnQZCeGp2ScwWJjpHB3SFrzX5IpNGyk8_m1AiomnjDY6QZCdbInBGxOtKLbhrw8IeFo5z1mqY2620crrIyPdWsWdnJavgXUOCYWKqnaITwIGyJqewbJVdra4QixPh4mdxo1iD011rwmZWor95fGWwLle76AXtDrIiL3m0YMA4MtFSqT5mtKKjte-WGvUrSqOe19IOFBITOaTwlJYAo869gTg28pEDxmUzdlFK_QriTrBnGWMD6zjrG27juLiSTGto3sPDpFHwHcmH_ybl9e_68S8kpZosdQ6ImZ_X-CqfNDGzif6ZqdHg7zRSXm4T8RTaB6-uTO2X75M9A=w1099-h633-no)

***
Agora por padrão não escolheremos  "no infrastructure rendundancy required" e a image que queremos usar , no caso "Ubuntu Server 18.4 LTS". Azure spot podemos deixar como "NO" e agora escolheremos o tamanho "Size". Escolhi a primeira opção mais barata somente para teste.

![](https://lh3.googleusercontent.com/YmILqX8jdrX03GpAc9nBJFaAuDO_PoivvbUki9wADiG3jH6VCtz3dP1YJywj-89_-jzasGgXFbzaV3OeQ7BF1ZMaLRPcMcSLSx3ttL6iWkjooxJu9sQhvPW_CHU6DOWz0ystnv45OmNylD7BrxdNVrCSBXcu2IxXhhsNsO92IYJKp5Xe-05qwigvSpAU1S_rl-GQUbRzD3xFmFP9F8CGaJxwJ91kjF6B0UTdttyt8-5JyZAoqDG-adpAu-JcsPKkynoZWTsLNuOzmfSqosJCJkgyNIJD3-yY1siejdS578_kkp3cmAHxAiOq59ED6spZOTgE108ApqkM40qj8QnSYNY-YMqea9ed1bHSFbaqDomPIV8kJiHn5xhcCJaLfKf1n-VRQ3qfd01Hko2UlKcYNBPd0Xrgmy7EYUt_iGs-i95DVshK554DkuY6rFEdFtXBLdw7sZvCI4KuCIlU-f77Fn4VSOxWerivUwB0dGj7kBMWIn7_xZO9bk424671lwbirediO4Zi4ZJGHa5RsRfuyIeyXh28fo4LEfIcDf8a6OV8VsO5Rp-moiXioxUJleAArzZFcAVyZZIda7R_j_VOaXszwaESr1rnuBjRSYlAwFoI9VkG44WPzseObHUaBBHhGxMvyLTzSAswTQuTYB07QNAa5JEjOGOGp-hnV9nkMHmPzr0oT-0FefZ8telPaA=w973-h633-no)

***
![](https://lh3.googleusercontent.com/YAjJcGGEjdJ3hbEXAxhdSvXuLpj_n4hi3NRwKJeAK-pQ5fO03J6AppnPxYRTBwvXVzqGujcvozyLlp5EAAYVeE5cbsAR3FNDaIAdPO763qrjaDtQs0aJujnld5VxqfWDKcgd2cBW0-p78LZYalP-CNGMQz8ab9ZsgxI6_mxUeky79AvSypC0cVupHzySD96_Yvw9xfSU0Fj-94R0cLjscHzbn7QrOhgIAoRj3nQYN91lguCbMcobQkFVYDvZdUs6ciNkWNci9LS7-rjwbLMXTrSQ9HIn4MEeQlQDn5E7nRQbmz9vNGtm3QOeUvnm8u_yhJDFHBQHsYKQtb3KnIW-UFDy5ruHCG4AYFiIGeWWzI9hLnMzuslCm1C3c2kfxf3I9YE1SdvPzcXdm9Auj3njWaMC_WfMuWNsaM1tNUNy78bxYI7oM-nhgoIr6OD0V0hK5ZH-SsorDvvbvCmqaF5sp4LEMzWnptSwnlfEv3YWZieiWdw8hBzegOGv9Zwjku-T8OZEVJFWkXAnd2c8BlB8J5YlkcSIcqZki5PO7MvOfIinuobMvIj7RmdaupYKSSAAc5NNqDdnn3IWGveO1DXEmxc8-XLzc5uqlDwyMSs72IaY58QT00IByvg0-_knwQrJgSAEMS_HBFQpqe-xqYdpiYftJjNnHdViT7_O4JmVc5NwdmjbQDp2C7MGbdv1lQ=w1311-h639-no)
