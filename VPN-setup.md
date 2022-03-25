Pfsense VPN setup with ipsec

https://docs.google.com/document/d/1VrHbSk22RWQOGSvkyySOzz_SXj3DZzwF1JhfGQhwg-M/edit?usp=sharing

Prepare both pfSense devices to handle the VPN connection.  
Go to VPN, IPsec, and Advanced Settings tab  
Set IKE SA, IKE Child SA, and Configuration Backend to Diag  
Set all other log settings to Control  
Click Save  


Add Phase 1  
Go to VPN and IPsec. Add P1 using the below specifications.  
VPN tunnel specifications:  
Protocol: IKEv2  
Remote Gateway: Enter the public IP address of the other network  
Method: Mutual Preshared Key  
Pre-Shared key: Generate a new pre shared key. The same key will be entered into the second router.  
Encryption: AES 256-bit  
Lifetime: 28800 sec  


Add Phase 2  
Add P2 using the below specification.  
Mode: Tunnel IPv4  
Local Network: Lan  
Remote Network: Network IP address of the remote network  
Protocol: ESP  
Encryption: AES256-GCM  
Hash Algorithm: SHA256  
PFS Key Group: 14 (2048 bit)  
Lifetime: 3600 sec  

Add p1 and p2 to the other pfSense router.


To verify connectivity go to status and ipsec. Check the status to make sure the connection has been established. 


Add firewall rule to IPSEC.  
Go to firewall and rules. Add a new rule.  
Action: Pass  
Interface: IPsec  
Address family: IPv4  
Protocol: choose what traffic to let through  
Source: Network IP of the other network  
Destination: LAN  





