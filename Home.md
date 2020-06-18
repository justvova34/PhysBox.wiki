# **Welcome to the PhysBox Modding API Documentation!**

## How addon works?

Scripts are written in [Lua](https://www.lua.org/home.html) programming language. Addon scripts are divided to Client and Server Scripts. Also Addon can contain Textures, Sounds and Unity AssetBundles

## How to create an addon?

### Meta File
Addon Root folder must contain valid [meta.txt](https://github.com/justvova34/PhysBox/wiki/MetaFile) to be registered in the game
### Addon Icon
Put your Addon icon to Root folder and name it icon.png
### Scripts
Client/Server scripts must be put into client/server folder in the Addon folder Root. If script is not in the Client/Server folder it will have access only to the General class.
### Other Resources
All your Addon Textures, Sounds and other files can be put wherever you like (Inside your addon folder) it can be accessed by it's path relative to Addon Root folder
### Example
![Example image](https://i.imgur.com/q7sCe5l.png)

Bundles, Textures, Sounds folders are created only for organizing