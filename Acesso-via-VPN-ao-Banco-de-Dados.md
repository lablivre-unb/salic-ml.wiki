Baixe a imagem docker para fazer conexão via VPN
```
$ docker pull lappis/openconnect-globalprotect
```

Defina as seguintes variáveis de ambiente no arquivo ~/.bashrc
```
export VPN_SERVER=[server]
export SERVICE_IP=[service_ip]
export SERVICE_PORT=[service_port]
export VPN_USER=[user]
export VPN_PASSWORD=[password]
```

Crie o container com as credenciais de acesso ao MinC
```
$ docker run -itd --privileged --cap-add=NET-ADMIN -p 9000:$SERVICE_PORT -e VPN_PASSWORD=$VPN_PASSWORD -e VPN_SERVER=$VPN_SERVER -e VPN_USER=$VPN_USER -e SERVICE_IP=$SERVICE_IP -e SERVICE_PORT=$SERVICE_PORT lappis/openconnect-globalprotect
```

Veja o id do container através do comando:
```
$ docker ps -a
```

Para ter acesso ao ambiente interno do MinC é necessário acessar o container criado, para isso execute o seguinte comando:
```
$ docker exec -it [id do container] bash
```