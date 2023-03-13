![](https://www.google.com.br/url?sa=i&url=https%3A%2F%2Fwww.preprogrammer.com%2Flinux-filesystem-hierarchy-standard%2F&psig=AOvVaw1rFEOSTad9fMqJhWJqJa58&ust=1678829138013000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCOjUj4Xs2f0CFQAAAAAdAAAAABAV)
O shell (Anotações de Aula) Curso Uirá Ribeiro

Todo o computador necessita de uma interface humana, no linux a mais simples dela é o shell. Em termos técnicos, o shell é um interpretador de comandos que analisa o texto digitado na linha de comandos e os executa produzindo algum resultado. 

O prompt do shell pode variar dependendo do usuario que esta utilizando o sistema no momento. O sinal $ significa que um usuario comum é que esta usando a máquina. O sinal # significa que o super usuario esta usando a máquina. O super usuário é o administrador do sistema linux. Ele é especfial porque tem poderes para fazer absolutamente tudo no sistema. 

Ele é conhecido como usuario root. Durante a exexcucao do bash são mantidas algumas variaveis especiais que contém alguma informação importante para a execucao do shell.

Em uma distribuição Debian nos 






A variavel $PS1. As mudanças na variável $PS1 não são definitivas. Sempre quando desligar a máquina esta configuracação vai desaparecer. 
![](https://www.google.com.br/url?sa=i&url=https%3A%2F%2Fwww.linuxyogi.com%2Flinux-directory-structure-file-system-hierarchy%2Fpsig=AOvVaw1rFEOSTad9fMqJhWJqJa58&ust=1678829138013000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCOjUj4Xs2f0CFQAAAAAdAAAAABAP)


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


No bash.rc podemos alterar alguns arquivos para customizar. Um exemplo são a alias para ficar colorida. Ou para mudar alguns comandos. A maneira que eu tenho para tudo isso ficar permanente no shell é editar o bash.rc. Eu posso inclusive no bash.rc também colocar o comando echo com uma saldaçao. Por exemplo. Nos podemos mexer nestes arquivos, podemos customizar estes arquivos dentro do diretório home. O Bash history é um arquivo que mantém todos os comandos que foram digitados pelo bash. O comando é o .bash_history.  Pode-se também no history também ir no comando man e encontrar todoas as opções que existem no history. 

Se eu por exemplo usar o sinal de exclamação (!) ele vai trazer o último comando. Exemplo: !history - roda o ultimo comando digitado. 

Pode-se também utilizar o !?palavra (auxilia a encontrar uma determinada palavra no history). 

Se eu der um comando history | grep grub este comando vai trazer tudo que existe de grub que eu digitei no shell. 

E a vaiavel que serve para gravar os comandos digitados é o comando $HISTIFILE esta variável define quais os comandos 

PWD define quais os diretórios correntes. Vai definir quais os diretórios correntes. 

Variáveis - as variáveis no mundo linux podem ser criados a qualquer momento. Exemplo: eu posso criar uma variável chamada LIVRO="Certificacao Linux"  se eu der um echo $LIVRO vair vir a mensagem Certificacao Linux

Porém, neste caso, só este bash que esta em sexecução neste momento é capaz de mostrar esta variável. Qualquer programa filho do shell não vai ter acesso a esta variável a menos que eu exporte esta variável com o comando export

Toda vez que eu crio uma variável esta variável esta presa dentro do contexto do shell. Só este bash que é capaz de ler esta variável livro que eu acabei de criar, porque ela existe somente dentro do contexto do shell. Só este bash que é capaz de ler esta variável livro que eu acabei de criar. Porque ela so existe dentro do programa shell que eu criei agora. 

Se eu der um comando pstree por exemplo, esse bash ele tem acesso a variável livro. 

O export pode ser usado também para criar e exportar uma variável ao mesmo tempo. Todos os arquivos que estiverem abaixo desta variável na qual foi acrescentado o export poderá receber os dados dela. Se eu der um unset esta variável passa a não existir mais. 

Vamos ver a diferença entre aspas simples e aspas duplas. Se eu colocar aspas simples inves de aspas duplas, nas aspas simples vai ser interpretado literalmente. 


Como procurar ajuda no shell

O info também pode ser utilizado para conseguir ajuda no linux. O info geralmente existe só para os comandos oficiais do linux. 

Uma outra forma são os How-To. Nem sempre as distribuições tstalam os How-Tos como padrão.O How-To é uma fonte de informação do linux. 

Comando Locate - Por exemplo eu quero localizar o Ping.  Ele cria uma base de dados, ele roda todas as noites para criar uma base de dados. É util quando se esta procurando um arquivo no sistema. Pode-se forçar uma atualização na base de dados. 

O updatedb ele atualiza a base de dados do locate. 


Navegando nos Diretórios do Linux

O Filesystem Hierarchy Standard (FHS) - padrão de hierarquia de arquivos - é um padrão de hierarquia de arquivos - é um padrão mantido pela Linux Foundation que define a estrutura dos diretórios e seu conteúdo de Sistemas Unix-Like. 

Arvote de Diretórios - 

Comparando com o Windows, a organização dos diretórios no Linux é um pouco mais complexa. O sistema de arquivos no Linux é semelhante a uma árvore de cabeça para baixo.

No topo da hierarquia do linux existe um diretório raiz nomeado simplesmente como root e identificado como o sinal "/"


![](https://www.google.com.br/url?sa=i&url=https%3A%2F%2Fwww.linuxyogi.com%2Flinux-directory-structure-file-system-hierarchy%2F&psig=AOvVaw1rFEOSTad9fMqJhWJqJa58&ust=1678829138013000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCOjUj4Xs2f0CFQAAAAAdAAAAABAP)


Essa é a representação básica de hierarquia de arquivos do linux. No topo nós temos o root ou raiz da árvore de diretórios representados pela / . A partir deste diretório nós temos o diretório bin que contém os binários de uso geral. No /boot nós temos arquivos necessários para a carga do sistema, bem como a imagem do Kernel que é carregada durante a carga. O diretório dev é um diretório especial chamado de pseudo file system que mantém uma abstração do hardware dos dispositivos conectados na máquina como HDs, mouse, teclados, tela, etc, como se fosse um arquivo, de forma que facilita o acesso e o uso dos dispositivo.   
 






