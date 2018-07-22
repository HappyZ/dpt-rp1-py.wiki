# File Location
On MacOS, you can find it at
```
/Applications/Digital Paper App.app/Contents/Resources/app.asar
```

# Install asar for unpack & pack
```
git clone https://github.com/electron/asar.git
sudo npm install -g asar
```

# Unpack
```
asar extract app.asar <dest folder>
```

# Pack 
```
asar pack <folder> <dest asar file path>
```