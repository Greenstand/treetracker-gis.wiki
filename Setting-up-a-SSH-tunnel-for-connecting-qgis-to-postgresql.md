Setting up a SSH Tunnel:

Key: ppk format - convert format using the PuTTYgen - save as private key

PuTTY: 
Session: Bastion-like server or Bastion Host name/ IP address and port
Connection/SSH/Auth : load private key 
Connection/SSH/Tunnels: Souce Port (different from the port number in Session - database port number) and Destination ( database IP address: Source Port), Local, Auto
Session: Save session

CMD line:
netstat -an to check for active ports
check if Source Port number is active