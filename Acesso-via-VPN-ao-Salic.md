Baixe a imagem docker para fazer conexão via VPN
```
$ docker pull edsonma/openconnect-globalprotect
```

Defina as seguintes variáveis de ambiente no arquivo ~/.bashrc
```
export MINC_VPN_SERVER=[server]
export MINC_SERVICE_IP=[service_ip]
export MINC_SERVICE_PORT=[service_port]
export MINC_VPN_USER=[user]
export MINC_VPN_PASSWORD=[password]
```

Crie o container com as credenciais de acesso ao MinC
```
$ docker run -itd --privileged --cap-add=NET-ADMIN -p 9000:$MINC_SERVICE_PORT -e VPN_PASSWORD=$MINC_VPN_PASSWORD -e VPN_SERVER=$MINC_VPN_SERVER -e VPN_USER=$MINC_VPN_USER -e SERVICE_IP=$MINC_SERVICE_IP -e SERVICE_PORT=$MINC_SERVICE_PORT edsonma/openconnect-globalprotect
```

Veja o id do container através do comando:
```
$ docker ps -a
```

Para ter acesso ao ambiente interno do MinC é necessário acessar o container criado, para isso execute o seguinte comando:
```
$ docker exec -it [id do container] bash
```