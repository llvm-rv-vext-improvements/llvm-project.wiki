## Getting Started

1. Send to an administrator your public SSH-key to login into a VM user. He will grant you an access.

2. Set up `~/.ssh/config` on your PC such that you forward your SSH-agent and do not store secrets on the VM! Alternative is to set a passphrase for a generated SSH-key.

```
Host ...
  HostName ...
  User ...
  Port ...
  IdentityFile ...
  ForwardAgent yes
  IdentityAgent yes
```

## Administrator

Creating a new user:

```bash
sudo adduser --disabled-password --ingroup <group> <user>
```

Adding a public SSH-key:

```bash
sudo su - <user>
# Enter the <user> Shell
mkdir ~/.ssh
vim ~/.ssh/authorized_keys
# Paste public SSH-key there and save the file
chmod 700 /home/username/.ssh
chmod 600 /home/username/.ssh/authorized_keys
```