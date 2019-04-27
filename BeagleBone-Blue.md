# Conectando-se ao BeagleBone Blue

Após seguir os passos descritos na página [oficial](https://beagleboard.org/getting-started) do BBB para configurar a imagem a ser utilizada e fazer o boot inicial do BBB, podemos realmente começar a utilizá-lo.

Conecte-se no wifi do BBB com a senha padrão "BeagleBone" e acesse o seu terminal via ssh:
1. No seu próprio terminal digite `ifconfig` para confirmar o endereço de IP que usaremos para nos conectar, o seu endereço de IP será por exemplo algo como 192.168.8.104, então usaremos a base (final '1') como o local de conexão:
2. Utilize `ssh debian@192.168.8.1` para acessar o terminal do BBB.
3. Digite "yes" caso seja solicitado ou utilize o comando informado na resposta do ssh para limpar as configurações de conexão no seu PC e poder realizar o passo 2 novamente.
4. Diga ao colega do seu lado "I'm in" para deixar tudo mais emocionante.

## Conectando o BBB a algum wifi

Se você agora estiver conectado ao BBB, parabéns, você está sem internet. Isto significa que você tem que trocar de rede entre a do BBB e a com conexão para fazer pesquisas? Não, a menos que você queira né. O BBB já vem com _connman_ instalado, então basta seguir o [FAQ do BBB](https://github.com/beagleboard/beaglebone-blue/wiki/Frequently-Asked-Questions-(FAQ)#How_do_I_connect_BeagleBone_Blue_to_my_own_WiFi_network) para descobrir como conectar o BBB a uma rede, spoiler:

1. sudo -s (become superuser/root)
2. connmanctl
3. (connmanctl>) tether wifi off
4. (connmanctl>) enable wifi
5. (connmanctl>) scan wifi
6. (connmanctl>) services
7. (connmanctl>) agent on
8. (connmanctl>) connect x, onde x é o nome wifi da sua rede que apareceu no passo 6
9. Digite a senha caso seja ele peça
10. (connmanctl>) quit

## Pinagem BBB

Ao longo dos projetos é necessário saber a orientação de conexão com o BBB, para isso, utilize a imagem a seguir como um guia:

![Imagem massa](https://lh3.googleusercontent.com/-wTI_jB04xIQ/WYD2N_ERJhI/AAAAAAAAABs/HCrQSYHokWkYTK-x8mJHDk2p8dM7dcWPwCLcBGAs/s1600/Pinos.jpg)