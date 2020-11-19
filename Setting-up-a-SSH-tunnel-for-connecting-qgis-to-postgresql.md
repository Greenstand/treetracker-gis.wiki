Setting up a SSH Tunnel using PuTTY (https://www.putty.org/)

Generating a Key: The key should be in ppk format - convert format using the PuTTYgen - save as private key.

PuTTY: 
1. Session tab: Bastion-like server or Bastion Host name/ IP address and port
1. Connection > SSH > Auth tab: load private key 
1. Connection > SSH > Tunnels tab: Add a new forwarded port

                                   Souce Port (different from the port number in Session - database port number) 

                                   Destination ( database IP address: Source Port)

                                   Select: Local, Auto
1. Go back to the Session tab: Save session

CMD line:
netstat -an to check for active ports
check if Source Port number is active