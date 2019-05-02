System-wide update
```
# as root
pacman -Syu
```

Enabling ufw firewall and opening SSH Limited port
```
pacman -S ufw
ufw allow SSH
ufw limit SSH
```

Adding and enabling new user (_crucial, as next step is to disable root login_).
```
# as root
adduser -m -G wheel <username>
visudo
```
uncomment ```%wheel ALL=(ALL) ALL``` line

Disable root account and disable root login for SSH
```
$ as a regular user
sudo passwd -l root
```
Modify ```/etc/ssh/sshd_config``` file and change ```PermitRootLogin``` directive to ```no```
```
sudo vim /etc/ssh/sshd_config
```






## Installation
```
pacman -S bash-completion

- ### Various utilities install
- ```
- # as a regular user
- sudo pacman -S htop 


## _TODO_
<<<<<<< HEAD
add pathogen installation
add dotbot installation
add git config section? [or is it included in dotbot?]
=======
add pathogen installation
add dotbot installation
>>>>>>> c65d8834a915333073d5167a6eb1251f6f610fec