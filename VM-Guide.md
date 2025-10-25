## Getting Started

1. Send to an administrator your public SSH-key to login into a VM user. He will grant you an access.

2. Set up `~/.ssh/config` on your PC such that you forward your SSH-agent and do not store secrets on the VM!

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

```
sudo adduser --disabled-password --ingroup <group> <user>
```
