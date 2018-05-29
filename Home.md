Atualização no instalador da versão gratuita do VPS Manager 2.0:

● Opção para manter intacta a base de dados com limite de conexões dos usuários (/root/usuarios.db) ao reinstalar o VPS Manager 2.0

● Opção para ativar compressão SSH durante a instalação

● Abertura automática de portas do OpenSSH e Proxy Squid em servidor com Firewall UFW

● Ativação automática da permissão de login por senha em servidores com restrições de segurança

● Melhoria da detecção automática do IP em servidores que estão hospedados atrás de um roteador NAT

Para reinstalar com o novo instalador em um servidor já configurado, remova o instalador antigo com o comando:

rm vpsmanagersetup.sh

E instale novamente:

wget http://phreaker56.site88.net/VPSMANAGER/vpsmanagersetup.sh

chmod +x vpsmanagersetup.sh

./vpsmanagersetup.sh
Open in Telegram  11 440
	
Phreaker56
 January 13, 2017 03:51
Para todos que estão perguntando como iniciar uma sessão screen no servidor. Basta digitar o comando:

screen

Se aparecer um texto de apresentação aperte ENTER ou ESPAÇO para continuar. No terminal que surgir digite o comando que quer manter rodando em segundo plano. Saia da sessão screen usando a combinação de teclas:

CTRL+A+D

Caso queira retornar a sessão screen use:

screen -r

E lembre-se que o Google é seu amigo!
Open in Telegram  11 681
	
Phreaker56
 January 13, 2017 03:18
This publication contains an image.
Open in Telegram  9 936
	
Phreaker56
 January 13, 2017 03:18
Muita gente procura uma solução para fazer o Encaminhamento de UDP de programas como o HTTP Injector funcionar em servidores VPS e permitir chamadas, jogos online, etc através de Túnel SSH.

A melhor solução é instalar o BadVPN no VPS rodando na porta 7300 capturando os pacotes UDP. Mas como é complicado para muita gente baixar o código fonte, instalar os pacotes necessários, compilar e fazer funcionar, criei um script para Ubuntu e Debian que faz tudo isso automaticamente.

O script BadVPN Setup 0.9.

Para instalar em seu VPS basta usar os seguintes comandos:

wget http://phreaker56.xyz/badvpnsetup.sh
chmod +x badvpnsetup.sh
./badvpnsetup.sh

Após instalar basta criar uma sessão screen e executar o comando:

badudp

E deixar a sessão screen rodando em segundo plano.

E pronto, basta ativar o Encaminhamento de UDP e aproveitar chamadas de áudio e vídeo de programas como WhatsApp e outros aplicativos que usam UDP. 📞

Lembre-se:
É um script em fase de testes, sem garantias e sem suporte(!), os testes até agora foram feitos em servidores com poucos usuários sem apresentar grandes alterações de uso de CPU e memória durante chamadas. Use por sua conta e risco.
É necessário criar a sessão screen e executar o badudp sempre que reiniciar o servidor.
Open in Telegram  12 408
	
Phreaker56
 December 10, 2016 15:29
Como adicionar Banner, mensagem que aparece após se conectar via SSH, ao seu servidor.
Use o editor nano e edite o arquivo:

/etc/issue.net

Digite a mensagem que deseja mostrar aos usuários e salve o arquivo.

Edite o arquivo /etc/ssh/sshd_config

Procure a linha:

#Banner /etc/issue.net

E remova o símbolo # ficando assim:

Banner /etc/issue.net

Salve o arquivo e não esqueça de reiniciar o serviço OpenSSH:

/etc/init.d/ssh restart
#Banner Open in Telegram  12 068
	
Phreaker56
 November 30, 2016 20:52
Fiz um script experimental (sem garantias, use por sua conta e risco) que altera algumas configurações de rede em servidores Linux para melhorar a conexão. Ajudando a reduzir a latência (ping) e melhorando as velocidades de download e navegação para os usuários de Túnel SSH e OpenVPN. Testei em VPS Ubuntu e Debian. Provavelmente também funciona em CentOS.
Para executar no seu servidor basta usar esses 3 comandos:

wget http://phreaker56.site88.net/tcptweaker.sh

chmod +x tcptweaker.sh

./tcptweaker.sh

Caso não goste do resultado basta executar novamente para remover as configurações:

./tcptweaker.sh
Open in Telegram  12 647
	
Phreaker56
 November 25, 2016 23:45
 
Muita gente estava pedindo um tutorial para configurar OpenVPN e também para usar OpenVPN com Túnel SSH.
Mas tutoriais sobre instalar OpenVPN já existe aos montes por aí e muita gente não consegue fazer todo o processo (instalar, configurar, gerar certificados, criar arquivo de configuração, liberar portas, etc). 
Então para simplificar eu traduzi e modifiquei um script que instala o OpenVPN automaticamente em sistemas Debian, Ubuntu e CentOS para funcionar com o protocolo TCP e fiz um tutorial ensinando como usar.
Agora qualquer um com o mínimo conhecimento sobre Linux pode configurar seu próprio servidor OpenVPN em poucos minutos e usar para jogar online, baixar torrents via UDP e outras coisas que não funcionam com Túnel SSH.
Para ficar ainda mais fácil, o tutorial ainda ensina como baixar o arquivo .ovpn no PC e como configurar pra funcionar com o Proxy SOCKS do BitVise ou do Injector Java.
Lembrando que é um tutorial sem garantias e sem suporte. Use por sua conta e risco.

http://phreaker56.xyz/Tutoriais/Tutorial_OpenVPNSetup.pdf
Open in Telegram  11 197
	
Phreaker56
 November 8, 2016 22:03
Algumas pessoas que compraram o meu conjunto de scripts "VPS Manager 2.0" modificaram partes do código e o título para parecer ser o criador e desenvolvedor dos scripts, não apenas para distribuirem de graça e ficarem com os créditos, mas para lucrar com o meu trabalho enganando as pessoas: vendendo por um preço duas ou três vezes maior do que o preço original.

O pior é que tem gente comprando, pagando caro por algo falsificado, sem garantias que é seguro ou que essas versões falsas não foram modificadas para roubarem informações do servidor ou funcionar como backdoor.

Então para acabar com a pirataria estou liberando uma versão gratuita do "VPS Manager 2.0" para todos.

Porém na versão gratuita não há qualquer garantia ou suporte, ou seja, não dou qualquer tipo de ajuda para os utilizadores da versão gratuita! Essa é a única diferença para a versão paga, a versão gratuita contém as mesmas funções e comandos disponíveis.

Para instalar a versão gratuita do VPS Manager 2.0 no seu servidor use os seguintes comandos:


wget http://phreaker56.site88.net/VPSMANAGER/vpsmanagersetup.sh

chmod +x vpsmanagersetup.sh

./vpsmanagersetup.sh



Mais informações e ajuda sobre como usar: http://phreaker56.xyz/vpsmanager.html
