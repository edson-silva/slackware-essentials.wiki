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




Essa é a representação básica de hierarquia de arquivos do linux. No topo nós temos o root ou raiz da árvore de diretórios representados pela / . A partir deste diretório nós temos o diretório bin que contém os binários de uso geral. No /boot nós temos arquivos necessários para a carga do sistema, bem como a imagem do Kernel que é carregada durante a carga. O diretório dev é um diretório especial chamado de pseudo file system que mantém uma abstração do hardware dos dispositivos conectados na máquina como HDs, mouse, teclados, tela,entre outros. Como se fosse um arquivo, de forma que facilita o acesso e o uso dos dispositivos. Este diretório é mantido pelo sistema Udev.   
O diretório etc contém arquivos de configuração do sistema.Ali fica a lista de contas do usuário, senhas, configuração de rede, e outra infinidade de arquivos.

No Diretório Home fica os diretórios dos usuários. Cada usuário tem um diretório no home onde ele pode, ler, escrever, guardar,seus próprios documentos. 

No diretório Lib e as vezes nos temos um Lib64 existem as bibliotecas do sistema.
 
O Diretório mnt serve para montar temporariamente o sistema de arquivos bem como o / mídia que está na representação, mas serve para montar os dispositivos removíveis como cd room, pendrive, entre outros. 

O diretório opt serve para guardar softwares de terceiros. Como banco de dados oracle, softwares de scaniamento, entre outros.

O Diretório proc é outro pseudo file system que contém arquivos que o kernel mantém, como configurações, parâmetros e diversas outras informações que o kernel disponibiliza para os usuários e aplicativos e comandos.

O diretório root é o Home do super usuário.Este diretório as vezes existe ou as vezes ele não existe na distribuição. 

O diretório sbin contem comandos de manutenção e supervisão do sistema. Ele é utilizado geralmente pelo superusuário o root.

O Diretório tmp contém arquivos temporários que são apagados quando o sistema reinicia. 

O diretório usr contém arquivos de usuários. 

O diretório var contém informações variáveis. Lá possui muitos subdiretórios como arquivos de log, caixa postais, spool de impressões. 

Vamos agora ver um pouco mais de cada um dos arquivos:

/bin

Arquivos Binários de comandos essenciais de usuários. Contém os comandos que podem ser utilizados pelos usuários e pelo administrador do sistema.
Contém os comandos que podem ser utilizados pelos usuários e pelo administrador do sistema.
São requeridos no modo mono-usuário ou de manutenção (single-user mode) e também pode conter comandos, que são utilizados indiretamente por alguns scripts. 

/boot
Arquivos necessários à carga do sistema. 
Este diretório contém tudo o que é necessário para carregar o sistema, exceto os arquivos de configuração e o gerenciador de boot. 
O /boot inclui o setor master de carga do sistema (master boot serctors) e arquivos de mapa de setor. A imagem do kernel geralmente fica neste diretório. 

/dev
Pseudo-Filesystem mantido pelo UDEV. Não existe fisicamente no disco. Dietório ondem ficam os arquivos que representam os disipositivos. Facilita o acesso aos dispositivos do sistema, como discos, cd-roms, disquetes, portas seriais, terminais, etc. 

/ etc

Arquivos necesários à configuração dos sistema São únicos e necessários para a carga. Arquivos com a lista de usuários, senhas, grupos, confifucação de rede e outros residem no /etc.

/etc/opt -> configuração dos pacotes em /opt
/etc/x11 -> configuração do xWindow
/etc/skel -> Diretório padrão para criar diretórios HOME
/etc/sgml -> configuração do SGML
/etc/xml -> configurcação de xml

/home  /root

Geralmente é neste diretório onde ficam os diretórios locais dos usuários.
O diretório /home descreve a localização sugerida para os diretórios locais dos usuários comuns

./root -> diretório home do super-usuário. O diretório /home é onde o usuário manda. Ali ele tem plena liberdade para escrever, apagar arquivos dentro do seu diretório home. 


/home    /root

Geralmente é neste diretório onde ficam os diretórios locais dos usuários.
O diretório /home descreve a localização sugerida para os diretórios locais dos usuários comuns. 
./root -> diretório home do super-usuário. 


/lib ou /lib<qual>
Arquivos de bibliotecas essenciais ao sistema, utilizados pelos programas e módulos do kernel. Dependendo  da arquitetura do processador (CPU), pode ter outro diretório com bibliotecas específicas para esta arquitetura.
/lib64 -> bibliotecas de 64bits

