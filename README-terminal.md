# Comandos gerais

**pwd**: Mostrar o diretório atual; 

**clear**: Limpar a tela;

**exit**: Sair do terminal;

**top**: Mostrar processos/tarefas do sistema;

**kill -9 pid**: Matar processos/tarefas do sistema, "pid" é o id numérico do processo;

**lsof -i :3000**: Matar processos/tarefas do sistema pela porta que o processo está usando. Mas é melhor o comando kill, mostrado acima;

**firefox**: Executa um programa, mas trava o terminal;

**firefox &**: Executa um programa em background, sem travar o terminal;

**ps**: Somente mostra os processos do usuário logado e ligados ao terminal;

**systemctl status nome_serviço**: https://www.cyberciti.biz/faq/systemd-systemctl-view-status-of-a-service-on-linux/;

**apt-cache show firefox**: Este comando fornece a descrição do pacote, suas dependências, o nome de seu mantenedor, etc;

**df -h**: Obter informações sobre o uso do espaço em disco do sistema, mostrado em porcentagem e quilobyte (KB);

**du -s /home/user/Documents**: Verificar quanto de espaço um arquivo ou diretório ocupa;

**ss**: Mostras os sockets(tcp, udp, ssh). Mostra as portas sendo utilizadas, nesse sentido;


## Observações

- Instalar o htop, é melhor que o top para visualizar os processos, etc;

- Instalar o vim, o vim é uma melhoria para o vi;

- Instalar o netcat, usado para testar serviços em um servidor(ex: ssh, apps, tcp/http, etc...);

- Comandos do vi:
    ":q" ou ":x": Sair do editor;
    ":w": Salvar o arquivo e permanecer no editor;
    ":wq": Salvar arquivo e sair;
    ":q!": Sair a força sem salvar;
    "i": Precioná-la para inserção de conteúdo no arquivo;
    "d": Precioná-la a cada duas vezes apaga uma linha;
    "/": Localizar um conteúdo em uma linha do arquivo;
    ":5": Pular para a linha 5 do arquivo;
    "esc": Precioná-la para sair da inserção "i";

- Flags/parâmetros do comando "PS":
    a:  Mostra os processos em execução ligados a um terminal, de todos os usuários;
    -a:  Mostra os processos em execução ligados a um terminal, menos os processos de sessão;
    -e, -A:  Mostra todos os processos;
    -u:  Mostra a lista de processos incluindo o nome dos usuários donos dos processos e início das execuções, percentual de CPU utilizada, percentual de memória utilizada e terminal associado;
    -x:  Mostra a lista de processos, incluindo aqueles que não têm um terminal associado a ele. Útil para visualizar processos servidores (daemons);
    -f:  Mostra os processos em forma de árvore. Muito útil para identificarmos a relação de processo pai e filho entre os processos em execução;
    -H:  Mostra hierarquia dos processos em forma de árvore;


# Comandos de diretórios/arquivos

**./arquivo**: Executar um arquivo se tiver permissão de execução ou "x", usado muito em scripts;

**bash script.sh**; Executar arquivo do tipo .sh, se não tiver o comentário funcional "#!/bin/bash" no arquivo;

**touch nome_arquivo**: Criar um arquivo;

**mkdir nome_pasta**: Criar um diretório; 

**cd**: Navegar pelos diretórios;

**cd ..**: Voltar um diretório;

**cd ../../**: Voltar dois diretórios, barra no final é opcional, pois já está no diretório final;

**ls**: Listar o conteúdo de um dirertório;

**ls /pasta**: Listar o conteúdo de um dirertório sem estar no diretório em si;

**ls -a**: Faz o mesmo que o anterior mostrando arquivos ocultos também;

**ls -l**: Listar em detalhes os arquivos;

**ls -lh**: Listar em detalhes os arquivos e seus tamanhos;

**ls \~**: Listar o conteúdo do diretório home;

**ls -d \*/**: Listar somente diretórios;

**ls \***: Listar o conteúdo do diretórios com seus subdiretórios, usa-se o asterisco "\*" no final;

**ls -t**: Listar os arquivos ou diretórios e ordená-los pela última data e hora de modificação em ordem descendente;

**ls -tr**: Inverter a ordenação do comando "ls -t";

**ls -S**: Listar arquivos ou diretórios e ordená-los por tamanho de arquivo em ordem descendente;

**ls -Sr**: Inverter a ordenação do comando "ls -S";

**ls -s**: Listar arquivos e diretórios e seus tamanhos;

**ls -R**: Listar arquivos e diretórios recursivamente até o último;

**ls -l -tr**: Listar em detalhes e pela última data e hora de modificação de forma crescente;

