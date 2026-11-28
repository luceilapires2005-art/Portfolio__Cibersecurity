Laboratório Avaliativo 3 — Investigação de Incidente Linux (Mini-CTF)
Resumo executivo

A máquina Linux analisada registou tentativas de acesso não autorizado por SSH, com múltiplas tentativas de login falhadas a partir de um único IP externo, visando vários nomes de utilizador comuns (força bruta). Foi encontrada uma conta privilegiada criada fora do procedimento normal (xerxes, adicionada ao grupo sudo), que já não existe no sistema de ficheiros — um indício de que foi usada e depois removida para apagar rasto. Foi ainda encontrada uma nota deixada por um administrador no histórico de comandos do root, o que revela más práticas de gestão de acessos privilegiados. Recomenda-se reforçar a autenticação SSH (bloqueio de IPs após falhas repetidas, autenticação por chave), auditar a criação de contas e impor registo de auditoria (auditd) para detetar ações semelhantes mais cedo.

Provas
Tarefa 2, pergunta 1 — Servidor de hora

Comando: grep -i "ntp\|timesync\|time server" /var/log/syslog Resultado: Contacted time server 185.125.190.58:123 (ntp.ubuntu.com). Leitura: a máquina sincronizou o relógio com o domínio ntp.ubuntu.com. Livro: /var/log/syslog

Tarefa 2, pergunta 2 — Mensagem do Yama

Comando: grep -i "yama" /var/log/syslog Resultado: kernel: Yama: becoming mindful. Leitura: o módulo de segurança do kernel Yama foi ativado no arranque do sistema. Livro: /var/log/syslog

Tarefa 3, pergunta 1 — IP com falhas de login em vários utilizadores

Comando: grep "sshd" /var/log/auth.log | grep "Failed" | grep -oE "from [0-9.]+" | sort | uniq -c | sort -rn Resultado:

from 10.14.94.82
from 10.14.94.82
from 10.14.94.82
from 10.14.94.82
from 10.14.94.82
from 10.14.94.82

Leitura: o IP 10.14.94.82 tentou autenticar-se sem sucesso por SSH como root, admin e support, um padrão típico de ataque de força bruta. Livro: /var/log/auth.log

Tarefa 3, pergunta 2 — Utilizador criado e adicionado ao grupo sudo

Comando: grep -E "useradd|usermod" /var/log/auth.log Resultado:

useradd[1451]: new user: name=xerxes, UID=1001, GID=1001, home=/home/xerxes, shell=/bin/sh, from=/dev/pts/1
usermod[1458]: add 'xerxes' to group 'sudo'

Leitura: foi criada a conta xerxes e imediatamente promovida ao grupo sudo, dando-lhe privilégios de administrador. A pasta /home/xerxes já não existe no sistema de ficheiros, o que sugere que a conta foi removida depois de usada. Livro: /var/log/auth.log

Tarefa 4, pergunta 1 — Versão do unzip instalada

Comando: cat /var/log/apt/history.log | grep -i unzip Resultado: Install: zip:amd64 (3.0-13ubuntu0.2), unzip:amd64 (6.0-28ubuntu4.1) Leitura: a versão do unzip instalada foi a 6.0-28ubuntu4.1. Livro: /var/log/apt/history.log

Tarefa 4, pergunta 2 — Flag no histórico de comandos

Comando: cat /root/.bash_history Resultado: echo "THM{note_to_remember}" >> notes.txt Leitura: o utilizador root deixou uma nota pessoal gravada no histórico de comandos — más práticas, já que o .bash_history pode conter informação sensível e não é um local seguro para notas. Livro: /root/.bash_history

Mapa da máquina

Comando: ss -tulnp Resultado (relevante):

tcp   LISTEN  0  4096  127.0.0.54:53    0.0.0.0:*   systemd-resolve
tcp   LISTEN  0  4096  127.0.0.53%lo:53 0.0.0.0:*   systemd-resolve
tcp   LISTEN  0  4096  *:22             *:*         sshd