/mnt     /media    /opt

./mnt -> ponto de montagem temporário

./media -> ponto de montagem para mídias removíveis (Cd-Rom, etc)

./opt -> Destinado para aplicativos e softwares de terceiros. 


/proc

É um pseudo-filesystem, que é um sistema de arquivos virtual, que não existe fisicamente no disco.

O sistema de arquivo /proc é utilizado para manipular informação de processos dos sistema e também do próprio kernel. 
Vários comandos leêm informações de arquivos no /proc para trata e apresentar informações de fácil leitura para os usuários.

/sbin 
Este diretório contém arquivos essenciais ao sistema, como aplicativos e utilitários para a administração da máquina. Normalmente só o super usuário tem acesso a estes arquivos. 
O diretório /sbin tipicamente contém arquivos essenciais para dar boot ao sistema de manutenção. 


/srv
O diretório /srv são os arquivos de serviços providos pelo sistema. Geralmente os subdiretórios existentes em /srv são por protocolo como /srv/www/srv/ftp-data,etc


/tmp 
O diretório /tmp é utilizado para arquivos temporários gerados por aplicativos e comandos. 
Preferencialmente deve ser montado em uma partição separada, e ainda se puder em HDs SSDs.
Os arquivos do diretpirio /tmp são apagados a cada carga do sistema. 


/usr
O diretório /usr é a segunda maior seção do sistema de arquivos. Os arquivos deste diretório podem ser compartilhados por diversos sistemas compatíveis. 

./usr/bin -> comandos não essenciais disponíveis para todos os usuários.
./usr/include -> arquivos de cabeçalho (C/C++ .h)

./usr/lib -> Bibliotecas para os comandos em /usr/bin e /usr/sbin

./usr/lib<qual> -> outro formato de bibliotecas (exemplo: lib64)

./usr/local -> Destinado para arquivos locais

./usr/sbin -> Comandos não essenciais mais destinados ao super-usuario

./usr/share -> arquivos compartilhados de arquitetura

./usr/src -> código-fonte (ex.Kernel)


/var
O diretório /var é a maior hierarquia de diretórios no Linux. Ele contém arquivos com informação variável. Ele inclui arquivos e diretórios de ordem administrativa, contas de e-mail, arquivos de log e arquivos temporários e transitórios. 
Os principais diretórios do /var são: 
./var/cache -> cache de aplictaivos. Pode ser apagado.
./var/lib -> informação de estado de aplicação (dados que os programas manipulam enquanto são executados)
./var/lock -> arquivos de informação de uso exclusivo de dispositivos e outros recursos.
./var/log -> arquivos de log do sistema
./var/mail -> Caixas postais dos usuários 
./var/opt -> arquivos variáveis de softwares de terceiros. 
./var/run -> Informações do sistema. Seu propósito foi movido para /run e existe por questões de compatibilidade.
./var/spool -> Dados espertando para serem processados (e. Impressões)
./var/tmp -> arquivos temporários que precisam ser preservados entre rebots
/var/yp -> arquivos de dados do Network Information Service (NIS)


Vamos abordar agora alguns conceitos importantes como:

- O ´~´
- Uso do cd
- O .e o ...

O til "~" serve de referência para o diretório HOME do usuário logado.


Criar e mover arquivos e diretórios 

O primeiro é o ls lista os diretórios e arquivos. Ele lista em colunas os diretórios. em alguns terminais que trabalham com cor.

Temos também o ls -l  temos informações relativas às permissões daquele arquivo e diretório. Temos informaçoes sobre o dono do arquivo, do grupo e dos usuários. 

Se eu quiser ver os arquivos escondidos eu preciso colocar um -a. E irão aparecer os arquivos escondidos. 

Se eu der ls -la aula ele irá me mostrar o conteúdo do arquivo aula.

Se eu colocar ls -dl aula ele vai me mostrar somente este diretório sem mostrar o conteúdo do diretório. 
 
o Linux trabalha com a referência . (ponto) que significa que nós estamos tratando do diretório corrente. 
 E o .. (ponto ponto) significa uma abrevisação do diretório anterior.

Se eu der um ls .. eu virei o diretório raiz (se eu estiver no diretório /root) 

