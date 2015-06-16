# AWS EC2 SWAP Ubuntu
```sh
# make and swapon
sudo dd if=/dev/zero of=/var/swap bs=1M count=1024
sudo mkswap /var/swap
sudo swapon /var/swap

# fstab
/var/swap swap swap defaults 0 0
```
