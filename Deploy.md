# Passo 1

## Realizando a implantação da APi do bot!

Criando um contêiner usando Docker:
```
$ docker build -t apibot-monitor:tag . 
```
Para executar o contêiner:
```
$ docker run -p 8000:8000 apibot-monitor:tag
```