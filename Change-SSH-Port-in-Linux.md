```bash
sudo nano /etc/ssh/sshd_config
```

Replace `#Port 22` with a specified port, e.g. `Port 12345`
```bash
sudo sed -i -E "s/^#Port .*/Port 12345/g" /etc/ssh/sshd_config
```

Restart sshd service
```bash
sudo systemctl restart sshd
```