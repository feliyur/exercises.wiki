## Ubuntu (Debian?) specific


|  ||
| --- | --- |
| Add user to group | sudo usermod -a -G groupName userName |
| Location of config/permissions on Ubuntu | /etc/sudoers, /etc/groups |
| Generate ssh key | `ssh-keygen -t ed25519 -C "your_email@example.com"` <br/> Or `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"` |


### archive files
| | | 
| --- | --- |
| unzip file.zip -d destination_folder | |
| unzip -t test.zip | test if an archive is valid |
| unzip -l file.zip | list contents | 
| unzip file.zip -x a_particular_file | exclude file |
