Step 1:

Update public kety in pem format in authorized key

![image](https://github.com/user-attachments/assets/169bd913-61df-4fdc-a2fa-8b3f2153db7c)


Update private key in your machine in config file in open ssh format

Host oci-linux-vm
    HostName 130.61.224.4  # Replace with your VM's public IP
    User root              # Default OCI user is 'opc'
    IdentityFile C:\Users\user\.ssh\privkeyopenssh


convert your priv key to open ssh using puttygen

![image](https://github.com/user-attachments/assets/7af7e842-fec6-461c-a560-fbb10bd83aef)


in visual studio type ctl+shift+p

 and enter connect to host
![image](https://github.com/user-attachments/assets/1dd347c4-39f0-4074-be5b-6e810e91679d)





