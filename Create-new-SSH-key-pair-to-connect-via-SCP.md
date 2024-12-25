# 1. Generate ssh key pair
In git bash on a local machine:
```bash
ssh-keygen -t rsa
ssh-keygen -t rsa -b 4096 -f ~/.ssh/server-public.key
# Enter passphrase (empty for no passphrase): 
# Enter same passphrase again: 
```
`-t rsa`- Specifies the type of key to create.  The possible values are “dsa”, “ecdsa”, “ecdsa-sk”, “ed25519”, “ed25519-sk”, or “rsa”.  
`-b 4096` -  Specifies the number of bits in the key to create.  For RSA keys, the minimum size is 1024 bits and the default is 3072 bits.  Generally, 3072 bits is considered sufficient. DSA keys must be exactly 1024 bits as specified by FIPS 186-2.  For ECDSA keys, the -b flag determines the key length by selecting from one of three elliptic curve sizes: 256, 384 or 521 bits.  Attempting to use bit lengths other than these three values for ECDSA keys will fail.  ECDSA-SK, Ed25519 and Ed25519-SK keys have a fixed length and the -b flag will be ignored.  
`-f ~/.ssh/server-public.key` - Specifies the filename of the key file.  
  
Two files will be created:
- ~/.ssh/server-public.key  
- ~/.ssh/server-public.key.pub  

On a remote server:
```bash
mkdir -p /root/.ssh
chmod 0700 /root/.ssh
```

Copy content of `~/.ssh/server-public.key.pub` to ~/.ssh/authorized_keys on a remote server
```bash
scp ~/.ssh/server-public.key.pub user@server.com:~/.ssh/authorized_keys
```

# 2. Turn on authentication by key
```bash
sudo nano /etc/ssh/sshd_config
```
uncomment the line started with `AuthorizedKeysFile`
```bash
AuthorizedKeysFile      .ssh/authorized_keys
```
Restart
```bash
sudo service sshd restart
```

# 3. Disable password based login
<span style="color:red">Warning:</span> Do not disable password until you add your user to sudoers file. Otherwise you will no longer get an access to machine
```bash
sudo nano /etc/ssh/sshd_config
```
find a line started with `PermitRootLogin`, set a `no` value:
```bash
PermitRootLogin no
```
restart sshd service
```bash
sudo systemctl reload sshd
```