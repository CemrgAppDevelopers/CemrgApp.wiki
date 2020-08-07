1. **Run CemrgApp distribution package on macOS:** Please make sure that you unmount/extract the disk image (.dmg) files into to the applications folder. otherwise, some plugins will not function properly
```
/Applications/CemrgApp/CemrgApp
/Applications/CemrgApp/M3DLib
/Applications/CemrgApp/MLib
```

2. **Security in macOS:** When running CemrgApp for the first time, permissions need to be granted to the application and some of the libraries that come with it.  
    1. **Docker users:** you only need to give permissions the first time you open the application. 
    2. **Non-docker users:** if you use the local libraries, then you will need to give permissions to the files in `/Applications/CemrgApp/M3DLib` and `/Applications/CemrgApp/MLib` folders.