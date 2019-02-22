# Utilizando o modo HTTPS

## Inicializa git

`git init`

## Configura dados

`git config --global user.name "Jefferson Nunes Fonseca"`

`git config --global user.email jeffersonnunesfonseca@gmail.com`

## Configura repositório

`git remote add -f origin https://github.com/jeffersonnunesfonseca/SiteTibiaLaravel.git`

`git add .`

`git commit -m "primeiro commit"`

## Cria cache definitivo dos dados de autenticação, aqui está a mágica

`git config credential.helper store`

`git push origin master`

`insere email e senha`

## pronto, agora não será mais preciso inserir dados de autenticação