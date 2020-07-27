In case of slow SSH login set UseDNS flag as 'no' in ssh config file ‘/etc/ssh/sshd_config’ & restart the sshd service :

```ruby
# vi /etc/ssh/sshd_config
...
UseDNS no
...

# systemctl restart sshd
```
