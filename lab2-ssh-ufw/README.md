Laboratório Avaliativo 2: Gestão Segura de Acessos Remotos SSH em Linux
Resumo

Neste laboratório, reforçámos a segurança do acesso remoto ao servidor SSH através da utilização de um par de chaves Ed25519, desativando a autenticação por palavra-passe e impedindo o acesso direto do utilizador root. Também limitámos os utilizadores autorizados a entrar no servidor e reduzimos o número de tentativas de autenticação. Por fim, configurámos a firewall UFW para bloquear ligações de entrada por defeito e limitar tentativas repetidas na porta 22. Estas alterações permitem reduzir o risco de acessos não autorizados e de ataques de força bruta.

Prova 1: Chave pública e impressão digital
Comandos
bash
cat ~/.ssh/id_ed25519.pub
ssh-keygen -lf ~/.ssh/id_ed25519.pub
ls -l ~/.ssh/id_ed25519*
Resultado
text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPscrdFypDOEcbfZ2hOmIQ2vJrlUAKOwMniEvEYNmLyB analista-lab2

256 SHA256:e1xsB7Ov1hGPz4XH8YRHUVjDMwy7T0QURRIBvM6NK6w analista-lab2 (ED25519)

-rw------- 1 root root 399 Nov 27 20:40 /root/.ssh/id_ed25519
-rw------- 1 root root  95 Nov 27 20:40 /root/.ssh/id_ed25519.pub
Leitura

A chave pública é o ficheiro id_ed25519.pub e pode ser partilhada com os servidores aos quais pretendemos aceder. A chave privada é o ficheiro id_ed25519 e deve permanecer apenas no nosso portátil, nunca devendo ser partilhada.

As duas chaves apresentam permissões 600 (-rw-------), o que significa que apenas o proprietário pode ler e escrever nos ficheiros. Esta proteção é especialmente importante para a chave privada, pois impede que outros utilizadores tenham acesso à mesma.

A impressão digital (fingerprint) é um resumo único que permite identificar e confirmar a identidade de uma chave pública. Neste caso, a impressão digital é SHA256:e1xsB7Ov1hGPz4XH8YRHUVjDMwy7T0QURRIBvM6NK6w.

Prova 2: Entrada com a chave
Comandos
bash
visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
ls -la /home/analista/.ssh
Resultado
text
root@ubuntu:~$ visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
analista

root@ubuntu:~$ ls -la /home/analista/.ssh
total 12
drwx------ 2 analista analista 4096 Nov 27 20:49 .
drwxr-x--- 3 analista analista 4096 Nov 27 20:49 ..
-rw------- 1 analista analista   95 Nov 27 20:49 authorized_keys
Leitura

A ligação foi realizada com sucesso e não foi solicitada uma palavra-passe, demonstrando que a autenticação através da chave pública está a funcionar.

A pasta .ssh apresenta permissões 700 (drwx------), o que significa que apenas o proprietário pode aceder à pasta, ler o seu conteúdo e modificá-lo. O ficheiro authorized_keys apresenta permissões 600 (-rw-------), permitindo apenas ao proprietário ler e alterar o ficheiro.

É importante que apenas o dono tenha acesso a estes elementos, porque o ficheiro authorized_keys contém as chaves públicas autorizadas a entrar na conta. Se outros utilizadores pudessem modificá-lo, poderiam adicionar as suas próprias chaves e conseguir acesso não autorizado ao servidor.

Prova 3: Configuração do SSH em vigor
Comandos e resultado
text
root@ubuntu:~$ sshd -t && echo "Regulamento sem erros"
Regulamento sem erros

root@ubuntu:~$ systemctl restart ssh

