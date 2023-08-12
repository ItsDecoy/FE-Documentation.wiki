1. any version after haxe 4.1.5 works so dont worry if u think ur version of haxe isnt gonna work 

2. install these libraries 
haxelib install lime 7.9.0
haxelib install openfl
haxelib install flixel 4.11.0
haxelib install flixel-tools
haxelib install flixel-ui 2.4.0
haxelib install hscript
haxelib install flixel-addons 2.11.0
haxelib install actuate
haxelib run lime setup
haxelib run lime setup flixel
haxelib run flixel-tools setup
haxelib git linc_luajit https://github.com/nebulazorua/linc_luajit.git
haxelib git hxvm-luajit https://github.com/nebulazorua/hxvm-luajit
haxelib git faxe https://github.com/uhrobots/faxe
haxelib git polymod https://github.com/MasterEric/polymod.git
haxelib git discord_rpc https://github.com/Aidan63/linc_discord-rpc
haxelib git extension-webm https://github.com/KadeDev/extension-webm

3. after u install all of those libraries open ur windows powershell or ur visual studio code depending on which way u build 

4. just let it compile now 

5. then boom forever should have opened and if u got a error while compiling go into ur command prompt and just do haxelib list to see if u have the wrong ones enabled to set to the correct version example if u have the wrong version of flixel-ui set do haxelib set flixel-ui 2.4.0