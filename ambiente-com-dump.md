# Instalação do ambiente com Dump

**Instale o ambiente com tema**

https://gitlab.com/unb-gama/noosfero/wikis/ambiente-com-tema**

**Coloque o dump (arquivo `.sql`) em algum lugar que você consiga lembrar :)**

**Entre na pasta do ambiente do noosfero**

**Restaure o banco**
```bash
$ rake db:reset
```

**Restaure o schema**
```bash
$ git checkout db/schema.rb
```

**Aplique o dump**
```bash
$ rails dbconsole < caminho_para_o_dump.sql
```

**Ative o plugin work_assignment**
```bash
$ ./script/noosfero-plugins enable work_assignment
```

**Rode as migrações**
```bash
$ rake db:migrate
```

**Rode o servidor!**
```bash
$ rails server
```

# Troubleshoot
**Quando rodo as migrações após ativar o `work_assignment`, um erro em uma migração ocorre**

A migração de geração de thumbnails está inconsistente, comente o conteúdo do método change e rode as migrações novamente.

**Quando rodo as migrações ocorre um erro de relação no banco**

Seu schema está inconsistente com relação ao dump - tente restaurar o schema (com `git checkout`) e refazer os passos

**Quando rodo o dump (`rails dbconsole`) vários erros ocorrem e nada ocorre**

Seu schema também está inconsistente nesse caso, ou você rodou o dump duas vezes.