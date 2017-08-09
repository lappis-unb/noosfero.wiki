# Instalação do ambiente do Portal FGA
**Instale o RVM**
```bash
$ ​gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3​
$ ​\curl -sSL https://get.rvm.io | bash -s stable
```

**​Clone o repositório oficial​**
```
$ git clone https://gitlab.com/noosfero/noosfero.git
$ cd noosfero
```

**Instale as dependências**

_Dependências em distribuições .deb_

```bash
$ sudo apt-get install make automake gcc g++ ruby-dev libxml2 libxml2-dev libxslt1-dev debhelper po4a postgresql memcached postfix imagemagick xvfb tango-icon-theme* libpq-dev libmagickwand-dev nodejs
```

_Dependências em distribuições .rpm_
```bash
$ sudo dnf install libicu-devel cmake postgresql-devel postgresql-server ImageMagick-devel
libxml2-devel libxslt-devel file-devel tango-icon-theme
```

**Configure o initdb do postgres**

_Configuração no fedora 25_
```bash
$ sudo postgresql-setup initdb
$ sudo systemctl enable postgresql
$ sudo systemctl start postgresql
```

**​Instale as gems do projeto**
```bash
$ bundle
```

**​Execute os scripts do Noosfero:​**
```bash
$ ./script/quick-start
$ ./script/sample-data
```

**Clone o tema do portal e faça um link-simbólico na pasta de temas do noosfero**
```bash
$ git clone https://gitlab.com/unb-gama/themes.git ~/.
$ cd noosfero
$ cd public/design/themes
$ ln -s ../../../../themes/unb-gama .
```

**​Inicie o servidor**
```bash
$ rails server
```
ou
```bash
$ ./script/development
```

# Troubleshoot
**O tema do meu servidor ficou completamente desfigurado**

Nesse caso provavelmente o servidor está utilizando um tema não mantido - nesse caso, uma solução é mudar o tema pelo console. Passos para correção:

```bash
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