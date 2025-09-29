## Configuração Inicial do Git

**git config --global user.name "exemplo"**: Adicionar o nome do usuário;

**git config --global user.email exemplo@exemplo.br**: Adicionar o e-mail;

**git config list**: Listar todas as configurações que o Git conseguir encontrar no momento;

**git config user.name**: Testar se o Git tem uma chave específica, nome/email/etc;

**git remote add origin https://github.com/FabioKido/git-commands**: Adicionar uma origin remota ao git local;

**git remote -v**: Ver a origin remota;

**git remote remove origin**: Remover a origen remota;

**git remote set-url origin git://repository.url**: Substituir ao invés de remover um remoto;

**git branch -m main**: Renomear o branch master para main, acho que server para outros;


## Comandos principais utilizados

**git status**: Mostrar o status no branch atual;

**git log**: Mostrar os commits realizados;

**git add . ou git add -A**: Adicionar todos os ajustes para stage;

**git add ./arquivo**: Adicionar um arquivo ou vários pelo nome;

**git fetch**: Verificar atualizações no remoto;

**git pull origin nome**: Fazer o pull de atualizações do remoto para o local;

**git push origin nome**: Enviar as atualizações do local para o remoto;


## Outros comandos importantes

**git branch**: Mostrar todos as branchs;

**git branch trabalho**: Criar uma branch de trabalho;

**git checkout main**: Ir para uma determinada branch, no caso, main;

**git show**: Mostrar atualização feita no último commit;

**git blame arquivo**: Ver todos os commits que mexeram nesse arquivo;

**git diff**: Mostrar alterações entre commits, commit e árvore de trabalho, etc;

**git clone https://github.com/FabioKido/git-commands.git**: Clonar um repositório;

**git reset HEAD~3**: Remover, 3 no ex, commits feitos em determinada branch;


## Para estudar

**git log --oneline**: Entender o que significa o comando quando tem o "--oneline";

**git rebase -i HEAD~2**: Entender como funciona o rebase. E suas flags, ex: -i;
