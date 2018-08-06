1. Everything starts at sys/sys_main.c/main
1. dedicated is server mode
1. In client mode run VMs: cgame, q3_ui and server mode VM: game
1. paks loaded in descending order. Means updates come with bigger numbers.
1. VM could be loaded in compiled or interpreted modes. Configured by vm->compiled and NO_VM_COMPILED.
1. mods are cgame or game projects of client and server side. Ui too.  
1. mods could be in 3 forms: dll, qvm (asm) or "quake asm" (interpreded).
1. Q3 file system searches files in pak files first (order see 3).
1. Standalone mode used for custom games.
1. Start game with +set sv_pure 0 to prevent pk3 files verification.
1. To work with md3 models use http://www.misfitcode.com/misfitmodel3d
1. MD3 - http://www.mralligator.com/q3/
1. Blender with MD3 https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Import-Export/MD3, http://download.blender.org/release/Blender2.69/
1. Blander trainings http://gryllus.net/Blender/3D.html
1. Forum on ioquake and q3: http://discourse.ioquake.org/
1. Blender with Quake maps http://www.katsbits.com/tutorials/idtech/exporting-models-as-bsp-maps.php
1. Start server args: +set dedicated 2 +set sv_allowDownload 1 +set sv_dlURL "" +set com_hunkmegs 64 "$@" +set r_fullscreen 0 +set sv_pure 0 +set sv_loadmap oa_bases3 +set net_port 27001 +set net_ip "XXX.XXX.XXX.XXX"
1. Start client args: +set r_fullscreen 0 +set sv_pure 0 +set r_mode 6 +set cg_drawFPS 1 +set net_remote_ip "XXX.XXX.XXX.XXX" +set net_remote_port 27001
1. Start Server in Linux as Deamon: nohup ./server +set dedicated 2 +set sv_allowDownload 1 +set sv_dlURL "" +se
t com_hunkmegs 64 "$@" +set r_fullscreen 0 +set sv_pure 0 +set sv_loadmap oa_bases3 +set net_port 27001 +set net_ip "21
2.237.50.11" &> server.out&
1. DEDICATED preprocessor definition defines server without renderer.

