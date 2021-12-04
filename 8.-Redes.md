Modelo padrão do docker é bridge.

O container possui a interface de rede.

A brigde é utilizada pela interface de rede do container para acessar a rede do host e ter acesso a internet.


***

**Tipos de redes:**

* None network: sem acesso a rede. Usado em processamento interno.
* Bridge network: ponte entre a interface de rede do container e do host.
* Host network: sem acesso a camada bridge. Tem acesso diretamente as camadas do host
* Overlay network: modo disponibilizado para fazer cluster