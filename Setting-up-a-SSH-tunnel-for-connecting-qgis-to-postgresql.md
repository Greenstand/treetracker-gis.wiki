Setting up a SSH Tunnel using PuTTY (https://www.putty.org/)

Key: ppk format - convert format using the PuTTYgen - save as private key

PuTTY: 
1. Session: Bastion-like server or Bastion Host name/ IP address and port
1. Connection/SSH/Auth : load private key 
1. Connection/SSH/Tunnels: Souce Port (different from the port number in Session - database port number) and Destination ( database IP address: Source Port), Local, Auto
1. Session: Save session

CMD line:
netstat -an to check for active ports
check if Source Port number is active