root@ubuntu:~$ sshd -T | grep -E '^(passwordauth|permitroot|pubkeyauthe|allowus|maxauth|logingr)'
logingracetime 30
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
allowusers analista
Leitura
logingracetime 30: define um limite de 30 segundos para o utilizador concluir a autenticação depois de iniciar a ligação SSH. Se não conseguir autenticar-se dentro desse tempo, a ligação é encerrada.
maxauthtries 3: permite um máximo de três tentativas de autenticação por ligação. Esta regra ajuda a dificultar tentativas repetidas de descobrir credenciais.
permitrootlogin no: impede que o utilizador root entre diretamente no servidor através do SSH, reduzindo o risco de acesso administrativo indevido.
pubkeyauthentication yes: permite a autenticação através de chaves públicas, que é o método de acesso que configurámos.
passwordauthentication no: desativa a autenticação através de palavras-passe, obrigando à utilização de outros métodos de autenticação permitidos, neste caso a chave pública.
allowusers analista: determina que apenas o utilizador analista está autorizado a iniciar sessões SSH no servidor.
Problema encontrado

Inicialmente, o comando sshd -t não apresentou erros, mas o comando sshd -T revelou que as novas regras ainda não estavam em vigor.

Ao verificar o ficheiro /etc/ssh/sshd_config, encontrámos a configuração PermitRootLogin yes e verificámos que não existia nenhuma linha Include para carregar os ficheiros da pasta sshd_config.d.

Para resolver o problema, fizemos primeiro uma cópia de segurança do ficheiro original e acrescentámos a linha Include no início da configuração:

bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i '1i Include /etc/ssh/sshd_config.d/*.conf' /etc/ssh/sshd_config

Depois de validar novamente a configuração com sshd -t e reiniciar o serviço SSH, confirmámos com sshd -T que as seis regras estavam finalmente em vigor.

Prova 4: Testes de acesso
Comandos
bash
visitante ssh -o PubkeyAuthentication=no analista@10.10.10.1
visitante ssh root@10.10.10.1
visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
Resultado
text
root@ubuntu:~$ visitante ssh -o PubkeyAuthentication=no analista@10.10.10.1
analista@10.10.10.1: Permission denied (publickey).

root@ubuntu:~$ visitante ssh root@10.10.10.1
root@10.10.10.1: Permission denied (publickey).

root@ubuntu:~$ visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
analista
Leitura

No primeiro teste, tentámos entrar como analista, mas desativámos a utilização da chave pública através da opção PubkeyAuthentication=no. Como a autenticação por palavra-passe também está desativada no servidor, o acesso foi recusado.

No segundo teste, tentámos entrar diretamente como root. A ligação foi recusada porque o acesso SSH direto deste utilizador está desativado pela regra PermitRootLogin no. Além disso, o utilizador root não está incluído na lista de utilizadores autorizados.

No terceiro teste, utilizámos a chave privada correspondente à chave pública instalada no servidor. O acesso foi aceite e o comando whoami confirmou que entrámos como analista.

Nas mensagens Permission denied (publickey), o (publickey) indica que o único método com que o servidor permite continuar a autenticação é a chave pública. Não indica o motivo exato da recusa.

Prova 5: Firewall UFW
Comandos e resultado
text
root@ubuntu:~$ ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)

root@ubuntu:~$ ufw default allow outgoing
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)

root@ubuntu:~$ ufw limit 22/tcp
Rules updated
Rules updated (v6)

root@ubuntu:~$ ufw enable
Firewall is active and enabled on system startup

root@ubuntu:~$ ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     LIMIT IN    Anywhere
22/tcp (v6)                LIMIT IN    Anywhere (v6)
Leitura

A firewall foi configurada para bloquear todas as ligações de entrada por defeito (deny incoming), impedindo que serviços recebam ligações não autorizadas. Por outro lado, as ligações de saída são permitidas (allow outgoing), possibilitando que o servidor comunique com outros sistemas.

A regra ufw limit 22/tcp aplica um limite às ligações na porta 22, utilizada pelo SSH. Esta regra permite controlar tentativas repetidas de ligação e bloquear temporariamente endereços IP que ultrapassem o limite estabelecido.

Desta forma, a firewall funciona como uma proteção adicional, dificultando ataques de força bruta e reduzindo o risco de acessos não autorizados.

