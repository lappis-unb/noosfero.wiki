  # Instalação do ambiente com Tema
**1. Instale o RVM**
```
$ ​gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
$ ​\curl -sSL https://get.rvm.io | bash -s stable --ruby
$ source ~/.rvm/scripts/rvm
```

>**1.1 Verifique o Ruby** <br>
Use o comando `$ ruby -v` para verificar se o Ruby foi instalado, caso não tenha sido utilize o comando `$ rvm install 2.4.1`.

>**1.2 Escolha a versão default** <br>
```
$ ruby -v
$ rvm use 2.4.1 --default
```

>**1.3 Instale o Bundler e o Rails** <br>
```
$ gem install bundler
$ gem install rails
```

**​2. Clone o repositório oficial​**
```
$ git clone https://github.com/lappis-unb/noosfero.git
$ cd noosfero
```

**3. Instale as dependências**

>**3.1 Dependências em distribuições .deb**
```
$ sudo apt-get install make automake gcc g++ ruby-dev libxml2 libxml2-dev libxslt1-dev debhelper po4a postgresql postgresql-server-dev-9.6 memcached postfix imagemagick xvfb tango-icon-theme* libpq-dev libmagickwand-dev nodejs
```

>**3.2 Dependências em distribuições .rpm**
```
$ sudo dnf install libicu-devel cmake postgresql-devel postgresql-server ImageMagick-devel
libxml2-devel libxslt-devel file-devel tango-icon-theme
```

**4. Configure o initdb do postgres**

>**4.1 Configuração no fedora 25**
```
$ sudo postgresql-setup initdb
$ sudo systemctl enable postgresql
$ sudo systemctl start postgresql
```

**5. ​Instale as gems do projeto** <br>
`$ bundle`

**6. ​Execute os scripts do Noosfero:​**
```
$ ./script/quick-start
$ ./script/sample-data
```

**7. Clone o tema do portal e faça um link-simbólico na pasta de temas do noosfero**
```
$ git clone https://github.com/lappis-unb/themes ~/.
$ cd noosfero
$ cd public/design/themes
$ ln -s ~/themes/unb-gama .
```

**​8. Inicie o servidor** <br>
`$ rails server` <br>
ou <br>
`$ ./script/development`

# Troubleshoot
**O tema do meu servidor ficou completamente desfigurado**

Nesse caso provavelmente o servidor está utilizando um tema não mantido - nesse caso, uma solução é mudar o tema pelo console. Passos para correção:

```
$ cd noosfero
$ rails console
irb> env = Environment.default
irb> env.theme = "unb-gama"
irb> env.save
```

**O tema do unb-gama não está disponivel no painel de administração mesmo após seguir todos os passos**

Tenha certeza de que o link simbólico funcionou corretamente. Entre na pasta de temas e analise o link simbólico.
```bash
$ cd noosfero/public/design/themes
$ ls -l
```
_O link simbólico deve apontar para a pasta de temas clonada_
