编译AMI的Codebase，要根据ReleaseNotes中说明的"AMI Build Tools Label"，下载对应版本的VisualeBios (VEB)，并完成一系列环境设定……

如果开发多个Codebase，通常要准备多个版本的VEB供切换，每个Project在打开前都要先确认下该用哪一版VEB……

此集成包探索一种更高效的Coding方案，开发者不用考虑VEB版本，并且可选用任意IDE工具……

多数情况下VEB只是用来下载AMISVN上的Source以及查看和编写代码，因此只需安装一个VEB就足以，并且不需要在VEB里配置环境，在任意位置或IDE下直接输入命令进入WorkSpace进行编译：

* _Example 1. 在资源管理器地址栏直接进行编译_

![ExplorerBuild.gif](assets/ExplorerBuild.gif)

* _Example 2. 在VS Code下执行编译_

![VscodeBuild.gif](assets/VscodeBuild.gif)

上图两个示例可看到，不再需要打开VEB然后再等待Project Loading好，也不需要对IDE作任何环境配置，哪怕在文件资源管理器地址栏，也能直接调出编译进程。

---

从AMI Customer Portal (https://cp.ami.com/) 下载VisualeBios压缩包，解压后看到压缩包内主要包含两部分内容，一个是BuildTools文件夹，另一个是VisualeBios文件夹：

![VebArchive.png](assets/VebArchive.png)

_Figure-1 VisualeBios压缩包内容_

这个BuildTools是依据EDK II的BaseTools来定制的并附含了AMI自家的一些Tools，下图为EDK II指导文档对编译环境配置的描述：

![BuildUDK17.png](assets/BuildUDK17.png)

_Figure-2 How to Build UDK2017_

链接为UDK2017编译指南：https://github.com/tianocore/tianocore.github.io/wiki/UDK2017-How-to-Build

另一个文件夹VisualeBios包含的是我们打开Project编辑代码的IDE工具，AMI在开源软件 [**Eclipse**](https://www.eclipse.org/downloads/) 的基础上经过定制化形成了自家的专用IDE，（VEB从第34版开始如果下载的是Windows with JRE版，则不是必须要安装JAVA JRE才能运行了，因为Eclipse集成了JRE）：

![Eclipse.png](assets/Eclipse.png)

_Figure-3 Eclipse官网_

至此VisualeBios软件压缩包结构已经清楚了，一个是编译代码所必须的Tools，另一个是查看和编写代码的VisualeBios IDE，对于查看和编写代码我们知道有多种软件可实现目的，例如Visual Studio (Code)、Source Insight等。

---

接下来开始整合所有环境资源，先总结下整个编译过程所依赖的环境：

① VS 编译器、② Python、③ Java (AMISDL依赖JRE)、④ BuildTools

**一、** 在任意位置新建一个文件夹并命名为AptioVBuildEnv，再新建4个子文件夹分别为：BuildTools、EWDK1703、Program、WinDDK。

![AptioVBuildEnv.png](assets/AptioVBuildEnv.png)

_Figure-4 AptioVBuildEnv文件夹结构_

**二、** VS 编译器是需要安装Visual Studio及C/C++编译环境的，由于安装配置过程比较繁琐，可采用微软集成好的Command Line编译环境包：WinDDK以及EWDK，只需下载好文件放在那即可，在调用VS环境时也更加方便。

WinDDK官方下载地址：

https://www.microsoft.com/download/confirmation.aspx?id=11800

EWDK 1703官方下载地址：

[https://learn.microsoft.com/en-us/legal/windows/hardware/enterprise-wdk-license-2015](https://go.microsoft.com/fwlink/p/?LinkID=846038)

所有WDK环境下载：

https://docs.microsoft.com/en-us/windows-hardware/drivers/other-wdk-downloads

下载完毕后将WinDDK和EWDK1703下的所有文件拷贝到”AptioVBuildEnv\\EWDK1703″以及”AptioVBuildEnv\\WinDDK”目录下：

![WDK.png](assets/WDK.png)

_Figure-5 整合VS编译环境包_

**三、** Python只需安装Python 2.7.18到默认路径”_C:\\Python27_ “下即可，AMI在”_SetMicrosoftCompilerEnvironment.mak_“文件中会自动设置默认的Python环境。

Python官方下载地址 https://www.python.org/downloads/windows/

![SetMicrosoftCompilerEnvironment.png](assets/SetMicrosoftCompilerEnvironment.png)

_Figure-6 "SetMicrosoftCompilerEnvironment.mak"_

**四、** Java Jre官方下载地址 https://www.java.com/zh-CN/download/manual.jsp

**五、** AMI BuildTools需要登录账号从Customer Portal下载，我们先将所需版本的”\_Aptio_5.x_TOOLS_x_x”下载到本地，解压后仅将”_BuildTools_“文件夹复制出来归纳好并依据版本重命名，比如将”_Aptio_5.x_TOOLS_JRE_37_1.zip_“解压后只需把里面的”_BuildTools_“文件夹重命名为”_37.1_“然后拷贝到”_AptioVBuildEnv\\BuildTools_“文件夹下，另一个文件夹”_VisualeBios_“只是IDE工具不需要用它，如下图所示：

![BuildTools.png](assets/BuildTools.png)

_Figure-7 整合AMI BuildTools_

后期Maintain说明：上图示例中是将BuildTools V30\~45集中整合到一起，随着时间的推移，AMI会发行更新的版本，届时按照同样的方法将最新的Tools整合到这里。

**六、** 配置Windows系统环境变量（配置完最好重启一下系统），将编译环境集成到系统中便于直接调用编译指令，新建 **APTIOV_BUILD_ENV** 变量并填写AptioVBuildEnv文件夹所在路径，同时在PATH中新增 **%APTIOV_BUILD_ENV%\\Program** 即可：

![WinEnvVars.png](assets/WinEnvVars.png)

_Figure-8 Windows系统环境变量设置_

**七、** 制作”AptioVBuildEnv\\Program”目录下的运行脚本程序，回顾下我们在配置VEB编译环境时，需要设置以下几个变量：① TOOLS_DIR、② EWDK_DIR、③ CCX86DIR & CCX64DIR（虽然目前较新的CRB已经完全基于EWDK编译，不再需要WinDDK了，但有时我们还是要维护一些老旧平台），接下来我们自己编写3个批处理文件分别对应着 ReBuild All (F9)、Build (F7)、Clean。

```dos
@echo off
title ReBuild All    %cd%

set WORKSPACE=%cd%
if "%1" == "" (
  set /p TOOLS_VER=Build Tools: 
) else (
  set TOOLS_VER=%1
)
set TOOLS_DIR=%APTIOV_BUILD_ENV%\BuildTools\%TOOLS_VER%
set EWDK_DIR=%APTIOV_BUILD_ENV%\EWDK1703
set WINDDRPATH=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86
set CCX86DIR=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86\x86
set CCX64DIR=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86\amd64
set PATH=%TOOLS_DIR%;%EWDK_DIR%;%WINDDRPATH%;%CCX86DIR%;%CCX64DIR%;%PATH%

make rebuild
pause
```

```dos
@echo off
title Build    %cd%

set WORKSPACE=%cd%
if "%1" == "" (
  set /p TOOLS_VER=Build Tools: 
) else (
  set TOOLS_VER=%1
)
set TOOLS_DIR=%APTIOV_BUILD_ENV%\BuildTools\%TOOLS_VER%
set EWDK_DIR=%APTIOV_BUILD_ENV%\EWDK1703
set WINDDRPATH=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86
set CCX86DIR=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86\x86
set CCX64DIR=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86\amd64
set PATH=%TOOLS_DIR%;%EWDK_DIR%;%WINDDRPATH%;%CCX86DIR%;%CCX64DIR%;%PATH%

make
pause
```

```dos
@echo off
title Clean    %cd%

set WORKSPACE=%cd%
if "%1" == "" (
  set /p TOOLS_VER=Build Tools: 
) else (
  set TOOLS_VER=%1
)
set TOOLS_DIR=%APTIOV_BUILD_ENV%\BuildTools\%TOOLS_VER%
set EWDK_DIR=%APTIOV_BUILD_ENV%\EWDK1703
set WINDDRPATH=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86
set CCX86DIR=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86\x86
set CCX64DIR=%APTIOV_BUILD_ENV%\WinDDK\7600.16385.1\bin\x86\amd64
set PATH=%TOOLS_DIR%;%EWDK_DIR%;%WINDDRPATH%;%CCX86DIR%;%CCX64DIR%;%PATH%

make clean
pause
```

接着我们将这3个脚本转换成可执行程序.exe格式并分别命名为 `amib`、`amim`、`amic`，如需为了美观可在网上随便找一个AMI的Logo作为执行程序的ICON，完毕后将这3个程序文件放入`AptioVBuildEnv\Program`目录下：

![Program.png](assets/Program.png)

_Figure-9 自制Launch Tools_

至此我们回顾下”AptioVBuildEnv”文件夹结构：① BuildTools存放着集中整合的AMI编译工具、② EWDK1703存放着微软的VS2015环境、③ Program存放着我们自制的脚本程序、④ WinDDK存放着微软旧平台VS环境。

如有兴趣可克隆尝试，后续自行将BuildTools文件夹整备好即可（AMI BuildTools须商业授权），由于EDWK1703和WinDDK文件过大，在Clone之前须Enable longpaths避免拉取失败。

```bash
git config --global core.longpaths true
```

---

接下来说明该环境集成包的使用方法及原理：

当我们用VEB打开某个Project并点击“编译”那个快捷小图标时，这背后发生了什么？点击菜单栏 Project -\> Settings 会发现，全编译是在执行 `make rebuild`，编译是在执行 `make`，清理Project是在执行 `make clean`，这些指令定义在 **_.veb_** 文件并结合 **_makefile_** 共同生效：

![ProjectSettings.png](assets/ProjectSettings.png)

_Figure-10 VEB Project Settings_

本文开头部分的两个Example动态图中，WorkSpace在命令行模式下输入”amib 31″进入了ReBuild All进程，那么 ① “amib”是什么？② “31”是什么？

“amib”是我们编写的脚本文件转换成的 .exe执行程序，它的路径被添加到了PATH中，因此我们能够在任意位置Call到它，在原始脚本文件的末尾可看到它最后执行的就是”make rebuild”，同理”amim”的脚本中末尾指令为”make”，”amic”的脚本中末尾指令为”make clean”。

“31”是输入参数，在文中的**第五节**里我们将BuildTools重命名并集中起来，重命名的目的就是让输入参数能够直接关联着BuildTools的存放路径，在脚本文件里可看到，输入参数 “%1” 被带入并最终设置到 “TOOLS_DIR” 中，即当前Project需要用哪个版本的BuildTools就在输入参数中指定。

同时可看到如果不带输入参数直接运行，即 “%1” 的值为空，那么脚本程序会停下来输出提示并等待指定Tools版本：

![rundirectly.gif](assets/rundirectly.gif)简而言之，CMD环境进入WorkSpace，全编译”amib”，编译”amim”，清理”amic”，再输入CRB要求的BuildTool版本号。