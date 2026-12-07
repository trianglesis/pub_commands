# FTP

- <https://raspberry.tips/en/server-2/raspberry-pi-ftp-server-setup#Method_2_vsftpd_Server_Recommended_for_Classic_FTP>

```shell
sudo apt update
sudo apt install vsftpd

Afterwards, these lines look like this:

anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES

The remaining settings aren’t in the file at all. Add them at the end:

# Allow writing inside the chroot directory
allow_writeable_chroot=YES

# Passive mode for NAT/router compatibility
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100

Save with CTRL+X, Y, Enter.
Start and Enable vsftpd

sudo systemctl restart vsftpd
sudo systemctl enable vsftpd
sudo systemctl status vsftpd
```
