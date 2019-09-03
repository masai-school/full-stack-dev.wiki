Step 1
```
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
```

Step 2
```
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
```

Step 3
```
sudo apt-get update
```

Step 4
```
sudo apt-get install -y mongodb-org
```

**Starting the server**
```
sudo service mongod start
```

**Stopping the server**
```
sudo service mongod stop
```

**Restart the server**
```
sudo service mongod restart
```