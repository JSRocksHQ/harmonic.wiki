**Attention:**  
Harmonic uses some ES6 features. You'll need to install the latest Node version.  
[NVM](https://github.com/creationix/nvm) or [n](https://github.com/visionmedia/n) (or [nodist](https://github.com/marcelklehr/nodist) for Windows) is a good approach to have multiple Node versions and do not break any existent Node software that you already have installed.  

# Simple installation
Harmonic is available on npm:  

```shell
npm install harmonic -g
```

# Installing manually
- Create a file named `nodeHarmony` in `/usr/local/bin` with the following code:  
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

- Install dependencies:  
```shell
npm install
```
- You need to run the following code to get harmonic on your global path:  
```shell
npm link
```
If everything is ok, you can type `harmonic` in your terminal, and you'll get the harmonic menu:  
![Harmonic CLI](img/harmonic-cli.png)

[<<< Home](home) | [Config >>> ](config)
