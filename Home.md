# Instalação airflow docker / *ambiente simples para testes*

## Passo a passo para criação de um ambiente airflow no docker.

1. Cria um repositório/pasta, ex: airflow-docker
2. Crie no diretório as seguintes pastas (dags, logs, plugins, config)

* `mkdir ./dags ./logs ./plugins`

Ficando da sequinte forma a estrutura de pastas

![image](https://github.com/RenanWill/airflow-docker/assets/33795987/10b72ffb-b314-4e59-83dc-4f5a4a6cff8c)


## Instalaçao docker desktop, caso não tiver instalado na maquina.
* [Download Docker Desktop Application for Mac OS](https://hub.docker.com/editions/community/docker-ce-desktop-mac)
* [Download Docker Desktop Application for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows)

3. Inicie o airflow no docker-compose

* `docker-compose up airflow-init`
* ` docker-compose up -d`

![image](https://github.com/RenanWill/airflow-docker/assets/33795987/3dac5397-443e-4bbd-919c-28e1b576c32a)

4. Verifica os containes executando 

* `docker ps`

5. Abre o navegador e acessa o endereço localhost:8080 

![image](https://github.com/RenanWill/airflow-docker/assets/33795987/7d4bfae5-a55b-4ece-9646-82654006746d)


6. Extra 

Add bibliotecas requirements.txt, executa o comando abaixo.

* `docker-compose up -d --no-deps --build airflow-webserver airflow-scheduler`
