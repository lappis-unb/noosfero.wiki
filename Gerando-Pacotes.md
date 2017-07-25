# Gerando os Pacotes para o Portal (Debian)

## Sobre o ambiente de empacotamento

> Atualmente estamos mantendo um pacote próprio para o Portal, contendo funcionalidades e correções
> que já foram enviadas para o *core*. Mantemos a *branch*  `unstable-1.6` que se trata da *branch*
> `stable-1.6` do *core* com os *commits* em revisão.

Para gerar o pacote do Noosfero é necessário um ambiente Debian com os *scripts* auxiliares de
empacotamento, além de todos as dependências do Noosfero (de *build* e execução).

1. Em primeiro lugar, instale os *scripts* auxiliares.

    ```
    $ sudo apt-get install build-essential devscripts
    ```

    > *TO DO*: O `build-essential` é mesmo necessário? Teste e nos avise. :wink: 

2. Em seguida, é necessário instalar todas as dependências do Noosfero. O jeito mais rápido de fazer isso é
executando o *script* `quick-start`.

    ```
    $ git clone git@gitlab.com:unb-gama/noosfero.git
    $ cd noosfero
    $ ./script/quick-start
    ```


## Gerando o Pacote do Noosfero

O Noosfero oferece uma *task* que pode ser usada para a geração do pacote em um ambiente que cumpra
todos os requisitos necessários (vide seção anterior).

1. Antes de executar a *task*, no entanto, é necessário alterar a versão do Noosfero e do pacote. Primeiro, utilize
o *script* `dch` para adicionar uma nova entrada no *changelog*.

    ```
    $ dch -v <nova versão>
    ```

    > A nova versão deve, é claro, ser maior do que a última versão lançada. Por enquanto, visto que ainda estamos
    > empacotando com base na versão `1.6.1`, estamos seguindo o padrão `1.6.1+portal-0.1.2`.

2. Após executar o `dch` o seu editor padrão será aberto para que você preencha a nova entrada do *changelog*,
que já estará formatada da maneira correta. Preencha corretamente o seu nome e email, descreva o pacote na
lista não numerada, e altere para `jessie-test` o termo entre a versão e a urgência (basta conferir as entradas
anteriores). Tenha cuidado para não alterar o formato da entrada, ou um erro será disparado durante o
empacotamento.

3. Em seguida, incremente a versão do Noosfero no arquivo `lib/noosfero/version.rb`. altere o valor da variável
`VERSION`, contida no módulo `Noosfero`. Utilize o mesmo valor definido na nova entrada do *changelog*.

4. Crie um novo *commit* com as mudanças nesses dois arquivos, e suba para a *branch* `unstable-1.6` (uma
mensagem clássica é algo como "Bumps package version", mas faça como preferir). Esteja certo de enviar as
mudanças ao repositório, visto que o *script* de empacotamento busca ao código do repositório a partir da
*branch*  atual.

5. Finalmente, execute a *task* para gerar o pacote. 

    ```
    $ rake noosfero:debian_packages
    ```

A *task* deve executar sem erros, e os pacotes serão gerados no diretório `pkg/`. São gerados três pacotes
(noosfero, chat e apache), mas apenas o pacote do Noosfero é do nosso interesse.

Se algo deu errado, fale um palavrão, e encare o horizonte 3 minutos e 14 segundos contemplando a sua derrota.
Em seguida, procure ajuda. É provavelmente uma besteira. :smiley: 


## Gerando o Pacote do Tema

1. Clone o repositório do tema

    ```
    $ git clone git@gitlab.com:unb-gama/themes.git
    $ cd themes
    ```

2. Aumente a versão no *changelog*  usando o *script*  `dch`

    ```
    $ dch -v <nova versão>
    ```

    > A nova versão deve, é claro, ser maior do que a última versão lançada.

3. Após executar o `dch` o seu editor padrão será aberto para que você preencha a nova entrada do *changelog*,
que já estará formatada da maneira correta. Preencha corretamente o seu nome e email, descreva o pacote na
lista não numerada, e altere para `unstable` o termo entre a versão e a urgência (basta conferir as entradas
anteriores). Tenha cuidado para não alterar o formato da entrada, ou um erro será disparado durante o
empacotamento.

4. Incremente também a versão no arquivo VERSION. Abra-o com o editor de sua preferência.

5. Agora, execute a *task* do Makefie para gerar o pacote. Antes, também rode a *task* para limpar o ambiente local.

    ```
    $ make distclean
    $ make build-pkg
    ```

Se a *task* finalizar sem erros, o pacote vai ser gerado dentro do diretório `dist`.


## Enviando os Pacotes para o Repositório

Após gerar os pacotes é necessário fazer o *upload* dos arquivos para o repositório. Para isso, é necessário copiar
os arquivos `.deb` para a máquina `services`, onde uma *task*  do rake pode ser usada para o *upload* dos pacotes.

De dentro da máquina `services`, vá para a raiz do `chef-lappis`, e coloque os arquivos na pasta `dist`. Em seguida,
utilize a `task` de *upload*.

```
$ rake package:upload[<nome do pacote>.deb]
```

Se a *task* não retornar nenhuma mensagem de erro, os pacotes já podem ser instalados em qualquer máquina que
aponte para o nosso repositório em seu *source list*.