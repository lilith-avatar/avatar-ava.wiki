这里是`avatar-ava.smap`中的Hierarchy层级关系，分为是[世界节点树](#world)和[玩家节点树](#player)。

## <a name='world'>World Hierarchy</a> 世界节点树
> * **`World`** 世界根节点
>   * **`Global`** 全局作用域，客户端和服务器都会执行 ![编辑器默认][default]
>     * **`DataStore`** 长期数据存储 ![编辑器默认][default]
>     * **`AutoAssignTeamScript`** 自动分配组队脚本  ![编辑器默认][default]
>     * **`LuaFunctionScript`** Lua常用函数库
>     * <a name='ModuleRequireScript'>**`ModuleRequireScript`**</a> Ava框架模块脚本载入脚本，用于自定义模块载入
>     * **`Utility`** 工具模块目录，客户端服务器可通用
>       * **`ModuleUtilModule`** 模块载入工具，用于[`ModuleRequireScript`](#ModuleRequireScript)里的批量载入
>       * **`NetUtilModule`** 网络事件发送工具
>       * **`CsvUtilModule`** CSV表格载入工具，用于载入[`Global.Csv`](#Csv)目录下的CSV文件
>       * **`XlsUtilModule`** Excel生成的Lua代码载入工具，用于载入[`Global.Xls`](#Xls)目录下的Lua文件，转换工具[avatar-x2l](https://github.com/lilith-avatar/avatar-ava-xls2lua)
>       * **`EventUtilModule`** [`S_Module`](#S_Module)和[`C_Module`](#C_Module)中的事件自动绑定工具
>       * **`TimeUtilModule`** 时间工具，用于函数的延时执行和按照时间间隔循环执行
>       * **`LogUtilModule`** 日志输出工具 ![已作废][out-of-date]
>       * **`CamUtilModule`** 相机控制工具
>       * **`UuidModule`** 生成UUID
>       * **`LuaJsonUtilModule`** Lua与JSON相互转换工具
>       * **`ObjPoolUtilModule`** 对象池工具
>       * **`SoundUtilModule`** 声音工具
>       * **`LinkedListModule`** 双向链表
>     * **`Framework`** Ava框架目录，用于启动游戏主循环，与游戏业务无关
>       * **`FrameworkConfigModule`** 框架配置模块
>       * **`ServerHeartbeatModule`** 服务器心跳模块
>       * **`ClientHeartbeatModule`** 客户端心跳模块
>       * **`ServerModule`** 服务器主模块，初始化所有[`S_Module`](#S_Module)的`Init()`后，启动服务器`Update()`
>       * **`ClientModule`** 客户端主模块，初始化所有[`C_Module`](#C_Module)的`Init()`后，启动客户端`Update()`
>       * **`ServerBaseModule`** 服务器[`S_Module`](#S_Module)下游戏逻辑脚本模块的基类
>       * **`ClientBaseModule`** 客户端[`C_Module`](#CC_Module)下游戏逻辑脚本模块的基类
>     * **`Plugin`** 插件模块目录，用于存放独立的自定义插件
>       * <a name='FUNC_Guide'>**`FUNC_Guide`**</a> 玩家引导插件模块，控制客户端[`GuideArchetype`](#GuideArchetype)
>     * **`Define`** 定义模块目录，用于存储数据
>       * **`GlobalDataModule`** 全局变量模块，用于存储跨模块的引用的数据
>       * **`ConstModule`** 全局常量模块，运行中不可修改
>       * **`EventsModule`** 全局事件定义模块，包括服务器/客户端，框架运行后会自动生成对应的`CustomEvent`
>       * <a name='ConfigModule'>**`ConfigModule`**</a> 在[`Global.Csv`](#Csv)目录下需要预加载的CSV，用于将CSV表格在运行中生成Lua Table
>     * **`Module`** 游戏逻辑模块目录，游戏启动后，服务器/客户端会分别载入对应的模块目录
>       * <a name='S_Module'>**`S_Module`**</a> 服务器游戏逻辑目录
>         * 服务器逻辑模块放在这里，框架启动后，服务器会自动载入并执行`Init()`和`Update()`
>       * <a name='C_Module'>**`C_Module`**</a> 客户端游戏逻辑目录
>         * 客户端逻辑模块放在这里，框架启动后，客户端会自动载入并执行`Init()`和`Update()`
>         * **`LanguageUtilModule`** 多语言工具，用于读取多语言表中的翻译文本
>     * <a name='Xls'>**`Xls`**</a> Excel转换成Lua文件目录，框架启动后会自动载入，转换工具[avatar-x2l](https://github.com/lilith-avatar/avatar-ava-xls2lua)
    * <a name='Csv'>**`Csv`**</a> CSV文件目录，框架启动后会根据[`Global.Define.ConfigModule`](#ConfigModule)自动载入生成Lua Table
>   * **`S_Code`** 服务器脚本目录
>     * **`ServerMainScript`** Ava框架服务器入口，启动Ava框架 ![入口][entry]
>   * **`SpawnLocations`** 玩家出生点 ![编辑器默认][default]
>   * **`BGM`** 背景音乐 ![编辑器默认][default]
>   * **`Sky`** 天空盒 ![编辑器默认][default]
>   * **`Players`** 玩家槽位 ![编辑器默认][default]
>   * **`Terrain`** 地形 ![编辑器默认][default]
>   * **`StaticSpace`** 静态场景节点 ![编辑器默认][default]
>     * **`BaseFloor`** 地面 ![编辑器默认][default]

## <a name='player'>Player Hierarchy</a> 玩家节点树 
> * **`Player`** 玩家Archetype ![编辑器默认][default]
>   * **`Avatar`** 玩家形象 ![编辑器默认][default]
>   * **`Local`** 玩家本地目录，在`Local`下的脚本和对象只对客户端本地可见
>     * **`Independent`** Free节点目录，在`Independent`下的节点是ConstrainFree，详情见[wiki](https://wiki.lilithgames.com/pages/viewpage.action?pageId=24026097) ![编辑器默认][default]
>       * **`GameCam`** 游戏相机 ![编辑器默认][default]
>     * **`GuiControl`** ![编辑器默认][default]
>     * **`C_Code`** 服务器脚本目录
>       * **`PlayerControlScript`** 玩家控制默认脚本，用于控制玩家移动等基本操作 ![编辑器默认][default]
>       * <a name='PlayerGuiScript'>**`PlayerGuiScript`**</a> 玩家GUI默认脚本，用于显示玩家姓名、血条等，控制[`NameGui`](#NameGui)和[`HealthGui`]>(#HealthGui) ![编辑器默认][default]
>       * **`ClientMainScript`** Ava框架客户端入口，启动Ava框架  ![入口][entry]
>   * <a name='NameGui'>**`NameGui`**</a> 玩家姓名UI，被[`PlayerGuiScript`](#PlayerGuiScript)脚本控制 ![编辑器默认][default]
>   * <a name='HealthGui'>**`HealthGui`**</a> 玩家血条UI，被[`PlayerGuiScript`](#PlayerGuiScript)脚本控制 ![编辑器默认][default]
> 
> * <a name='GuideArchetype'>**`GuideArchetype`**</a> 玩家引导插件所需的Archetype，被[`Global.Plugin.FUNC_Guide`](#FUNC_Guide)插件控制
>   * **`ClickGuide`** 点击事件的UI Panel

[default]: https://img.shields.io/static/v1?style=flat-square&label=编辑器&message=默认&color=blue
[out-of-date]: https://img.shields.io/static/v1?style=flat-square&label=ava&message=已作废&color=red
[entry]: https://img.shields.io/static/v1?style=flat-square&label=ava&message=入口&color=green