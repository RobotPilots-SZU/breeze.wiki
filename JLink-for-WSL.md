## 1 硬件
闲鱼上购买可以支持最新JLink驱动的JLink。
下面这两款是测试过可用的(╹ڡ╹ )

![image.png](https://raw.githubusercontent.com/IsaacZH/FigureBed/master/20250901095707.png)

## 2 Flash
烧录方法：
1. **Windows + JFlash**:
	- 在Windows上使用JFlash烧录编译好的二进制文件。
	- 缺点：是每次烧录都要切窗口，不能一键编译烧录；WSL中编译完后JFlash不会自动reload，需要手动再次加载二进制文件。
2. **USB端口归属到WSL**
	- 使用usbipd归属jlink的USB端口到WSL中，在WSL中使用命令行烧录。
	- 缺点：USB端口归属到WSL后就无法在Windows下访问，而ozone的可视化界面只能在Windows上运行，烧录和debug不能做到无缝切换。
3. **JLink LAN Mode 远程连接**
	- 使用JLink的LAN Mode远程连接到WSL中，WSL烧录时使用远程IP连接。ozone使用USB连接，可以做到无缝切换。
### 2.1 JFlash
- Windows中下载 `J-Link Software and Documentation Pack`（
	[SEGGER - The Embedded Experts - Downloads - J-Link / J-Trace](https://www.segger.com/downloads/jlink/)）。
- 在JFlash中选择bin或hex文件烧录即可。
### 2.2 LAN Mode
Reference: [WSL - SEGGER Knowledge Base](https://kb.segger.com/WSL)
#### 2.2.1 环境配置
1. 下载 `J-Link Software and Documentation Pack`。
	[SEGGER - The Embedded Experts - Downloads - J-Link / J-Trace](https://www.segger.com/downloads/jlink/)

![image.png](https://raw.githubusercontent.com/IsaacZH/FigureBed/master/20250831205846.png)

2. Windows点击安装包安装即可。
3. 将下载好的安装包复制到WSL中，并使用apt安装。
```shell
isaac@ISAAC-DESKTOP:~/downloads$ ls
JLink_Linux_V858_x86_64.deb
```

```shell
sudo apt update
sudo apt install ./JLink_Linux_V858_x86_64.deb
```

4. Windows中打开`J-Link Remote Server`，选择`Use LAN`。

![image.png](https://raw.githubusercontent.com/IsaacZH/FigureBed/master/20250831210252.png)

5. 在CMD中输入`ipconfig`获取WSL对应的IP地址。

![image.png](https://raw.githubusercontent.com/IsaacZH/FigureBed/master/20250831210700.png)

6. 回到WSL中，将目标设备和IP改成自己所对应的。

```shell
JLinkExe -device STM32F407IG -ip 172.20.144.1 -if SWD -speed 4000 -autoconnect 1
```
Remote Server和WSL中显示连接成功。

![image.png](https://raw.githubusercontent.com/IsaacZH/FigureBed/master/20250831211037.png)

#### 2.2.2 代码烧录
1. 配置 jlink 脚本文件: `flash.jlink` 
```jlink
loadfile build/zephyr/zephyr.hex
r
g
exit
```
-  `loadfile build/zephyr/zephyr.hex` → 把程序烧进 Flash，并在结束时会让 CPU 停在复位向量。
-  `r` → 再次复位 MCU，并停住。
-  `g` → 让 MCU 开始运行用户程序。
-  `exit` → 退出 JLinkExe。

2. 命令行中执行烧录
```shell
JLinkExe -device STM32F407IG -if SWD -speed 4000 -ip 172.20.144.1 -autoconnect 1 -CommanderScript samples/boards/rm_typec/flash.jlink 
```
- `-device STM32F407IG` → 指定目标芯片型号为 STM32F407IG。
- `-if SWD` → 指定使用SWD。
- `-speed 4000` → 时钟频率，单位 kHz。
- `-ip 172.20.144.1` → WSL IP 地址。
- `-autoconnect 1` → 自动连接目标 MCU，值为 1 表示自动尝试连接并识别芯片。
- `-CommanderScript samples/boards/rm_typec/flash.jlink` → 指定脚本文件。

#### 2.2.3 VSCode Task
1. 在./.vscode/下创建`task.json`，变量参数可以根据自己需求修改
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "command": "west",
            "args": [
                "build",
                "-p", "auto",
                "-b", "rm_typec",
                "samples/boards/rm_typec/button/"
            ],
            "group": "build",
        },
        {
            "label": "flash",
            "type": "shell",
            "command": "JLinkExe",
            "args": [
                "-device", "STM32F407IG",
                "-if", "SWD",
                "-speed", "4000",
                "-ip", "172.20.144.1",
                "-autoconnect", "1",
                "-CommanderScript", "samples/boards/rm_typec/flash.jlink"
            ],
            "group": "build",
        },
        {
            "label": "build & flash",
            "dependsOn": ["build", "flash"],
            "dependsOrder": "sequence",
            "group": "build",
        }
    ]
}
```
2. 按 **Ctrl+Shift+B** → 弹出菜单：
    - build
    - flash
    - build & flash
3. 任选一个执行
## 3 Debug
1. 下载ozone：[SEGGER - The Embedded Experts - Downloads - J-Link / J-Trace](https://www.segger.com/downloads/jlink/#Ozone)
2. 打开ozone，创建新工程，并选择对应编译好的elf文件。

![image.png](https://raw.githubusercontent.com/IsaacZH/FigureBed/master/20250901092834.png)

3. ozone 会报错找不到文件，因为elf中的路径是在WSL中的相对路径，需要在console中输入指令把路径映射过去，这里映射的相对路径根据自己实际情况修改。
```
Project.AddPathSubstitute("/home/isaac/", "//wsl.localhost/Ubuntu-24.04/home/isaac/");
```

![image.png](https://raw.githubusercontent.com/IsaacZH/FigureBed/master/20250901095046.png)

输入完成后ozone就可以正常找到源文件😋
可以在project中添加这句话命令，就可以不用每次都输入了

<img width="314" height="328" alt="image" src="https://github.com/user-attachments/assets/7a4e98c7-f86a-4d2c-bcda-8a16e1da3204" />

<img width="723" height="244" alt="image" src="https://github.com/user-attachments/assets/5a064639-35ec-4736-96a8-1a28e01f4c94" />

