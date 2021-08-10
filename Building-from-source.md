# Building from source

[Home](https://github.com/Midgrad/Dreka/wiki/Home)

### Building on linux 

Build instructions sutitable for Ubuntu-based distros > 20.04

1. Clone repository with submodules
```
 git clone --recursive git@github.com:Midgrad/Dreka.git  
```
2. Go to the project folder
```
cd Dreka
```
2. Install system dependencies with script 
```
./scripts/ubuntu_install_deps.sh
```
Tip: You can use Qt installed from Qt Online Installer

3. Install web dependencies with node.js 
```
npm install
```
4. Build the project
```
npm run configure
npm run build
```
5. Run it!
```
npm run start_release
npm run start_debug
```

Alternativly you can use Qt Creator IDE opening root CMakeLists.txt or VsCode/Atom/etc using npm commands to configure the project.