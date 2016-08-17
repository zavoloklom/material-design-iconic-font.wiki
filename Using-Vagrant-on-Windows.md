It could be error incompatible character encodings: CP850 and Windows-1251/1252

In PHPstorm you may switch to cmd by command:   
```cmd```

Solved this bug, just set VAGRANT_HOME variable in CMD:   
```set VAGRANT_HOME=C:\HashiCorp\Vagrant```

This patch C:\HashiCorp\Vagrant by default install vagrant.