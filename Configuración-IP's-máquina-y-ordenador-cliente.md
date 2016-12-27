### La IP que irá por defecto en la máquina será:
      - 172.16.16.10  (IP)
      - 255.255.255.0 (Mascara de sub red)
      - 172.16.16.1   (Gateway)
      - 172.16.16.1   (DNS)

### Configuración microtik
Para entrar en la configuración del microtik utilizaremos la aplicación y haremos clic en la **MAC**, seguido de login, utilizando la contraseña **963400je$**
Una vez dentro del micro tic tendremos que modificar la IP del microtik

**Para configurar la IP, dns y gateway del microtik seguiremos las siguientes rutas:**

     - Ip -- Addresses -- ETH1: Aquí se pondrá la IP del cliente, ej 192.168.1.200
     - Ip -- Routes    --  y pondremos la gateway que tenga por defecto el cliente
     - Ip -- DNS       -- y pondremos las DNS que tenga el cliente por defecto

