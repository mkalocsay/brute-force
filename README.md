Simulando um Ataque de Força Bruta com Medusa e Kali Linux

Nesse projeto foi utilizado um curso de cibersegurança disponibilizado pela DIO, o bootcamp Santander - Cibersegurança do Zero à Prática. O tema principal desse projeto consiste em mostrar de forma prática como um atacante pode tentar chutar as senhas de um sistema (força bruta) até conseguir acesso. Mas também é muito importante mostrar como nos protegermos desses tipos de ataques.

Mas então o que é um ataque de força bruta?
Imagine um cadeado com números e você tentando todas as combinações possíveis até conseguir abri-lo. No caso de um computador, um programa irá tentar várias combinações entre usuário e senha de forma rápida e constante até conseguir acessá-lo. Assim sendo, dependendo do sistema alvo, caso não haja nenhuma medida de proteção (como bloqueios de tentativas de acesso errado), o ataque poderá ter sucesso.

Qual foi o cenário escolhido?
Para fazer essa simulação sem riscos, foram utilizadas duas Máquinas Virtuais dentro do meu computador:
Kali Linux - É um sistema operacional que possui várias ferramentas relacionadas à segurança. Entre elas encontramos o Medusa, que tem a função de tentar realizar o login automaticamente no sistema.
Metasploitable 2 - Uma máquina virtual com vários problemas premeditados para aqueles que querem aprender sobre testes de penetração sem correr nenhum risco.
As duas máquinas virtuais estão rodando no meu computador e configuradas para trabalhar em uma rede interna, ou seja, elas não possuem acesso à internet ou à rede externa.

Vamos aos testes:
1. Ataque via FTP (File Transfer Protocol)
É um protocolo clássico de transferência de arquivos. Como o Metasploitable não possui nenhum tipo de bloqueio, qualquer tentativa de login é aceita. Podemos usar o Medusa para tentarmos realizar esse ataque de força bruta no sistema. Nele será possível testar diferentes combinações de usuário e senha até encontrar a que tem sucesso no sistema (neste caso específico, o usuário e senha validos são msfadmin/msfadmin).

2. Ataque em um Site (DVWA)
O DVWA é um aplicativo web criado para treinamentos em cibersegurança. Foi possível realizar esse tipo de ataque em um sistema com a menor segurança possível. Ou seja, o site permite qualquer quantidade de tentativas de acesso sem CAPTCHA e sem bloqueios da conta. Assim, é possível automatizar esse processo e tentar várias combinações de credenciais no formulário de login até encontrar aquela que dá certo.

3. Ataque em um serviço de compartilhamento de arquivos (SMB)
Esse protocolo é usado para comunicação entre pastas compartilhadas em um ambiente Windows. Em primeiro lugar foi possível realizar uma enumeração dos usuários do sistema sem precisar de sua senha. Também foi possível realizar outro tipo de ataque de força bruta: ao invés de tentar várias combinações de senhas em um único usuário (força bruta), foi usado o password spraying. Ou seja, a mesma senha é tentada em vários usuários simultaneamente. Esse tipo de ataque é mais discreto e normalmente passa despercebido pelos sistemas que possuem apenas um mecanismo de bloqueio após um grande número de tentativas falhas em um mesmo usuário.

Então o que isso significa?
Um ataque de força bruta só conseguirá sucesso em um sistema onde não tenha sido imposto nenhum tipo de restrição. Dessa forma, todos os serviços que não possuírem algum mecanismo de proteção contra tentativas repetidas de acesso estão sujeitos a esse tipo de ataque em um ambiente real. E isso torna ainda mais fácil o trabalho do atacante, pois muitas pessoas ainda usam senhas simples ou padrões nos seus sistemas.

Como nos proteger?
Bloqueio da conta após um número máximo de tentativas erradas de acesso.
Implementação de um CAPTCHA ou limite de tentativas no formulário de login.
Autenticação em duas etapas.
Não utilizar senhas padrões (como admin/admin).
Monitoramento e registro de tentativas suspeitas de login.
Não expor serviços como o FTP ou SMB à internet, deixando-os somente para a rede interna.

Ferramentas:
Kali Linux.
Medusa.
DVWA.
