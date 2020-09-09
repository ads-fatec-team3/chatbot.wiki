# BOAS PRÁTICAS

## Uso do Git

Para organização do projeto é recomendável (obrigatório) criar uma branch por issue seguindo o modelo a seguir:

**Sempre** a partir da branch master atualizada, crie a nova branch com o comando:

`$ git checkout -b <numero_issue>-<titulo_issue>`

Ex:

`$ git checkout -b 1-issue_legal`

Depois de concluída a atividade é bem possível que outra pessoa da equipe tenha enviado
outra atualização que pode conflitar com a sua, para antecipar o problema vamos
sincronizar nossa branch com a master:

1. Commite as modificações, mas ainda **não** dê push

    `$ git add <arquivo_modificado>`

    `$ git commit`

2. Mude para a branch master e atualize-a

    `$ git checkout origin master`

    `$ git pull origin master`

3. Verifique se alguma alteração foi adicionada e volte para a branch da issue

    `$ git checkout origin 1-issue_legal`

    Caso nenhuma modificação tenha sido adicionada na master, pule a próxima etapa

4. Sincronize a branch com a master atualizada

    `$ git rebase -i master`

5. Se não for relatado nenhum conflito pelo git, é só dar push e depois criar o pull request

    `$ git push origin 1-issue_legal`

#### Pull Request e Review

Evite enviar conteúdo direto para a master, principalmente porque algum erro pode ter passado despercebido,
então para evitar isso, criamos um pull request para que os demais possam validar o que foi feito (Review) e garantir
a qualidade.

Para criar um pull request é simples:

1. Acesse a aba de pull request na master

2. Clique em "New pull request"

3. Coloque a master como branch "base" e a branch da issue como "compare"

4. Clique em "Create pull request"

Pronto, agora avise os demais para que revisem sua atividade para apontar melhorias ou aceitá-la.
