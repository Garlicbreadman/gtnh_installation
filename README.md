# GTNH Installation Guide
#v2_9_0
## Please read **EVERYTHING***, and read it carefully

### A. First Time Installation
1. Download the JDK 25 LTS for Windows [HERE](https://adoptium.net/temurin/releases)

2. Download Prism Launcher x86-64 .exe installer [HERE](https://prismlauncher.org/download/windows/)

3. If you want the installation of all instances on `D:` instead of `C:` (which is recommended), perform the following:
    1. Before installing launcher, create a folder named e.g. Prism inside `D:`
    2. Run the Prism installer and point it to the folder from step i
    3. A folder named PrismLauncher is created. Inside `D:/Prism/PrismLauncher`, create a new empty `.txt` file named **portable** (this ensures Prism will not default to **C:**)

4. Here, you have **two** options, i or ii:
    1. **The manual step**: Go to Version history and download the version defined at the top of this guide [HERE](https://www.gtnewhorizons.com/downloads/)
    2. **The quick step**: Download the zipped pre-configured instance `GT_New_Horizons_x.x.x_Java_17-26.rar` [HERE](https://drive.google.com/file/d/1AEX30nK4GPKZp9pAZ4-BgFge6Al1VWef/view?usp=drive_link). This is bundled with resourcepacks, mods installed, shaders configured. Disregard stage B and C if you use this step.

5. In the Prism launcher, navigate to **Settings > Java** and untick **Auto-detect Java version** and press **Detect**. Choose the jdk-25 you downloaded in step #1 (it might not look exactly like the image):

    ![Java Detect](./images/java_detect.png#center)

6. Set following memory settings (a good baseline/default - allocate more xms and xmx if your PC can handle it):

    ![Memory Settings](./images/memory_settings.png)

7. In the **Prism launcher > Add Instance > Import > Browse** and choose the .zip file downloaded from step #4



### B. Adding Custom Mods
The following steps apply to first time installers **AND** for updating modpack versions. These steps are required to be able to play on the server: 

1. Perform a first time launch of the game (to load in all files)

2. Download the `client_mods.zip` from [HERE](https://drive.google.com/file/d/1JuZ0Z0lp4-RSaS_-qd19HNv2AzwQCVIk/view?usp=drive_link)

3. Extract the zipped download

4. Put all .jar files under `D:\Prism\PrismLauncher\instances\GT_New_Horizons_x.x.x_Java_17-26\.minecraft\mods`

5. In the same mods folder, delete **journeymap fairplay** (this is replaced by
**journeymap-unlimited**)



### C. Organizing and Configuring Resource Packs and Shaderpacks
1. Download the `resourcepacks.zip` from [HERE](https://drive.google.com/drive/folders/10X9v04ZZCOP1i2z1pvrRcLWc7nqbhJXp?usp=drive_link)

2. Extract the zipped download

3. Put all resource pack .zip files under `D:\Prism\PrismLauncher\instances\GT_New_Horizons_x.x.x_Java_17-26\.minecraft\resourcepacks`

4. Organize the resource packs into this specific order:

    ![Resource Packs](./images/resource_pack_order.png)

5. **Ignore this step if using shader packs**. Perform this step if you use the Realistic Sky resource pack (see screenshot). Navigate to `D:\Prism\PrismLauncher\instances\GT_New_Horizons_2.9.0_Java_17-26\.minecraft\config` and open `mcpatcherforge.cfg`. Set the following lines to true:

    ![MCpatcherforge](./images/mcpatcherforge.png)

6. Shaderpacks can also be installed. Download the `shaderpacks.zip` from [HERE](https://drive.google.com/drive/folders/1eYMQ8iauz9pNVxg7-l1-pGVaqBzCYIPt?usp=drive_link)

7. Add the shaderpack via in-game **Settings > Video Settings > Shader Packs**.
Note: if you use shader packs, disregard step #5 and omit the Realistic Sky resource pack!

### D. Joining Moist Machine Workers Server
1. **In-game > Multiplayer > Add Server**

2. Fill in a suitable Server Name (do not change this name later unless you want to lose your in-game map waypoints)

3. Fill in Server Address (IP-address), as well as port nr. `25565`. E.g. `178.232.80.233:25565`

4. Actual IP-address is located and updated in our discord server under chat `it_hurts_when_ip`. Call the IP bot with the `!ip` command

GTNH has their own [wiki](https://wiki.gtnewhorizons.com/wiki/Main_Page) which can be very helpful. This applies to early and late game, and for new and experienced players!

## **No promises, this is a buggy modpack, ok?
