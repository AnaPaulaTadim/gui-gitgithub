Guia prático · Git e GitHub

# Guia Prático de Git e GitHub

Logo do GitHub

Ana Paula dos Santos Tadim · Ciência da Computação · UFOP

Do primeiro commit ao pull request: os conceitos, os comandos e o que cada um faz, com exemplos de terminal para você seguir passo a passo.

[Conceitos](#conceitos)[Instalação](#instalacao)[Repositório](#repositorio)[Staging](#staging)[Commit](#commit)[Desfazer](#desfazer)[.gitignore](#ignorar)[Branches](#branches)[Merge](#merge)[Conflitos](#conflitos)[GitHub](#github)[Clone e pull](#clone)[Pull request](#pr)[Fork](#fork)[Resumo](#resumo)

## Git e GitHub: o que são e para que servem

### Git

É um **sistema de controle de versão**. Ele registra quem alterou o quê, quando e o que mudou em cada arquivo. Em vez de criar várias cópias da pasta (*projeto-final*, *projeto-final-agora-vai*…), você guarda pontos da história do projeto e pode voltar a qualquer um deles.

Quando duas pessoas mexem no mesmo projeto, o Git ajuda a juntar as alterações sem apagar o trabalho de ninguém. Ele funciona no seu computador, mesmo sem internet.

### GitHub

É um **site que guarda uma cópia remota** dos repositórios Git. Serve como backup, permite acessar o código de qualquer lugar e mostrar seus projetos para outras pessoas.

Também oferece ferramentas para equipes: **pull requests** (pedidos de revisão e fusão de código), **issues** (lista de tarefas e problemas) e controle de quem pode acessar cada repositório.

### Repositório

É a pasta do projeto acompanhada pelo Git. O histórico fica guardado numa pasta oculta chamada `.git`, dentro do projeto. É ela que transforma uma pasta comum em um repositório.

### Commit

Um commit é uma **fotografia do projeto em um momento**, com uma mensagem que descreve a mudança. A cada nova funcionalidade, como "forma de pagamento", você faz um commit. É como salvar o jogo a cada fase: se algo der errado, você volta para o último ponto salvo.

Commit

### Os três estados de um arquivo

Antes de virar commit, uma alteração passa por três etapas:

**Por que existe o staging?**Ele deixa você escolher exatamente o que entra em cada commit. Se você alterou cinco arquivos, mas só três fazem parte da mesma tarefa, coloca esses três no staging e faz um commit só com eles. Assim cada commit conta uma mudança completa e fácil de entender, e nada vai para o histórico sem você conferir.

### Branch

Uma branch é uma **linha do tempo paralela**, criada a partir de um ponto do histórico. Nela você desenvolve uma funcionalidade nova, faz testes ou corrige erros sem mexer no código estável da linha principal (`main`). Quando o trabalho está pronto e testado, as alterações são unidas de volta à `main` com um **merge**.

Branch

## Instalação e configuração

Acesse [git-scm.com/downloads](https://git-scm.com/downloads), escolha o seu sistema operacional e instale. No Windows, o instalador traz o **Git Bash**, um terminal onde todos os comandos deste guia funcionam. No Linux, use o gerenciador de pacotes (por exemplo, `sudo apt install git`).

### Confirme a instalação e apresente-se ao Git

Primeiro, confira se o Git está instalado. Depois, informe seu nome e e-mail: eles aparecem em todos os commits que você fizer. Use o mesmo e-mail da sua conta do GitHub.

A opção `--global` vale para todos os repositórios do seu computador, então você só faz isso uma vez.

A última configuração define `main` como nome da branch principal nos repositórios novos. Sem ela, algumas instalações ainda usam `master`.

```
$ git --version
git version 2.43.0
$ git config --global --list
# ainda não há configurações:
!r fatal: unable to read config file '/home/maria/.gitconfig': No such file or directory
$ git config --global user.name "Maria Silva"
$ git config --global user.email "maria@email.com"
$ git config --global init.defaultBranch main
$ git config --global --list
user.name=Maria Silva
user.email=maria@email.com
init.defaultbranch=main
```

**Dica**Se uma saída do Git ocupar a tela inteira e o terminal parar esperando, aperte `q` para sair. Isso acontece com comandos de lista longa, como o `git log`.

## Criando um repositório

### Crie as pastas dos projetos

`mkdir` cria pastas e `cd` entra nelas. Para voltar uma pasta, use `cd ..`. Para ir direto para uma pasta vizinha, use `cd ../nome-da-pasta`.

Se quiser renomear uma pasta, use `mv nome-antigo nome-novo`.

```
$ mkdir projeto-1
$ mkdir projeto-2
# opcional: renomear
$ mv projeto-2 projeto-02
$ cd projeto-1
# voltar e entrar na pasta vizinha
$ cd ../projeto-02
$ cd ../projeto-1
```

### Transforme a pasta em repositório

Dentro da pasta do projeto, rode `git init`. O Git cria a pasta oculta `.git`, onde guarda todo o histórico.

Para vê-la, use `ls -a`, que mostra também os arquivos ocultos. Não é preciso mexer no que está lá dentro: basta saber que ela existe e que apagá-la apaga o histórico.

Muitos terminais e editores mostram o nome da branch, como `(main)`, quando você está dentro de um repositório.

```
$ git init
Initialized empty Git repository in /home/maria/projeto-1/.git/
$ ls -a
.  ..  .git
```

### Em um projeto que já existe

O `git init` também funciona numa pasta que já tem arquivos. Aqui, criamos dois arquivos em `projeto-02` e só depois iniciamos o repositório.

O `git status` mostra que o Git encontrou os arquivos, mas ainda não os acompanha (**untracked**). Eles aparecem em vermelho.

`touch` cria um arquivo vazio no Linux, no macOS e no Git Bash. No PowerShell do Windows, use `New-Item index.html`.

```
$ touch index.html
$ touch estilo.css
$ git init
Initialized empty Git repository in /home/maria/projeto-02/.git/
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
!r 	estilo.css
!r 	index.html

nothing added to commit but untracked files present (use "git add" to track)
```

## Colocando arquivos no staging

### Veja o estado e adicione arquivos

Um arquivo recém-criado começa como **untracked**: o Git sabe que ele existe, mas não acompanha suas mudanças. Um arquivo já acompanhado que você alterou fica como **modified**. Os dois aparecem em vermelho no `git status`.

`git add nome-do-arquivo` coloca o arquivo no staging. No `git status`, ele passa para *Changes to be committed* e fica verde.

```
$ touch index.html
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
!r 	index.html

$ git add index.html
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
!g 	new file:   index.html
```

### Tire um arquivo do staging ou adicione tudo

Adicionou algo por engano? `git restore --staged nome-do-arquivo` tira o arquivo do staging sem perder o que você escreveu nele.

Antes do primeiro commit, o próprio Git sugere `git rm --cached`, que tem o mesmo efeito nesse caso.

Para adicionar de uma vez todos os arquivos alterados da pasta, use `git add .` (o ponto significa "esta pasta"). Rode um `git status` antes, para não levar junto algo que não devia.

```
$ git restore --staged index.html
$ git status
Untracked files:
!r 	index.html

# adiciona tudo o que mudou na pasta
$ git add .
```

## Fazendo um commit

### Grave as alterações no histórico

`git commit -m "mensagem"` grava no histórico tudo o que está no staging. O `-m` indica que a mensagem vem logo depois, entre aspas.

Escreva mensagens curtas que digam o que a mudança faz, como "Adiciona formulário de contato". Elas são a forma de você e sua equipe entenderem o histórico depois.

Depois do commit, o `git status` mostra que não há nada pendente.

```
$ git commit -m "Cria página inicial"
[main (root-commit) a1b2c3d] Cria página inicial
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 index.html
$ git status
On branch main
nothing to commit, working tree clean
```

### Veja o histórico

`git log` mostra cada commit com seu identificador (o hash), autor, data e mensagem. `git log --oneline` mostra um commit por linha, com o hash abreviado, que é o que você vai usar nos próximos comandos.

**Atalho**Para adicionar e fazer o commit num comando só, junte os dois com `&&`: o segundo só roda se o primeiro der certo.

```
$ git log --oneline
e4f5a6b (HEAD -> main) Adiciona estilo
a1b2c3d Cria página inicial
$ git add . && git commit -m "Adiciona rodapé"
[main 9f8e7d6] Adiciona rodapé
 1 file changed, 12 insertions(+)
```

## Voltando no tempo: checkout, revert e reset

Há três formas de lidar com commits anteriores. Elas vão da mais segura (só olhar) à mais arriscada (apagar). Todas começam do mesmo jeito: rode `git log --oneline` e copie o hash do commit que interessa.

Seguro

### Checkout

Só **visita** um commit antigo para ver como o projeto estava. Nada é apagado ou alterado.

Seguro para equipes

### Revert

Cria um **novo commit que desfaz** as mudanças de um commit antigo. O histórico continua inteiro.

Cuidado

### Reset

**Volta a branch** para um commit antigo e tira do histórico os commits que vinham depois dele.

### Checkout: ver o projeto como era

`git checkout hash` mostra os arquivos exatamente como estavam naquele commit. O `git log` passa a exibir só o histórico até ali.

O Git avisa que você está em **detached HEAD**: é um modo só de consulta. Para voltar ao ponto mais recente, use `git switch main` (ou `git checkout main`).

```
$ git log --oneline
e4f5a6b (HEAD -> main) Adiciona estilo
a1b2c3d Cria página inicial
$ git checkout a1b2c3d
Note: switching to 'a1b2c3d'.
!y You are in 'detached HEAD' state. ...
HEAD is now at a1b2c3d Cria página inicial
$ git switch main
Switched to branch 'main'
```

### Revert: desfazer um commit sem apagar a história

`git revert hash` calcula o contrário das mudanças daquele commit e grava isso como um commit novo. Isso evita desfazer à mão, arquivo por arquivo, quando a mudança mexeu em muitos lugares.

O Git abre um editor com a mensagem "Revert …". Para aceitar no Vim, digite `:wq` e Enter. Ou use `--no-edit` para pular o editor.

No `git log`, o commit original continua lá, e o revert aparece acima dele. Por isso é a forma indicada para commits que já foram enviados ao GitHub.

```
$ git revert e4f5a6b --no-edit
[main 7c8d9e0] Revert "Adiciona estilo"
 1 file changed, 8 deletions(-)
$ git log --oneline
7c8d9e0 (HEAD -> main) Revert "Adiciona estilo"
e4f5a6b Adiciona estilo
a1b2c3d Cria página inicial
```

### Reset: voltar a branch para um ponto anterior

`git reset hash` remove do histórico tudo o que veio depois daquele commit, mas **mantém as alterações nos arquivos**. Elas voltam a aparecer como modificadas, em vermelho, e você decide o que fazer.

`git reset --hard hash` remove os commits **e também as alterações**: os arquivos voltam a ser exatamente como no commit escolhido. O que não estava em nenhum commit se perde de vez.

**Cuidado**Não use reset em commits que já foram enviados ao GitHub e que outras pessoas possam ter baixado: isso reescreve a história que elas têm. Nesses casos, use revert.

**Socorro**Se fez um reset por engano, `git reflog` lista os pontos por onde a branch passou. Com o hash de lá, `git reset --hard hash` recupera os commits.

```
$ git reset a1b2c3d
Unstaged changes after reset:
!r M	index.html
# ou, apagando também as alterações:
$ git reset --hard a1b2c3d
HEAD is now at a1b2c3d Cria página inicial
$ git reflog
a1b2c3d (HEAD -> main) HEAD@{0}: reset: moving to a1b2c3d
e4f5a6b HEAD@{1}: commit: Adiciona estilo
```

## Ignorando arquivos com .gitignore

Alguns arquivos nunca devem ir para o repositório. O caso mais comum é o `.env`, que guarda variáveis de ambiente como login e senha do banco de dados. Se ele for para o GitHub, esses dados ficam expostos.

1. Crie um arquivo chamado `.gitignore` na raiz do projeto.
2. Escreva nele o nome de cada arquivo ou pasta a ignorar, um por linha (por exemplo, `.env` ou `node_modules/`).
3. Confira com `git status`: o `.env` some da lista.
4. Faça o commit do `.gitignore`. Ele deve ir para o repositório, para valer para toda a equipe.

**Arquivo já enviado**O `.gitignore` não age sobre arquivos que o Git já acompanha. Se o `.env` já entrou em um commit, rode `git rm --cached .env` e faça um novo commit. Se ele já foi para o GitHub, troque as senhas que estavam nele.

```
$ touch .env
$ echo ".env" >> .gitignore
$ git status
Untracked files:
!r 	.gitignore
# o .env não aparece mais
$ git add .gitignore
$ git commit -m "Adiciona .gitignore"
```

## Trabalhando com branches

Todo repositório começa com uma branch principal, a `main`. Funcionalidades novas não são desenvolvidas direto nela: cada uma ganha sua própria branch, criada a partir de um commit da `main`. Várias pessoas podem criar branches a partir do mesmo ponto e, mais tarde, juntar tudo na `main`.

### Listar, criar e trocar de branch

`git branch` lista as branches. A atual aparece com um `*`, em verde.

`git branch nome` cria uma branch, e `git switch nome` muda para ela. O comando antigo `git checkout nome` faz o mesmo. Para criar e já mudar, use `git switch -c nome`.

Os commits feitos numa branch não aparecem na `main` até você fazer o merge.

```
$ git branch
!g * main
$ git branch formulario
$ git switch formulario
Switched to branch 'formulario'
$ git branch
!g * formulario
  main
# criar e mudar de uma vez:
$ git switch -c rodape
Switched to a new branch 'rodape'
```

### Apagar uma branch

`git branch -d nome` só apaga a branch se ela já foi unida a outra. Se ainda houver trabalho que não entrou em nenhum merge, o Git recusa e avisa.

`git branch -D nome` (maiúsculo) força a exclusão, mesmo com trabalho que não foi unido. Esses commits deixam de estar em qualquer branch.

Você não pode apagar a branch em que está: troque para outra antes.

```
$ git switch main
$ git branch -d formulario
!r error: the branch 'formulario' is not fully merged.
$ git branch -D formulario
Deleted branch formulario (was 3f4e5d6).
```

## Unindo branches com merge

Imagine duas pessoas, cada uma na sua branch. Elas fazem commits, mas a `main` ainda não tem nada disso. O merge traz esse trabalho para a `main`.

1. Vá para a branch que vai **receber** as mudanças: `git switch main`.
2. Confira com `git status` que está na `main` e sem alterações pendentes.
3. Rode `git merge nome-da-branch`.

**Fast-forward:** se a `main` não ganhou commits novos desde que a branch foi criada, o Git só avança a `main` até o último commit da branch.

**Commit de merge:** se as duas linhas avançaram, o Git combina as mudanças e cria um commit de merge (a estratégia aparece como `ort` ou, em versões antigas, `recursive`).

**Em equipe**Combinem a ordem dos merges. Se uma funcionalidade depende de outra, a outra entra primeiro.

```
$ git switch main
$ git merge rodape
Updating a1b2c3d..3f4e5d6
Fast-forward
 rodape.html | 10 ++++++++++
 1 file changed, 10 insertions(+)
$ git merge formulario
Merge made by the 'ort' strategy.
 formulario.html | 24 ++++++++++++++++++++++++
$ git log --oneline --graph
```

## Resolvendo conflitos

Um conflito acontece quando duas branches mudaram **a mesma parte do mesmo arquivo**. Por exemplo: na branch `tema-escuro`, alguém muda o fundo da página para preto; ao mesmo tempo, outra pessoa muda o mesmo fundo para branco na `main`. No merge, o Git não sabe qual cor vale e para.

O arquivo fica marcado assim: entre `<<<<<<<` e `=======` está a versão da branch atual; entre `=======` e `>>>>>>>`, a versão da branch que está chegando.

1. Abra o arquivo, escolha o que fica (uma versão, a outra ou uma mistura) e apague as marcações.
2. Rode `git add` no arquivo corrigido.
3. Rode `git commit`. A mensagem "Merge branch …" já vem pronta; é só confirmar.

Para ver o histórico com as linhas das branches, use `git log --oneline --graph`.

```
$ git merge tema-escuro
Auto-merging estilo.css
!r CONFLICT (content): Merge conflict in estilo.css
!r Automatic merge failed; fix conflicts and then commit the result.
$ cat estilo.css
body {
!y <<<<<<< HEAD
  background: white;
!y =======
  background: black;
!y >>>>>>> tema-escuro
}
# depois de corrigir o arquivo:
$ git add estilo.css
$ git commit --no-edit
```

**Muitos conflitos?**Editores como o VS Code mostram cada conflito com botões para aceitar a versão atual (*current*), a que está chegando (*incoming*) ou as duas. Também há o **Merge Editor**, que põe as duas versões lado a lado. Com muitos arquivos em conflito, isso é bem mais rápido que editar à mão.

## Levando o projeto para o GitHub

Até aqui, tudo aconteceu no seu computador. O GitHub guarda uma cópia do repositório na internet, onde a equipe baixa as atualizações umas das outras e outras pessoas podem ver o trabalho.

### Conecte seu computador ao GitHub com SSH

Crie uma conta em [github.com](https://github.com). Para enviar código sem digitar senha toda vez, use uma **chave SSH**: um par de chaves em que a privada fica no seu computador e a pública vai para o GitHub.

1. Gere a chave com `ssh-keygen` e aperte Enter para aceitar o local padrão.
2. Mostre a chave pública com `cat` e copie a linha inteira.
3. No GitHub, vá em **Settings → SSH and GPG keys → New SSH key**, cole a chave e salve.
4. Teste a conexão com `ssh -T git@github.com`.

```
$ ssh-keygen -t ed25519 -C "maria@email.com"
Generating public/private ed25519 key pair.
Your public key has been saved in /home/maria/.ssh/id_ed25519.pub
$ cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3Nza...exemplo maria@email.com
$ ssh -T git@github.com
!g Hi maria! You've successfully authenticated, but GitHub does not provide shell access.
```

### Crie o repositório no GitHub e envie o seu

1. No GitHub, clique em **New repository**, dê um nome e deixe-o **vazio** (sem README ou .gitignore), já que o projeto vem do seu computador.
2. Copie o endereço SSH do repositório.
3. No terminal, cadastre esse endereço com o apelido `origin`. Assim você não precisa colar o link a cada envio.
4. Confira com `git remote -v`: aparece o `origin` para buscar (fetch) e para enviar (push).
5. Envie com `git push -u origin main`. O `-u` liga a sua `main` à do GitHub; dali em diante, basta `git push`.

Ao recarregar a página do repositório, todos os arquivos e commits estarão lá.

```
$ git remote add origin git@github.com:maria/projeto-1.git
$ git remote -v
origin	git@github.com:maria/projeto-1.git (fetch)
origin	git@github.com:maria/projeto-1.git (push)
$ git push -u origin main
To github.com:maria/projeto-1.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
# nas próximas vezes:
$ git push
```

## Clone e pull: trazendo o código para a sua máquina

### Clone

`git clone endereço` baixa um repositório inteiro do GitHub, com todo o histórico, numa pasta nova. Rode o comando fora de outros repositórios (use `cd ..` para sair).

Para salvar com outro nome de pasta, acrescente o nome no final.

Para apagar uma pasta clonada, use `rm -rf nome-da-pasta`. Esse comando apaga sem confirmar e sem lixeira, então confira o nome antes.

```
$ git clone git@github.com:maria/projeto-1.git
Cloning into 'projeto-1'...
$ git clone git@github.com:maria/projeto-1.git meu-projeto
Cloning into 'meu-projeto'...
$ rm -rf meu-projeto
```

### Pull

`git pull origin main` traz para a sua máquina o que outras pessoas enviaram ao GitHub e junta com o seu trabalho. Faça isso **antes de começar a trabalhar**, para partir da versão mais recente.

Por baixo, o pull faz dois passos: `git fetch` (baixa as novidades) e `git merge` (junta na sua branch). Se as mudanças baterem com as suas, pode surgir um conflito, resolvido do mesmo jeito da seção anterior.

```
$ git pull origin main
remote: Enumerating objects: 5, done.
Updating 3f4e5d6..8a9b0c1
Fast-forward
 contato.html | 6 ++++--
 1 file changed, 4 insertions(+), 2 deletions(-)
```

## Pull request: pedindo para unir sua branch

Em equipe, ninguém faz merge direto na `main`. Você envia sua branch ao GitHub e abre um **pull request** (PR): um pedido para unir aquela branch à `main`, onde a equipe revisa e comenta o código antes de aceitar.

### No terminal: envie a branch

Crie a branch, faça seus commits e envie a branch ao GitHub com `git push -u origin nome-da-branch`.

```
$ git switch -c contato
# ...edite os arquivos...
$ git add . && git commit -m "Adiciona página de contato"
$ git push -u origin contato
remote: Create a pull request for 'contato' on GitHub by visiting:
remote:   https://github.com/maria/projeto-1/pull/new/contato
```

### No GitHub: abra e conclua o pull request

1. Abra o repositório. Aparece uma faixa com o botão **Compare & pull request**. Se não aparecer, vá na aba **Pull requests → New pull request**.
2. Confira as branches: **base** é a que recebe (`main`) e **compare** é a sua (`contato`).
3. Escreva um título e uma descrição: o que foi feito, por quê e como testar.
4. Em **Reviewers**, à direita, escolha quem vai revisar. Clique em **Create pull request**.
5. Os revisores comentam nas linhas do código na aba **Files changed** e aprovam ou pedem mudanças. Para atender um pedido, faça novos commits na mesma branch e dê `git push`: o PR atualiza sozinho.
6. Com a aprovação, clique em **Merge pull request** e depois em **Confirm merge**. O GitHub oferece **Delete branch** para limpar a branch que já foi unida.
7. No seu computador, volte para a `main` e atualize: `git switch main` e depois `git pull`.

## Fork: contribuindo com o projeto de outra pessoa

Você não tem permissão para enviar código ao repositório de outra pessoa. O **fork** resolve isso: ele cria, na sua conta do GitHub, uma cópia completa do repositório original. Nessa cópia você pode fazer o que quiser.

1. No repositório original, clique em **Fork** (canto superior direito) e depois em **Create fork**. A cópia aparece no seu perfil.
2. Clone o **seu fork** (não o original) para o computador.
3. Crie uma branch, faça os commits e envie com `git push`. O envio vai para o seu fork, não para o repositório do dono.
4. No GitHub, abra um pull request do seu fork para o original. O dono revisa e decide se faz o merge. Só então seu código entra no projeto dele.

### Mantendo o fork atualizado

O projeto original continua recebendo commits. Para trazê-los ao seu fork, cadastre o original com o apelido `upstream`, busque as novidades e faça o merge na sua `main`.

No GitHub, o botão **Sync fork** na página do seu fork faz o mesmo pelo navegador.

```
$ git clone git@github.com:maria/projeto.git
$ cd projeto
$ git remote add upstream https://github.com/dono/projeto.git
$ git fetch upstream
$ git switch main
$ git merge upstream/main
$ git push
```

## Resumo dos comandos

| Comando | O que faz |
| --- | --- |
| `git config --global user.name "Nome"` | Define o nome que aparece nos commits |
| `git init` | Transforma a pasta atual em repositório |
| `git status` | Mostra o estado dos arquivos |
| `git add arquivo` / `git add .` | Coloca um arquivo ou todos no staging |
| `git restore --staged arquivo` | Tira o arquivo do staging |
| `git commit -m "mensagem"` | Grava o staging no histórico |
| `git log --oneline --graph` | Mostra o histórico resumido, com as branches |
| `git checkout hash` | Visita um commit antigo, só para consulta |
| `git revert hash` | Cria um commit que desfaz outro |
| `git reset hash` / `--hard` | Volta a branch a um commit; com `--hard`, descarta também as alterações |
| `git branch` / `git switch -c nome` | Lista branches / cria uma e muda para ela |
| `git branch -d nome` | Apaga uma branch que já foi unida |
| `git merge nome` | Une a branch indicada à branch atual |
| `git remote add origin endereço` | Liga o repositório local ao GitHub |
| `git push` / `git pull` | Envia commits ao GitHub / traz as novidades de lá |
| `git clone endereço` | Baixa um repositório do GitHub |

Nomes, e-mails, hashes e endereços dos exemplos (como *maria* e *a1b2c3d*) são fictícios. No seu terminal, os valores serão outros.

Guia Prático de Git e GitHub · por Ana Paula Tadim