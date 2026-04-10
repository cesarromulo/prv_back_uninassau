1. Qual a diferença entre `git init` e `git clone`?
No git init usamos para criar um novo repositorio git no local do zero em uma pasta vazia. 
Já no git clone usamos para copiar um repositorio já existente.

2. O que faz o comando `git status`?
Ele exibe o estado atual do repositorio, mostrando quais arquivos foram modificados, quais ainda não estão sendo monitorados e quais estão prontos para o commit.

3. Para que serve o `git add` antes do `git commit`?
O git add serve para adicionar as modificações á área de preparação. Ele seleciona quais mudanças especificas você deseja incluir no seu próximo commit.

4. Qual a diferença entre `git pull` e `git fetch`?
O git fetch apenas baixa as novidades do servidor remoto, mas não as aplica no seu codigo local.
O git pull faz o trabalho completo, ele baixa as novidades e ja tenta meclá-las automaticamente na sua branch atual.

5. O que é um branch e por que ele é usado?
Um branch é uma linha de desenvolvimento separada da principal. Ele é usado para criar novas funcionalidades ou corrigir erros sem estragar o código que já está funcionando na branch principal (main).

6. O que é um Pull Request no GitHub?
É uma forma de avisar aos outros desenvolvedores que você terminou suas alterações em um branch e quer que elas sejam revisadas e integradas (mescladas) ao projeto principal.

7. Explique a diferença entre branch de origem e branch de destino em um PR.
O branch de origem (head) é onde você fez suas alterações (ex: sua branch da prova). O branch de destino (base) é para onde você quer enviar seu código para ser salvo definitivamente (ex:main ou develop).

8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
Ocorre um conflito de merge. O Git não saberá qual versão escolher automaticamente e pedirá para o desenvolvedor decidir manualmente qual código deve permanecer.

9. Para que serve o arquivo .gitignore?
Serve para listar arquivos ou pastas que o Git deve ignorar completamente, como senhas, arquivos de configuração pessoal ou pastas pesadas como a node_modules, para que não sejam enviados ao GitHub.

10. Qual é a função do README.md em um projeto?
É o cartão de visitas do projeto. Ele contém a descrição, instruções de instalação, tecnologias utilizadas e como outros desenvolvedores podem contribuir com o sistema.