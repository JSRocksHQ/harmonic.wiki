**Attention:**  
Harmonic uses some ES6 features. You'll need to install the latest node version.  
[NVM](https://github.com/creationix/nvm) or [n](https://github.com/visionmedia/n) is a good approach to have multiple node versions and do not break any existent node software that you already have installed.  

# Simple installation
**Attention:**  
Harmonic uses some ES6 features. You'll need to instal node 0.11.* version.  
[NVM](https://github.com/creationix/nvm) or [n](https://github.com/visionmedia/n) is a good approach to have multiple node versions and do not break any existent node software that you already have installed.  

Harmonic is avaiable on npm:  

```shell
npm install harmonic -g
```

# Installing manually
- Create a file named "_nodeHarmony_" in your path _/usr/local/bin_ with the following code:  
```shell
#!/bin/sh
node --harmony "$@"
```
- Give the right permission:  
```shell
sudo chmod a+x nodeHarmony
```
Now, if your run in your console:  
```shell
nodeHarmony myfile.js
```
You will be running node with the harmony flag.  
Harmonic depends on this configuration.  

- Install node dependencies:  
```shell
npm install
```
- Harmonic is not available on npm (yet), so you need to run the following code to get harmonic on your global path:  
```shell
npm link
```
If everything is ok, you can type _harmonic_ in your terminal, and you'll get the harmonic menu:  
![Harmonic CLI](img/harmonic-cli.png)

[<<< Home](home) | [Config >>> ](config)