Prova 6: Bloqueio de ligações repetidas
Comandos
bash
sleep 30

for i in 1 2 3 4 5 6 7 8
do
    visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 true
    echo "tentativa $i"
done

dmesg | grep "UFW LIMIT" | tail -2
Resultado
text
tentativa 1
tentativa 2
tentativa 3
tentativa 4
tentativa 5
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 6
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 7
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 8

[ 4851.025053] [UFW LIMIT BLOCK] IN=veth-casa OUT= MAC=76:44:84:56:a1:b8:5a:bf:c7:0d:b4:19:08:00 SRC=10.10.10.2 DST=10.10.10.1 LEN=60 TOS=0x10 PREC=0x00 TTL=64 ID=63446 DF PROTO=TCP SPT=48622 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0

[ 4851.035162] [UFW LIMIT BLOCK] IN=veth-casa OUT= MAC=76:44:84:56:a1:b8:5a:bf:c7:0d:b4:19:08:00 SRC=10.10.10.2 DST=10.10.10.1 LEN=60 TOS=0x10 PREC=0x00 TTL=64 ID=23923 DF PROTO=TCP SPT=48624 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
Leitura

Nas primeiras cinco tentativas, a ligação foi realizada sem apresentar mensagens de erro. A recusa começou na sexta tentativa, com a mensagem Connection refused, que também apareceu na sétima e na oitava.

Nos registos do sistema apareceu a mensagem [UFW LIMIT BLOCK], que confirma que a firewall bloqueou tentativas de ligação devido ao limite configurado.

No registo, o campo SRC=10.10.10.2 identifica o endereço IP de origem, ou seja, o visitante que está a tentar estabelecer a ligação. Já o campo DPT=22 identifica a porta de destino, que corresponde à porta SSH do servidor.

Este teste demonstrou que a regra ufw limit consegue limitar ligações repetidas e ajudar a proteger o servidor contra tentativas de força bruta.

Reflexão
1. Porque é que uma palavra-passe no SSH é mais arriscada do que um par de chaves?

Uma palavra-passe pode ser descoberta através de tentativas repetidas, ataques de força bruta ou por ser demasiado simples. Além disso, pode ser reutilizada noutros serviços ou partilhada acidentalmente. Um par de chaves oferece uma autenticação mais segura, porque utiliza uma chave privada que permanece no dispositivo do utilizador e uma chave pública instalada no servidor. Assim, não é necessário transmitir a palavra-passe durante a autenticação.

2. Qual das chaves pode ser partilhada, e qual nunca pode sair do portátil? Porquê?

A chave pública pode ser partilhada, porque é utilizada pelo servidor para verificar se o utilizador possui a chave privada correspondente. A chave privada nunca deve sair do portátil, porque é o elemento secreto que permite comprovar a identidade do utilizador. Se alguém conseguir obter essa chave, poderá tentar utilizá-la para aceder aos servidores onde a respetiva chave pública esteja autorizada.

3. Porque testámos a entrada com a chave antes de desligar a palavra-passe?

Testámos primeiro a entrada com a chave para garantir que a autenticação estava a funcionar corretamente antes de desativar as palavras-passe. Se desligássemos a autenticação por palavra-passe sem confirmar que a chave funcionava, poderíamos perder completamente o acesso ao servidor. Por isso, esta ordem permite evitar ficar bloqueado fora do servidor.

4. O que acontece se roubarem o portátil do analista? O que deve o administrador fazer no servidor?

Se alguém roubar o portátil do analista, poderá tentar utilizar a chave privada armazenada no dispositivo para aceder ao servidor, especialmente se a chave não estiver protegida por uma frase-passe. Neste caso, o administrador deve remover imediatamente a chave pública correspondente do ficheiro authorized_keys do utilizador analista, impedindo novas autenticações com essa chave. Deve também verificar os registos de acesso e, se necessário, suspender temporariamente a conta até garantir que o servidor está seguro.
