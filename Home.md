Welcome to the CK-2016 wiki!


Instalando o gi: 
$ apt-get install git

Depois vc tem que criar uma chave pública, com o seguinte comando:

$ ssh-keygen

Após isso, entre no diretório cd ~/.ssh/

Dê um cat no arquivo alguma_coisa.pub e me envie o que for mostrado na tela.

Quando eu adicionar sua chave pública ao repositório, vc tem que clonar o mesmo.
$ git clone git@github.com:genilson1-/CK-2016.git
Depois coloque seus códigos na pasta que baixou, e faça:

$ git add ./
$ git commit -m "Mensagem do que foi enviado"
$ git push origin master

