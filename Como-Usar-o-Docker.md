# 1. Pré-Requisitos
## 1.1. Docker
* Faça o download do Docker CE no [site oficial](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-from-a-package).

## 1.2. Docker Compose
* Faça o download e instalação do Docker Compose seguindo as instruções do [site oficial](https://docs.docker.com/compose/install/#master-builds).

# 2. Como Setar o Ambiente
## 2.1. Clone o Repositório do BackEnd
```
git clone https://github.com/fga-gpp-mds/Falko-2017.2-BackEnd
```

## 2.2. Clone o Repositório do FrontEnd
```
git clone https://github.com/fga-gpp-mds/Falko-2017.2-FrontEnd
```

## 2.3. No Repositório de BackEnd, entre na Branch <i>devel</i>
```
cd Falko-2017.2-BackEnd/
git checkout devel
```

## 2.4. Suba o Container do BackEnd Primeiro
```
docker-compose up
```

## 2.4. Suba o Container do FrontEnd 
```
cd ../Falko-2017.2-FrontEnd
docker-compose up
```

# 3. Comandos Úteis
## 3.1. Como "Baixar" Uma Imagem
```
docker pull imagemDesejada
```

## 3.2. Como Listar Imagens Existentes (localmente)
```
docker images
```

## 3.3. Como Excluir Imagens
```
docker rmi -f idDaimagem
```

## 3.4. Como Subir o Container
```
docker build . 
```

## 3.5. Como Listar Containers
```
docker ps
```

## 3.6. Como Excluir Containers
```
docker rm -f idDoContainer
```

## 3.7 Como Executar Comandos do Rails _Dockerizado_
```
docker exec <nome_do_serviço> <comando_desejado>
```
Exemplo:
```
docker exec falko-server rails generate model User name:string
```
#### 3.7.1 Como Executar Comandos do Rails _Dockerizado_ dentro de Container
```
docker exec -it <nome_do_serviço> bash 
```
Dentro do Container:
```
# <nome_do_comando>
```
Exemplo:
```
docker exec -it falko-server bash
```
Dentro do Container:
```
root@f48ab59ae494:/Falko-2017.2-BackEnd# rake db:migrate
```