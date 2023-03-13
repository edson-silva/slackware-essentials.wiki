
O shell (Anotações de Aula) Curso Uirá Ribeiro

Todo o computador necessita de uma interface humana, no linux a mais simples dela é o shell. Em termos técnicos, o shell é um interpretador de comandos que analisa o texto digitado na linha de comandos e os executa produzindo algum resultado. 

O prompt do shell pode variar dependendo do usuario que esta utilizando o sistema no momento. O sinal $ significa que um usuario comum é que esta usando a máquina. O sinal # significa que o super usuario esta usando a máquina. O super usuário é o administrador do sistema linux. Ele é especfial porque tem poderes para fazer absolutamente tudo no sistema. 

Ele é conhecido como usuario root. Durante a exexcucao do bash são mantidas algumas variaveis especiais que contém alguma informação importante para a execucao do shell.

Em uma distribuição Debian nos 

A variavel $PS1. As mudanças na variável $PS1 não são definitivas. Sempre quando desligar a máquina esta configuracação vai desaparecer. 

Em ReatHat em Fedora e Centos existe um comando YUM e no YUM existe o pacote whatprovides. 


Estas variaveis são carregadas no início da execucao do bash e também podem ser configuradas manualmente em qualquer momento. A primeira variável que iremos abordar é a SP1 ou simplesmente Prompt String 1. Esta variável guarda o conteúdo do prompt de comando do bash quando ele esta pronto para receber comandos. 

Cada um destes caracteres é interpretado de forma especial. O \u é utilizado para representar o nome do usuário. o \h é utilizado para representar o nome do sistema (hostname) e o \w é o diretório corrente. 

Um exemplo para este prompt é: uira@notebook:home$

E se não achei o comando?

No Redhat /CentOS / Fedora digita:

$ yum whatprovides comando

No Debian /Ubuntu digita:

apt-file search comando

Qual shell será executado fica no etc/passwd. A definição de qual shel vai ser utilizado é no login do usuario. 

No passwd nos temos uma lista de usuarios. Estes usuarios são separados em colunas:

![](https://linuxhint.com/wp-content/uploads/2022/07/word-image-191728-1-768x381.png) 












