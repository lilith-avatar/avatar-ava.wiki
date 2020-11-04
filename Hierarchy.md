这里是`avatar-ava.smap`中的Hierarchy层级关系，分为是世界节点数和玩家节点树。

## World Hierarchy 世界节点数
<<<<<<< HEAD
* `Global` 全局作用域，客户端和服务器都会执行 ![编辑器默认][1]
  * `DataStore` 长期数据存储 ![编辑器默认][1]
  * `AutoAssignTeamScript` 自动分配组队脚本  ![编辑器默认][1]
=======
* `Global` 全局作用域，客户端和服务器都会执行 <span style="color:ROYALBLUE;font-size:12px;"[>编辑器默]认</span>
  * `DataStore` 长期数据存储 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
  * `AutoAssignTeamScript` 自动分配组队脚本  <span style="color:ROYALBLUE;font-size:12px;"[>编辑器默]认</span>
>>>>>>> master
  * `LuaFunctionScript` Lua常用函数库
  * `ModuleRequireScript` Ava框架模块脚本载入脚本，用于自定义模块载入
  * `Utility` 工具模块目录，客户端服务器可通用
    * `ModuleUtilModule` 模块载入工具，用于`ModuleRequireScript`里的批量载入
    * `NetUtilModule` 网络事件发送工具
    * `CsvUtilModule` CSV表格载入工具
    * `XlsUtilModule` Excel生成的Lua代码载入工具，转换工具[avatar-x2l](https://github.com/lilith-avatar/avatar-ava-xls2lua)
    * `EventUtilModule` `S_Module`和`C_Module`中的事件自动绑定工具
    * `TimeUtilModule` 时间工具，用于函数的延时执行和按照时间间隔循环执行
<<<<<<< HEAD
    * `LogUtilModule` 日志打印工具 ![已作废][2]
=======
    * `LogUtilModule` 日志打印工具 <span style="color:INDIANRED;font-size:12px;">[已作废]</span>
>>>>>>> master
    * `CamUtilModule` 相机控制工具
    * `UuidModule` 生成UUID
    * `LuaJsonUtilModule` Lua与JSON相互转换工具
    * `ObjPoolUtilModule` 对象池工具
    * `SoundUtilModule` 声音工具
    * `LinkedListModule` 双向链表
  * `Framework` Ava框架目录，用于启动游戏主循环，与游戏业务无关
    * `FrameworkConfigModule` 框架配置模块
    * `ServerHeartbeatModule` 服务器心跳模块
    * `ClientHeartbeatModule` 客户端心跳模块
    * `ServerModule` 服务器主模块，初始化所有`S_Module`的`Init()`后，启动服务器`Update()`
    * `ClientModule` 客户端主模块，初始化所有`C_Module`的`Init()`后，启动客户端`Update()`
    * `ServerBaseModule` 服务器`S_Module`的基类
    * `ClientBaseModule` 客户端`C_Module`的基类
  * `Plugin` 插件模块目录，用于存放独立的自定义插件
    * `FUNC_Guide` 玩家引导插件模块，控制客户端`GuideArchetype`
  * `Define` 定义模块目录，用于存储数据
    * `GlobalDataModule` 全局变量模块，用于存储跨模块的引用的数据
    * `ConstModule` 全局常量模块，运行中不可修改
    * `EventsModule` 全局事件定义模块，包括服务器/客户端，框架运行后会自动生成对应的`CustomEvent`
    * `ConfigModule` 在`Global.Csv`目录下需要预加载的CSV，用于将CSV表格在运行中生成Lua Table
  * `Module` 游戏逻辑模块目录，游戏启动后，服务器/客户端会分别载入对应的模块目录
    * `S_Module` 服务器游戏逻辑目录
      * 服务器逻辑模块放在这里，框架启动后，服务器会自动载入并执行`Init()`和`Update()`
    * `C_Module` 客户端游戏逻辑目录
      * 客户端逻辑模块放在这里，框架启动后，客户端会自动载入并执行`Init()`和`Update()`
      * `LanguageUtilModule` 多语言工具，用于读取多语言表中的翻译文本
  * `Xls` Excel转换成Lua文件目录，框架启动后会自动载入，转换工具[avatar-x2l](https://github.com/lilith-avatar/avatar-ava-xls2lua)
  * `Csv` CSV文件目录，框架启动后会根据`Global.Define.ConfigModule`自动载入生成Lua Table
* `S_Code` 服务器脚本目录
<<<<<<< HEAD
  * `ServerMainScript` Ava框架服务器入口，启动Ava框架 ![入口][3]
* `SpawnLocations` 玩家出生点 ![编辑器默认][1]
* `BGM` 背景音乐 ![编辑器默认][1]
* `Sky` 天空盒 ![编辑器默认][1]
* `Players` 玩家槽位 ![编辑器默认][1]
* `Terrain` 地形 ![编辑器默认][1]
* `StaticSpace` 静态场景节点 ![编辑器默认][1]
  * `BaseFloor` 地面 ![编辑器默认][1]
  
## Player Hierarchy 玩家节点树
* `Player` 玩家Archetype ![编辑器默认][1]
  * `Avatar` 玩家形象 ![编辑器默认][1]
  * `Local` 玩家本地目录，在`Local`下的脚本和对象只对客户端本地可见
    * `Independent` Free节点目录，在`Independent`下的节点是ConstrainFree，详情见[wiki](https://wiki.lilithgames.com/pages/viewpage.action?pageId=24026097) ![编辑器默认][1]
      * `GameCam` 游戏相机 ![编辑器默认][1]
    * `GuiControl` ![编辑器默认][1]
    * `C_Code` 服务器脚本目录
      * `PlayerControlScript` 玩家控制默认脚本，用于控制玩家移动等基本操作 ![编辑器默认][1]
      * `PlayerGuiScript` 玩家GUI默认脚本，用于显示玩家姓名、血条等，控制`NameGui`和`HealthGui` ![编辑器默认][1]
      * `ClientMainScript` Ava框架客户端入口，启动Ava框架  ![入口][3]
  * `NameGui` 玩家姓名UI，被`PlayerGuiScript`脚本控制 ![编辑器默认][1]
  * `HealthGui` 玩家血条UI，被`PlayerGuiScript`脚本控制 ![编辑器默认][1]

* `GuideArchetype` 玩家引导插件所需的Archetype，被`Global.Plugin.FUNC_Guide`插件控制
  * `ClickGuide` 点击事件的UI Panel

[1]: https://img.shields.io/badge/%E7%BC%96%E8%BE%91%E5%99%A8-%E9%BB%98%E8%AE%A4-%09%20%236495ED
[2]: https://img.shields.io/static/v1?label=ava&message=%E5%B7%B2%E4%BD%9C%E5%BA%9F&color=red
[3]: https://img.shields.io/static/v1?label=ava&message=%E5%85%A5%E5%8F%A3&color=green
=======
  * `ServerMainScript` 启动Ava框架-服务器 <span style="color:GREENYELLOW;font-size:12px;">[入口]</span>
* `SpawnLocations` 玩家出生点 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
* `BGM` 背景音乐 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
* `Sky` 天空盒 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
* `Players` 玩家槽位 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
* `Terrain` 地形 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
* `StaticSpace` 静态场景节点 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
  * `BaseFloor` 地面 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
  
## Player Hierarchy 玩家节点树
* `Player` 玩家Archetype <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
  * `Avatar` 玩家形象 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
  * `Local` 玩家本地目录，在`Local`下的脚本和对象只对客户端本地可见
    * `Independent` Free节点目录，在`Independent`下的节点是ConstrainFree，详情见[wiki](https://wiki.lilithgames.com/pages/viewpage.action?pageId=24026097) <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
      * `GameCam` 游戏相机 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
    * `GuiControl` <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
    * `C_Code` 服务器脚本目录
      * `PlayerControlScript` 玩家控制默认脚本，用于控制玩家移动等基本操作 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
      * `PlayerGuiScript` 玩家GUI默认脚本，用于显示玩家姓名、血条等，控制`NameGui`和`HealthGui`<span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
      * `ClientMainScript` 启动Ava框架-客户端 <span style="color:GREENYELLOW;font-size:12px;">[入口]</span>
    * `ControlGui` 玩家控制的默认Panel，包含Joystick和跳跃按钮 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
  * `NameGui` 玩家姓名UI，被`PlayerGuiScript`脚本控制 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>
  * `HealthGui` 玩家血条UI，被`PlayerGuiScript`脚本控制 <span style="color:ROYALBLUE;font-size:12px;">[编辑器默认]</span>

* `GuideArchetype` 玩家引导插件所需的Archetype，被`Global.Plugin.FUNC_Guide`插件控制
  * `ClickGuide` 点击事件的UI Panel
>>>>>>> master