**ls > output.txt**: Gravar a listagem em um arquivo, ppode se usar qualquer flag/parâmetro/argumento, ex: "ls -a > arquivo.txt";

**ll**: Outra forma de listar/ver os detalhes dos arquivos;

**echo**: Exibir uma mensagem, podendo exibir direto em um arquivo, ex: --echo Olá mundo! > mensagem.txt--, irá criar ou editar o arquivo com o texto;

**cat**: Ler um arquivo e ver seu conteúdo na tela;

**more**: Ler um arquivo e ver seu conteúdo na tela também;

**cp**: Copiar um arquivo, ex: --cp 1-pasta/arquivo.txt 2-pasta/.--;

**mv**: Mover um arquivo para outro lugar, ex: --mv 1-pasta/arquivo.txt 2-pasta/.--, renomear um arquivo, ex: --mv arquivo.txt arquivo2.txt--;

**rm**: Apagar arquivos, ex: --rm arquivo.txt--;

**rm -r**: Apagar pastas recursivamente, ex: --rm -r pasta--;

**rm -rf**: Apagar pastas recursivamente e forçadamente caso um arquivo esteja atrapalhando a remoção, ex: --rm -rf pasta--;

**rm -rf \***: Apagar todos os arquivos e pastas a força, usa-se o asterisco "\*" no final;

**tar -zxvf arquivo.tar.gz**: Extração de arquivos .tar.gz;

**tar -xvf arquivo.tar.xz**: Extração de arquivos .tar.xz;

**find ./pasta -name arquivo.txt**: Usado para buscar arquivos em diretórios;

**locate**: Usado para buscar arquivos. Flag/argumento "-i" se colocado serve para ele ignorar o case-sernsitive na busca;

**grep palavra arquivo.txt**: Encontrar uma palavra pesquisando todo o conteúdo de um arquivo específico;

**diff -i arquivo1 arquivo2 **: Compara o conteúdo de dois arquivos linha por linha. Depois de analisar esses arquivos, ele vai mostrar as linhas que não são comuns entre eles.

**hostnamectl set-hostname "novo_nome"**: Alterar o hostname da máquina. Tem que ser sudo;

**wget https://wordpress.org/latest.zip**: Baixar arquivos de forma simples para sua máquina. Tem que instalar o wget;


# Comandos de permissões/usuário

**whoami**: Mostrar o usuário atual;

**sudo su**: Entrar em modo de super usuário ou "root";

**sudo comando**: Força o sistema a entender/executar um comando com a permissão de root;

**groups user**: Listar todos os grupos do usuário, se não passar o usuário, mostra todos;

**chmod**: Modifica as permissões de arquivos e pastas;

**chmod +x arquivo**: Adicionar a permissão de execução "x" em um arquivo;

**chmod 777 arquivo**: Adicionar todas as permissões em um arquivo;

**chmod 700 arquivo**: Adicionar todas as permissões em um arquivo apenas ao seu usuário;

**sudo chown root:root arquivo**: Muda o usuário dono e o grupo, precisar ser executado pelo root;


## Observações

--drwxrwxr-x 2 quido quido 4,0K fev 18 12:37 pasta--:

- O "d" significa que é um diretório, sem o "d" é um arquivo;
- O "rwx" significa respectivamente as permissões de "read, write, executable/execute";
- O primeiro conjunto de permissões(bem como o primeiro quido) significa as permissões do usuário dono e o seu usuário dono;
- O segundo conjunto de permissões(bem como o segundo quido) significa as permissões do grupo de/do usuário e o seu grupo de/do usuário;
- O terceiro conjunto de permissões significa as permissões para todos;
- No exemplo acima, tem se as permissões: Usuário(read, write, execute), grupo(read, write, execute) e todos(read, execute);
- Valores das permissões: read "r" = 4, write "w" = 2, execute "x" = 1
- Para modificar as permissões de um arquivo deve-se entrar com o comando "chmod" mais o valor das permissões para o usuário, grupo e todos. Ex, --chmod 752 arquivo--, terá a permissão "-rwxr-xr--" o arquivo;
- Ou seja: Usuário(read, write, execute), grupo(read, execute), todos(read);

--chown root:root arquivo--:

- Precisa ser executado em modo root;
- O arquivo deixará de pertencer ao um usuário/seu grupo e pertencerá ao usuário root/grupo root;


# Informações Valiosas

Sobre portas de processos:
Para acessar aplicações com a porta definida abaixo de 1024 precisa-se de permissão de admin(root).
Por isso a maioria usa portas 3000 e acima, ou seja, usam apenas portas autas.

References: https://www.youtube.com/watch?v=dNnZUbZ9IaE&list=PLjS7DS1TxzJJdM8aP-BJeHOGte9FoQ8on&index=1
