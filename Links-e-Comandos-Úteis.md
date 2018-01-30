<div align="center">
<h1><strong> Sinta-se à vontade pra contribuir :D </strong></h1>
</div>
<div align="center">
   <img src="http://www.6502lane.net/wp-content/uploads/2015/01/20140721-krusty-624-1405966490.jpg" width=400px height=300px/>
</div>

# Índice
## Tutoriais e Comandos Úteis
* [Abrir Telegram Pelo Terminal](#how-to-abrir-telegram-pela-linha-de-comando)

* [Clonar Repositório com SSH](#how-to-clonar-por-ssh)

* [Mudar Editor Padrão do Git](#how-to-mudar-o-editor-padr%C3%A3o-do-git)

* [Gerar Releases no Git (Tags)]()

## Links Úteis
* [HTTP Status Codes](https://httpstatuses.com/)
* [Gerador de Paleta de Cores](https://coolors.co/)
* [Vue.js Cheat Sheet](https://vuejs-tips.github.io/cheatsheet/)
* [Mergins VS Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
* [D3.js com VUE](https://medium.com/tyrone-tudehope/composing-d3-visualizations-with-vue-js-c65084ccb686)
---
# _How To_ Abrir Telegram pela linha de comando

Alguns programas no linux, como o Telegram, Franz, entre outros, não são instalados no computador, e o único jeito de abrí-los é através de um arquivo executável.

Isso é muito chato. Esse tutorial ensina a executar este tipo de programa de qualquer lugar com apenas um comando no terminal. Vamos usar o Telegram como exemplo:

1. Primeiramente, extraia o telegram e coloque ele e suas dependências em uma pasta exclusiva:
``` bash
$ tar -xf tsetup.1.1.19.tar.xz
```
Nesta pasta se encontra o executável do Telegram, logo, basta executá-lo para que o aplicativo funcione. 

2. A pasta onde o telegram foi extraído deve ser movida para a ppasta /opt/ com o seguinte comando:
``` bash
$ sudo mv Telegram/ /opt/
```
3. Agora, crie um link simbólico na pasta /usr/bin/ para o executável do telegram (o nome do link será o nome do comando para acessar o programa pelo terminal):
``` bash
$ sudo ln -sf /opt/Telegram/Telegram /usr/bin/telegram
```
Pronto. A partir deste momento você pode abrir o telegram executando um único comando:
``` bash
$ telegram
``` 
Este procedimento pode ser feito com qualquer executável, desde que suas dependências estejam na mesma pasta que ele dentro de /opt/.

# _How To_ Clonar por SSH

### Gerar chave ssh:
``` bash
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
Depois escolha a pasta onde ele vai estar, e escolha a senha da chave ssh

### Setando:
``` bash
  $ cat ~/.ssh/id_rsa.pub
```
  Copie a chave
  Entre no git->settings->SSH and GPG Keys
  Adicione a chave ssh copiada

### Testando:
``` bash
  ssh -T git@github.com (se precisar digite yes)
```
Vc receberá uma mensagenzinha bonitinha.
Clone agora usando SSH, não HTTP =)

### if JÁ_CLONEI_COM_HTTP:

1. Abra o terminal.
2. Mude para o diretório desejado.
3. Liste os seus remotos com o comando abaixo:
``` bash
$ git remote -v
```
Deverá mostrar algo como:
origin  https://github.com/USERNAME/REPOSITORY.git (fetch) 
origin  https://github.com/USERNAME/REPOSITORY.git (push)
Muda a URL do seu remoto de HTTPS para SSH com o comando _git remote set-url_.
``` bash
$ git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```
### Verifique que a URL remota mudou.
``` bash
$ git remote -v
``` 
### Verifique a nova URL remota
Deverá mostrar algo como:
origin  git@github.com:USERNAME/REPOSITORY.git (fetch)
origin  git@github.com:USERNAME/REPOSITORY.git (push)
Ou FAÇA ISSO:
``` bash
$ git remote remove origin
$ git remote add <link SSH do repositorio desejado>
```


# _How to_ Mudar o Editor Padrão do Git
``` bash
$ git config --global core.editor "vim"
```
Troque _vim_ pelo editor desejado

# _How to_ Gerar Releases no Git

Na branch desejada, gere uma tag com a versão desejada após a flag `-a`:

`$ git tag -a v1.0`

Será exibida uma tela para que seja inserida um comentário (descrição) da release desejada.

Após isso, envie a tag desejada:
`$ git push origin v1.0`