Leitura: a única porta exposta externamente é a 22 (SSH); as portas 53 (DNS) estão limitadas ao loopback e não são acessíveis de fora. Foi pela porta 22 que o atacante tentou entrar, através de tentativas repetidas de autenticação (força bruta).

Tabela de IoCs
Tipo	Valor	Onde foi encontrado	Porque é suspeito
Endereço IP	10.14.94.82	/var/log/auth.log	Múltiplas tentativas de login falhadas via SSH, contra vários utilizadores (root, admin, support) — padrão de força bruta
Conta de utilizador	xerxes	/var/log/auth.log	Criada e imediatamente adicionada ao grupo sudo; a sua pasta pessoal já não existe, sugerindo remoção após uso
Porta de rede	22/tcp (SSH)	ss -tulnp	Única porta exposta externamente; vetor de entrada usado nas tentativas de força bruta
Entrada de histórico	echo "THM{note_to_remember}" >> notes.txt	/root/.bash_history	Prática insegura: informação sensível/pessoal gravada em texto simples no histórico de comandos do root
Linha temporal
Hora	Livro	Acontecimento
(ver /var/log/auth.log)	auth.log	Início das tentativas de login SSH falhadas a partir de 10.14.94.82
2025-08-13T18:04:10	auth.log	Criação da conta xerxes (UID 1001)
2025-08-13T18:04:29	auth.log	Conta xerxes adicionada ao grupo sudo
(não datável)	/home (sistema de ficheiros)	A pasta /home/xerxes já não existe — conta provavelmente removida depois de usada
(não datável)	/root/.bash_history	Root deixa a nota THM{note_to_remember} no histórico de comandos
Plano de resposta
IoC	O que fazer	Comando / Sessão do módulo
IP 10.14.94.82	Bloquear o IP na firewall	ufw deny from 10.14.94.82 (Sessão de Firewall UFW)
Porta 22 exposta	Limitar o acesso SSH a IPs de confiança, e preferir autenticação por chave em vez de palavra-passe	ufw allow from <IP_confiavel> to any port 22 e PasswordAuthentication no em /etc/ssh/sshd_config (Sessão de SSH)
Conta xerxes	Verificar se a conta ainda existe e removê-la se não for legítima; rever todas as contas do grupo sudo	getent group sudo e userdel -r xerxes (Sessão de Contas/Permissões)
Falta de auditoria	Instalar e configurar auditd para monitorizar criação de contas e alterações a /etc/passwd e /etc/sudoers	apt install auditd e configurar regras em /etc/audit/rules.d/audit.rules (Sessão de Auditoria)
Reflexão

Se o atacante tivesse apagado o auth.log, que outros livros ou sinais poderiam ainda contar a história? Mesmo sem o auth.log, ainda haveria sinais noutros locais: o /var/log/syslog regista eventos do sistema que por vezes incluem autenticação; o journal do systemd (journalctl) guarda uma cópia dos mesmos eventos de forma mais resiliente; o histórico de comandos (.bash_history) de utilizadores e root; os registos do próprio serviço SSH, caso tenha logging próprio configurado; e os metadados do sistema de ficheiros (datas de criação/alteração de ficheiros e pastas, como a pasta /home/xerxes que entretanto desapareceu). Antes do ataque, poderia ter sido configurado o envio dos logs para um servidor remoto de logging centralizado (syslog remoto, ou uma stack SIEM), de forma a que, mesmo que o atacante apague os logs locais, a cópia remota sobreviva.

Das medidas aprendidas neste módulo (firewall, SSH com chaves, auditoria), qual teria impedido este ataque mais cedo? A medida mais eficaz teria sido a autenticação SSH por chaves, com desativação da autenticação por palavra-passe. Isto porque o ataque observado foi inteiramente baseado em tentativas de login com palavra-passe (força bruta); sem essa opção disponível, as tentativas do IP 10.14.94.82 teriam falhado sempre, independentemente de quantas vezes fossem repetidas, impedindo a entrada logo na primeira fase do ataque — antes mesmo de chegar à criação da conta xerxes.
