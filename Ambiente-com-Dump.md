# Instalação do ambiente com Dump

**1. Instale o ambiente com tema**

https://github.com/lappis-unb/noosfero/wiki/ambiente-com-tema

**2. Coloque o dump (arquivo `.sql`) em algum lugar que você consiga lembrar**

**3. Entre na pasta do ambiente do noosfero**

**4. Restaure o banco** <br>
`$ rake db:reset`

**5. Restaure o schema** <br>
`$ git checkout db/schema.rb`

**6. Aplique o dump** <br>
`$ rails dbconsole < caminho_para_o_dump.sql`

**7. Ative o plugin work_assignment** <br>
`$ ./script/noosfero-plugins enable work_assignment`

**8. Rode as migrações** <br>
`$ rake db:migrate`

**9. Rode o servidor!** <br>
`$ rails server`

# Erros
**Quando rodo as migrações após ativar o `work_assignment`, um erro em uma migração ocorre** <br>
A migração de geração de thumbnails está inconsistente, comente o conteúdo do método change e rode as migrações novamente.

**Quando rodo as migrações ocorre um erro de relação no banco** <br>
Seu schema está inconsistente com relação ao dump - tente restaurar o schema (com `git checkout`) e refazer os passos

**Quando rodo o dump (`rails dbconsole`) vários erros ocorrem e nada ocorre** <br>
Seu schema também está inconsistente nesse caso, ou você rodou o dump duas vezes.
