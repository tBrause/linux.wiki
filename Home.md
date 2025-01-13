```
sudo dpkg --list
```

> Kernel-Version

```
uname -r
```

> Distributionsversion-Version

```
lsb_release -d
```

```
sudo lsof -i -P -n | grep LISTEN
```

```
top
```
```
htop
```

```
ps -e
```

```
ifconfig -s
```

```
ifconfig <name>
```

```
systemctl status
```

```
systemctl list-units --type=service
```

```
systemctl list-units --type=service --state=active
```

```
systemctl list-units --type=service --state=running
```