Outro comando importante é o comando cd  (no cd pode-se trabalhar com caminhos relativos  ou seja ../tmp  ou posso trabalhar com caminhos absolutos.

Toda vez que você der um cd ~ ele vai voltar para o diretório raiz, ou seja para o diretporio home do usuário. Algumas vezes para o /root

mkdir - cria-se diretórios.
podem ser criados vários diretórios dentro dos diretórios.

se você der esta opção do mkdir -p dir1/dir2/diir3/dir4  você irá criar vários destes diretórios. 

eu posso sair de vários arquivos utilizando o cd /
ou posso utilizar o cd ..
ou poderia sair daqui utilizando o ../../../  que faz referência ao diretório.

#!/bin/bash diz ao shell que esse script deve ser interpretado pelo bash

O Linux ele trata tudo como arquivo, até mesmo o diretório. Sendo assim, o comando file pode ser utilizado para qualquer conteúdo. 

O file pode ser utilizado para todos os conteúdos de todos os conteúdos de um determinado diretório. 

Vamos então começar a falar sobre coringas:

se eu der esta comando file /etc/*     (eu vou ver todos os meus tipos de arquivos do meu diretório etc, onde fica as configurações do sistema). File pode então ser utilizados para diretórios sem problema algum. 

Um outro comando seria: ls -l /usr/bin/*.sh  (ou seja eu quero todos os arquivos de /usr/bin que terminam com sh) e ai vão ser listados todos os arquivos que terminam com sh. 

Ou entao eu posso utilizar um outro comando: ls /usr/bin/*?h  ( neste caso irá listar todos os comandos que terminem com interrogação h. Ou seja, pode trazer antes de h qualquer letra.

Ou então posso utilizar o seguinte comando:  ls /usr/bin/[a-n]*.?h  (neste cado posso listar os arquvios de /usr/bin/ que vão de a até n e terminem com h e tenham antes qualquer letra. 

Podem então ser feitas várias combinações. 

O próximo comando é o comando touch ele vai servir ou para criar arquivos ou para mudar a data de modificação de um determinado arquivo. 

Comando:  touch -t 202305111225 hello  (modifica o ano, o mês, o dia, a hora e os minutos do arquivo hello)

Também pode utilizar simplesmente touch hello e muda a data do arquivo para a data e hora de agora. Com o comando touch hello

Comando cp que faz cópia de arquivos de um lado para o outro. 

Para copiar algo, sempre precisa informar a origem e o destino dos arquivos. Todas as vezes que se copia era preciso dar a origem e o destino.

Cp ../hello /root/diretorio

cp ../meuscript  .   ( copia o arquivo meu escript para o diretório corrente).

cp também pode ser utilizado com os coringas. (pode-se utilizar com as chaves, com o ponto de interrogação, com o asterisco).


O cp tem uma opção menos i ( -i ) quando um arquivo já existe eu vou perguntar se ele deve subscrever ou não.  

Se eu utilizar o comando: cp -rf /etc .  ( ele iria somente sobrescrever forçando sem perguntar nada). 

Eu também posso utilizar o comando:  cp -ru /etc .  ( neste comando ele somente vai copiar os arquivos novos). 

Comando MV (serve para mover ou renomear os arquivos). Vamos supor que eu queira mover um diretório para outro diretório corrente:

eu dou o seguinte comando>  mv ../helloword.c  .  ( ou seja, vou mover helloword.c para o diretporio corrente).

Arquivamento de Arquivos e Compactadores

O Comando tar serve para juntar arquivos e diretorios em um unico arquivo. 

comando:  tar cfv log.tar /var/log   (feito isto o meu linux vai criar o backup que eu poderei visualizar no comando ls -hl no qual eu vou colocar no arquivo log.tar
ou tar tfv log.tar 
e eu vejo meu arquivo o ls -lh var/
ele preservou a estrutura dos diretórios

xz pode ser usado para compactar
bzip2 também pode ser usado para descompactar

no comando:  tar cfvz log.tar.gz/var/log

tar cfvj log.tar /var/log

Observe que o bzip2 é mais lento que o gzip

Comando: tar cfvj log.tar.xz /var/log

comando: tar cfvj log.tar.xz /var/log

comando tar xvzJ (J maiúsculo no tar se ele usar o xz)

comando: tar xvJ log.tar.xz

O gzip pode ser usado para compactar
O bzip2 pode ser usado para compactar

comando bzip2 log.tar

O xz ele também pode ser usado para compactar

xz -d log.tar.xz

Procurando e extraindo dados de arquivos:

Comando cat - lista o conteúdo de arquivos
Comando Tac - lista o conteúdo de arquivos na ordem reversa
Comando More - Comando more mostra o conteúdo de forma paginada

Comando less - também pagina o conteúdo e permite buscar palavras.

Comando sort - ordena um arquivo em ordem alfabética.

O sort ordena números, mas pelo primeiro caracter, e não em ordem crescente. 

comando sort -n numeros.txt  ( o sort ele não grava o arquivo, ele não altera o arquivo que você esta trabalhando). Para isto, eu teria que enviar para determinados arquivos ordenados. Para gravar em um arquivo eu teria que enviar para um outro arquivo.

comando:  sort -n numeros.txt > numerosordenados.tx

ai sim, dando um comando: cat numerosordenados.txt passa-se a ter a resposta.

Outro comando é o wc ele imprime o numero de linhas, palavras e bytes de um determinado arquivo.

wc -w feijoada.txt  ( conta o numero de palavras que existem em feijoada.txt)

wc -c feijoada.txt ( conta o numero de caracteres de um arquivo)

wc feijoada.txt ( se eu der o wc sem nada ele vai informar o numero de  linhas, palavras e caracteres de um determinado arquivo.

comando: ls -al | wc -l

Comando cut corta linhas de um arquivo.

comando cut -d: -f1 cientistas.txt

naqueles comandos que existem conteúdos separados por , ; o cut é muito útil. 

vamos supor que eu queira somente a primeira linha de um seguinte arquivo:

Desta forma eu dou o seguinte comando: cut -d: -f1 /etc/passwd  ( com este comando eu passo a ter uma lista somente com a primeira coluna)

comando: cut -d: -f1,5/etc/passwd ( com este comando eu passo a ter uma lista com a primeira e com a 5 coluna).

Em um outro comando:  wc -l messages

comando head ( possibilita ver somente o início das linhas de um arquivo)

A opção "-n" indica o numero de linhas do início do arquivo.

O comando tail mostra a cauda, o final do arquivo.

O comando head -n 50 messages 

O tail é muito utilizado com a opção -f 

Exemplo de comando:  tail -f /var/log/ngnix/acess.log  (tem-se aqui o log do servidor web - toda vez que um arquivo é imprementado surgem novas informações).

Expressões Regulares:

Uma expressão regular é um método formal de se especificar um padrão de texto a ser procurado em um ou mais arquivos. É uma composição de caracteres com funções especiais, que agrupados entre si com caracteres literais e números, podem formar uma expressão que o shell pode entender e buscar.

As expressões regulares são úteis para:

buscar ou validar textos variáveis como>
- Numero de endereço IP
- Endereço de E-mail
- Endereço de Internet (URL)
- Dados na coluna em um texto
- Dados que estão entre <tags> </tags>
- O número de CNPJ, RG, CPF, etc
- Data e horário; 

Além de saber a diferença entre expressões regulares, é preciso ainda que saiba a diferença entre grep, egrep e fgrep.

grep: pode ser usado para procurar expressões regulares simples.

egrep: utilizado para procurar expressões regulares simples e avançadas.

fgrep: não pode ser usado para procurar expressões regulares. Rápido em procurar coisas literais. 

Vamos ver quais caracteres são utilizadas para expressões regulares:

\ A contra-barra é utilizada para informar que o caractere imediatamente após, deve ser interpretado como literal.

^ O acento circunflexo é utilizado para indicar o início de uma linha.

$ O cifrão é utilizado para indicar o final de uma linha

? Zero ou uma ocorrência do caracter são válidos

* Zero ou uma ou mais ocorrências são válidas

+ Pelo menos uma ou mais ocorrências são válidas.

O + ele não permite zero ocorrências. É necessário pelo menos uma.

Verde|amarelo. O | representa o ou

a {2} Procura por duas ocorrências do "a" consecutivas

a {2,5} Procura ṕor duas até cinco ocorrẽncias do "a" consecutivas.


Você também pode usar os colchetes [aeiou] Uma sequência de caracteres dentro de colchetes é interpretada como todos os caracteres individualmente são válidos para a busca. 

[a-z] O sinal menos indica que um intervalo entre "a" e "z" são válidos.

[0-9] Indica que qualquer número de zero a nove é válido para a busca

E você precisa tomar cuidado com o chapelzinho dentro de colchetes, [âbc} isto indica que qualquer caracter menos os caracteres abc são válidos na busca.
[^abc] Indica que qualquer caractere menos as letras a,b,c são válidas na busca.

/palavra/ Indica que a palavra procurada deverá ser separada por espaços na esquerda e direita. 

.   O ponto-final indica que qualquer caractere é válido, menos uma linha em branco.

Vamos ver a diferença entre aspas simples e aspas duplas

palavra="bonito"
echo $palavra
bonito

grep

cat /etc/passwd | grep uira (poderá ajudar a encontrar todas as ocorrências da palavra Uira)

a primeira opção do grep que é preciso saber é o -i 
o comando fica assim: grep uira /etc/passwd ( fará com que procure por maiúsculas ou minusculas da mesma expressão)

comando grep "bash$" /etc/passwd (eu queto todo mundo cuja a última linha é bash)

Uma opção importante é o -v ( o -v vai inverter a procura) Vai trazer todos os logins de usuário que não tem o shel como bash

A opção -i para ignorar se é maiúsculo ou minúsculo e por isso vai fazer com que o grep demore bem mais.

E também posso utilizaro grep para fazer procura em diretório.

grep "umask" /etc/* ( vai procurar todos os arquivos que tem a palavra umask). Agora eu vou mandar para uma saída de erros.

grep "umask" /etc/* 2>/dev/null (agora eu tenho os arquivos que contém o umask)

O grep é muito útil para fazer procura simples por determinadas coisas dentro dos arquivos. O grep ele tem um irmão que é chamado por egrep e ele funciona vasicamente pelo egrep

comando:  egrep "[0-9]{3}\.[0-9]{3}\.[0-9]{3}\.[0-9]{3}\" messages

O certo é que esta expressão regular não esteja totalmente correta para encontrar um ip./   O numero ip pode ser desde 1.1.1.1 até 255.255.255.255   então podem ter várias variações dentro deste range.

Vamos ver agora como é o uso do * ? e do + 

comando: egrep "[lL]?" feijoada.txt

comando: egrep "[lL]+" feijoada.txt ( se eu trocar por mais ele vai buscar somente de fato as palavras que tem a letra l - tanto faz maiúscula ou minúscula). Posso até tirar o mais e minha busca se mantém. 

[^lL] chapeuzinho depois de uma chave significa negação. 

comando: egrep "(Vader | walker)" starwars.txt ( nesta procura irá trazer vawer ou walker) 


Condutores de Redirecionamento

Existem três conceitos muito importantes no linux. O primeiro é a entrada padrão. Tudo que é o fluxo de dados que vai ser recebido, tratado e processado por um determinado programa. 

Saída padrão - é tudo aquilo que o programa devolve, processa. Que coloca na tela ou terminal. Nós temos uma outra situação de saída padrão que é a saída de erros. Geralmente pode também separar a saída padrão da saída de erros.

no ls /dev/std *

Nós temos uma saída padrão  que é o /dev/stderr onde é sempre referenciado como 2. Toda vez que vemos uma saída como 2 nós temos a saída de erros. 

A primeira situação que nós vamos ver aqui é a entrada padrão: nós podemos utilizar a entrada padrão de um determinado comando. 

comando: ls -l | grep ( nós temos aqui um condutor que conduz a saída de um comando com a entrada de um comando tudo que tem a palavra numero).

Um outro exemplo: 

comando:  myxql -uroot -psenha -d banco < sql.txt ( este é um exemplo de uma entrada padrão) para um determinado programa, que você pode ter ai. 

Se eu tiver um -ls > lista ( eu tenho aqui arquivos listados enviados para um arquivo chamado lista - sendo agravado através de uma lista padrão). 

Esta lista padrão pode sobre uma adição com >> ( neste caso será adicionado na sequência)

Eu também posso utilizar o cat para criar um arquivo. 

comando: cat > arquivo

(abre-se um arquivo e tudo que digitar pode ser gravado neste arquivo)
depois o texto é enviado para um outro arquivo.

comando:  cat numeros.txt | sort -n

comando: find / ~user uiraribeiro 2>/dev/null  (o find procura os erros no usuário uiraribeiro e envia para o arquivo /dev/null)

comando: ls -l | tee completa | grep err > parcial ( co comando tee lê alguma coisa do standard 

comando: ls -l /etc | tee listacompleta | grep host  ( eu quero listar o conteúdo do diretório /etc e quero gravar em um diretório chamado lista completa, com todo o conteúdo de /etc e mandou para a saída padrão para que somente o que tivesse a palavra host fosse listado.

Então o pipe (|) vai servir como junção de alguma coisa para outra coisa. Neste caso como parcial de um outro comando para ser executado em outro arquivo.

Xargs - ele cria e executa linhas de comandos a partir da entrada padrão.  primeiro cria-se um diretório chamado teste, vou entrar dentro de teste. Primeiro se cria o diretório chamado teste, vou entrar dentro de teste e crio um diretório para cada usuário que eu tenho no linux.

Comando: cat /etc/passwd | cut -d: -f1 | xargs mkdir ( como resultado tenho um diretório para cada usuario)

comando: find / -name *.so | xargs ls -l  ( eu dou este comando e ele vai lista todas as informações - detalhes sobre as bibliotecas) se eu fosse dar somente o find sozinho eu teria somente uma lista com os arquivos. 

Diretiva # !

A primeira característica de um script é a diretiva #!  que indica qual é o interpretador que será usado para ler e interpretar o script. Para scripts de shell, é comum #!/bin/bash ou #!/bin/sh

Outros interpretadores podem ser invocados pela linha "#!":  #!/usr/bin/perl dentre outros

No caso do script de shell, esta linha faz com que um novo processo do shell seja executado para interpretar o script

 Herança 

No caso de scripts de shell, quando um novo shell é invocado para interpretar e executar o script, há a herança de variáveis exportadas com o comando "export" do shell pai ( que chamou o scipt) e o shell filho ( que de fato executa o script).

A herança é um caminho único de processo pai para processo filho. Um script não passa variáveis para o shell pai.

Variáveis Especiais 

Variáveis especiais que podem ser utilizadas:
$0 - Retorna o nome do script que esta sendo executado.
$1-$9 - Retorna os parâmetros passados na linha de comando.
$# - Retorna o número de parâmetros passados.
$? - Recupera o valor de retorno do último comando.
$$ - Retorna o número do PID(Process ID) do processo em execução.

Comando test 
O Comando test é uma grande ferramenta para testar arquivos, permissões, textos, números, etc.

Ele pode testar diversas condições através de expressões. Ele fornece o resultado do teste através da variável de retorno.

If test

O comando if serve para executar algo se determinada condição for satisfeita.
Mas diferente de outras linguagens, no shell script  o if testa um comando e não uma condição.
Para testar condições devemos utilizar o comando test em conjunto com o if.
No if, os colchetes [ ] podem ser usados no lugar do comando test

Alguns condições possíveis são:

-eq Igual
!= Diferente
-gt Maior
-lt Menor
-d Se o arquivo for um diretório
-e Se existir o arquivo
-z se o arquivo estiver vazio
-f se o arquivo contiver algum texto
-o Se o usuário for dono do arquivo
-r Se o arquivo pode ser lido
-w Se o arquivo pode ser alterado
-x Se o arquivo pode ser executado

Uso de loops utilizando o for

O comando for permite que laços sejam feitos, para que um ou mais comandos sejam executados, até que uma determinada variável percorra todos os valores de uma dada lista.

for alguma coisa; do
   faça algo
   faça outra coisa
done

Uso de loops utilizando o while

O while testa continuamente uma expressão, até que ela se torna falsa. 

Exemplo:
variável="valor"
while[$variavel="valor"]; do
   comando1
   comando2
done

Comando echo imprime algo na tela
#!/bin/bash

echo "meu ID de usuario é: $UID"
echo "Meu PID é: $$"
echo "A variavel TESTE é: $TESTE"
Autor="Uira Ribeiro"
echo "O autor é $autor"

depois executa ./script1

mas antes muda as permissões com comando: chmod +x script1

Uma variável só fica disponível para os programas se for exportada.

usa-se o comando export Teste para que esta variável possa ser usada por outros programas.  

Se dentro de um outro script utiliza-se uma variavel que foi criada anteriormente ocorre o que chamamos de herança. A herança somente pode ocorrer de pai para filho. A herança é de mão única, ela somente sai do processo pai para o processo filho. Qualquer coisa que seja criada no processo filho de variáveis vai ser perdido assim que o computador for desligado. 

O -m cria o diretório home -d diz qual será o diretório home -c para comentário -s diz o shell

Exemplo de código em Shell Script

#!/bin/bash
useradd -m -d/home/$1 -c"$2 $3" -s/bin/bash $1
passwd $1


depois é preciso trocar as permissões: chmod +x criarusuario 
depois executa com o ./criausuario






































  
























































































 
































 





 





 


 



   
 






