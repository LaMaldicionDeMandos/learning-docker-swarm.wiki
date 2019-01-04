# Instalar Virtual Box

# Crear una maquina virtual
`docker-machine create --driver virtualbox <host_name>`

docker-machine tiene varios comandos, por ejemplo `docker-machine ls` para ver las maquinas virtuales.

# Iniciar swarm
`docker swarm init` o desde una maquina virtual
` docker-machine ssh <host_name> "docker swarm init --advertise-addr <host_ip>"`

* Con eso <host_name> se trasforma en manager.
Para agregar un worker se usa ` docker swarm join --token <token> <host_ip>:2377`

* Para ver los nodos entrar ejecutar en el manager `docker node ls` o si es una maquina virtual `docker-machine ssh <host_name> "docker node ls"`