Inventory takes 2 keys at the top: 'groups' and 'hostvars'.
Under 'groups', you can specify various group names and they in turn can have 'hosts' and 'vars' applicable to the group of hosts
'hostvars' allow overrides at individual host level.

'groups', and 'hosts' are both required keys.  In addition, a group name cannot be named 'hosts'.
```yaml
groups:
  all:
    hosts:
      - 192.168.33.10
    vars:
      test: 10

  zookeeper:
    hosts:
      - z1
      - z2
      - z3
hostvars:
   "192.168.33.10":
      test: 20
```
In addition,henchman transport variables can also be overridden
Example:
```yaml
groups:
  g1:
    hosts:
      - 10.224.192.11
    vars:
      henchman_username: "vagrant"
      henchman_keyfile: "~/.ssh/all_private_key"

  g2:
    hosts:
      - 10.224.192.12
    vars:
      sysadmin_email: "foobar2@apigee.com"
      henchman_username: "vagrant"

hostvars:
   "10.224.192.12":
      henchman_keyfile: "~/.ssh/g2_private_key"
```