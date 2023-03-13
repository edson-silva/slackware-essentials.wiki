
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

No etc/passwd temos uma lista de usuarios. Este arquivo é separado em colunas. Na segunda linha a senha. Depois ID do usuário, depois ID do grupo. Um possível nome do usuário. O Diretório Home dele e por últimos nós temos aqui /bin/bash que define qual é o shell que o usuario vai ter quando se logar no sistema. 

Podemos ver que existe outros tipos de shell. Existe o /bin/false que seria um falso shell. Este usuário não vai ter um shell. O /usr/sbin/nologin também não esta disponível. São falsos shells, e quando coloca isto quer dizer que o usuário não deve logar no sistema. 

O bash é o shell mais utilizado no linux. Outra coisa importante para se saber é a sequência de scripts durante a carga do sistema. Quando o sistema ele lê, ele é carregado, ele vai olhar principalmente o arquivo /etc/profile. Este arquivo profile ele vai definir alguns parâmetros, ele vai definir um ambiente quando o usuário vai ter acesso quando ele logar em um shell. Cada profile vai ter uma sequência, vai ter um script diferente. Este arquivo é onde dedine as variáveis do sistema. Este arquivo não deve ser editado. Ele é onde define todo o ambiente do sistema. o etc/profile costuma ler o profile.d aqui temos outros escripts que costumas ser editados. É preciso pensar que estas são configurações globais, ou seja, afetam todos os usuários do sistema. Tanto etc/profile e etc/profile.d vão definir o ambiente de maneira geral. Depois de executar o profile e profile.d, depois que eles são carregados a máquina pode executar alguns scripts que estão no dirfetório home do usuário.

Profile afeta tudo. O /profile e o /profile.d. Depois disso a maquina executa alguns scripts que estão no home. Podemos também procurar pelo .profile


![](https://ubunlog.com/wp-content/uploads/2018/01/bashrc-con-simbolo.jpg)

O $PATH vai definir o caminho de execução dos programas. O Diretório $HOME do usuário. Se eu fizer o echo $HOME eu vou ver o diretório home que pode ser o /rooot


Todas as vezes que executamos o BASH executamos o arquivo bash.rc. E o bash.rc é onde podemos editar para colocar algumas coisas que você quer customizar o sistema operacional. Cada linux vai ter uma configuração diferente. 


![](https://www.google.com.br/url?sa=i&url=https%3A%2F%2Fwww.digitalocean.com%2Fcommunity%2Ftutorials%2Fbashrc-file-in-linux&psig=AOvVaw05IJ65pPcsQLqJr3v74l40&ust=1678808436732000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCMCm-_We2f0CFQAAAAAdAAAAABAh)









