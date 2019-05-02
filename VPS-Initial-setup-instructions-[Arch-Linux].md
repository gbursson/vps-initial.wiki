# vps-initial

### System-wide update
```
# as root
pacman -Syu
```

### Adding and enabling new user.
```
# as root
adduser -m -G wheel <username>
visudo <uncomment wheel line>
```

## Installation
```
pacman -S bash-completion


### Enabling ufw firewall and opening SSH Limited port
```
pacman -S ufw
ufw allow SSH
ufw limit SSH
```



### Disable root account
```
$ as a regular user
sudo passwd -l root
```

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