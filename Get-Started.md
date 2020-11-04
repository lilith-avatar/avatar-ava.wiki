本手册旨在让大家快速上手本框架，更多的作为范例供大家查阅，在网盘上有更加详细的框架及编辑器运行机制讲解视频。若有不足或者新需求，请随时指出。

## 目录

> - [适用对象](#适用对象)
> - [层级结构](#层级结构)
> - [框架启动流程](#框架启动流程)
> - [Script](#Script)
>   - [LuaFunction](#LuaFunction)
>   - [ModuleRequire](#ModuleRequire)
>   - [ServerMain](#ServerMain)
>   - [PlayerMain](#PlayerMain)
> - [Module](#Module)
>   - [Define](#Define)
>      - [GlobalDef](#GlobalDef)
>      - [ConstDef](#ConstDef)
>   - [服务器模块](#服务器模块)
>      - [GameMgrModule](#GameMgrModule)
>      - [CsvConfigModule](#CsvConfigModule)
>      - [编写一个服务器模块](#编写一个服务器模块)
>   - [客户端模块](#客户端模块)
>      - [PlayerMgrModule](#PlayerMgrModule)
>      - [编写一个客户端模块](#编写一个客户端模块)
>   - [双端通信](#前后端通信)
>      - [NetUtil](#NetUtil)
>      - [事件监听](#事件监听)
>      - [事件绑定](#事件绑定)
> - [Plugin](#Plugin)
>   - [UI动效编辑](#UI动效编辑)
> - [参考手册](#参考手册)


## 适用对象
本手册适用于对编辑器、Lua以及面向对象有一定了解，想快速上手框架的同学。

## 层级结构

### Hierarchy
> * **`World`** 世界根节点
> 	* **`Global`** 全局作用域，客户端和服务器都会执行 ![编辑器默认][default]
>     * **`LuaFunctionScript`** Lua常用函数库
>     * <a name='ModuleRequireScript'>**`ModuleRequireScript`**</a> Ava框架模块脚本载入脚本，用于自定义模块载入
>     * **`Utility`** 工具模块目录，客户端服务器可通用
>     * **`Framework`** Ava框架目录，用于启动游戏主循环，与游戏业务无关
>     * **`Plugin`** 插件模块目录，用于存放独立的自定义插件
>     * **`Define`** 定义模块目录，用于存储数据
>     * **`Module`** 游戏逻辑模块目录，游戏启动后，服务器/客户端会分别载入对应的模块目录
>       * <a name='S_Module'>**`S_Module`**</a> 服务器游戏逻辑目录
>       * <a name='C_Module'>**`C_Module`**</a> 客户端游戏逻辑目录

详细框架结构参考[Hierarchy][hierarchy]


### 层级引用关系

* 游戏逻辑层：`Define`，`S_Module`，`C_Module`
* 框架层：`Framework`
* 基础层：`LuaFunctionScript`，`ModuleRequireScript`，`Utility`

引用关系：自上而下引用，禁止反向引用。

* 逻辑层可以引用框架层和基础层的模块脚本
* 框架层可以引用基础层，但是不允许引用游戏逻辑层的
* 基础层不引用任何其他模块

(`Plugin`插件内容独立于框架，稍后会更新)

## 框架启动流程
1. 运行`LuaFunctionScript`，在`_G`下扩展Lua标准库
2. 运行`ModuleRequireScript`，载入`Global`下的所有脚本，载入顺序自上而下
   * 客户端/服务器在各自的Lua虚拟机中载入基础层、框架层、游戏逻辑层代码
3. 启动框架
   * 服务器：运行`World.S_Code.ServerMainScript`，会执行`ServerModule`中的`Run`函数
   * 客户端：运行`Player.C_Code.ClientMainScript`，会执行`ClientModule`中的`Run`函数
4. 框架层运行：在`ServerModule`和`ClientModule`中启动服务器/客户端框架
   1. 初始化全局随机种子，用于Lua的`math.random()`函数
   2. 初始化心跳
   3. 根据`EventsModule`中定义的事件，生成对应的`CustomEvent`节点
   4. 预加载所有的CSV表格，转换为Lua Table，加载的CSV在`ConfigModule`里定义
   5. 启动心跳
   6. 初始化游戏逻辑层模块：运行游戏逻辑层模块的`Init()`函数
   7. 启动`Update()`函数：运行游戏逻辑层每个模块中的`Update()`更新函数

## Script

框架相对于原本编辑器新增了一些脚本，本部分将讲解这些脚本的作用

### LuaFunction

打开World->Global下的`LuaFunctionScript`，可以看到非常多的函数定义，这些是对Lua标准库的扩展，具体的用法可以查看[注释][lua_func_script]或者查看[Wiki][lua_func_wiki]上的使用说明

### ModuleRequire

框架的模块引用脚本，所有模块都应该在这里引用，并且可以在全局进行调用

### ServerMain

服务器代码的入口，原则上不必更改ServerMain中的内容，在框架自带的脚本中有一些用来测试的代码，可以删去，更改为如下：
``` lua
	--- 服务器代码入口
	-- @script Server Main Function
	-- @copyright Lilith Games, Avatar Team
	-- @author XXX, XXX

	GameMgr:Init()
	invoke(
    function()
        GameMgr:StartUpdate()
    end
	)
```
### PlayerMain

客户端代码的入口，对PlayerMgr进行了初始化，不用更改里面的内容

## Module
框架中所有的模块都存放在World->Global->Module下，打开编辑器中的目录可以看到S\_Module和C\_Module两个文件夹，分别存放服务器模块和客户端模块。此部分主要介绍框架中自带的模块，以及如何着手编写模块。

### Define

框架的World->Define目录下自带了两个模块，在模块下可以进行一些全局的定义。

#### GlobalDef
全局变量在GlobalDef下定义

#### ConstDef
全局常量在ConstDef下定义

### 服务器模块
框架服务器模块中自带有`GameMgrModule`和`CsvConfigModule` (其实还有`ExampleAModule`模块，但仅仅是示例，不算在框架自带模块内)
 
本部分具体讲解这两个模块的作用，以及如何自己编写一个服务器模块。

#### GameMgrModule
打开World->Global->Module->S\_Module下的`GameMgrModule`模块可以看到：

``` lua    
	--- 初始化
	function GameMgr:Init()
	    print('[信息] GameMgr:Init')
    	this = self
    	self:InitListeners()

    	-- TODO: 其他服务器模块初始化
    	ExampleA:Init()
    	CsvConfig:Init()
	end
``` 
这是模块的初始化函数，所有的服务器模块初始化都将在这里执行，并建议所有模块的初始化函数都命名为`Init()`

``` lua
	--- 初始化Game Manager自己的监听事件
	function GameMgr:InitListeners()
    	EventUtil.LinkConnects(world.S_Event, GameMgr, 'GameMgr', this)
	end
``` 
这是模块的监听事件函数，在后面具体编写服务器模块的时候我们可能也会使用到

``` lua
	--- Update函数
	-- @param dt delta time 每帧时间
	function GameMgr:Update(dt)
    	-- TODO: 其他服务器模块Update
    	ExampleA:Update(dt)
	end
``` 
这是模块的Update函数，每个服务器模块中需要每帧执行的事件都会放到这里进行调用

本部分只是对GameMgrModule进行了一些最简单的介绍，在后面的部分会讲解如何使用他们



#### CsvConfigModule

这是一个CSV读表工具，在 [CSV读表工具](https://wiki.lilithgames.com/x/RGEMAg "Wiki") 和代码注释中已经有非常详细的说明，本部分不再赘述。



#### 编写一个服务器模块

在World->Module->S_Module中新建一个`ModuleScript`,命名为`PrintAModule`，代码如下：
``` lua
	---这是一个只会打印A的模块
	-- @module PrintAModule
	local PrintA, this = {}, nil
	
	--- 初始化
	function PrintA:Init()
	    print('[信息]PrintAModule:初始化')
	    this = self
	    self:InitListeners()
	end
	
	function PrintA:InitListeners()
	    EventUtil.LinkConnects(world.S_Event, PrintA, 'PrintA', this)
	end
	
	--- Update函数
	-- @param dt delta time 每帧时间
	function PrintA:Update(dt)
	    print('我是一个每帧都会打印的A')
	end
	
	return PrintA
``` 
然后在World->Global下的`ModuleRequireScript`中引用该模块：
``` lua
	-- Server Modules
	GameMgr = require(Module.S_Module.GameMgrModule)
	CsvConfig = require(Module.S_Module.CsvConfigModule)
	ExampleA = require(Module.S_Module.ExampleAModule)
	PrintA = require(Module.S_Module.PrintAModule) -- 新增的模块
``` 
在`GameMgrModule`（希望你还记得他在哪）中，对函数进行初始化：
``` lua
	--- 初始化
	function GameMgr:Init()
	    print('[信息] GameMgr:Init')
	    this = self
	    self:InitListeners()
	
	    -- TODO: 其他服务器模块初始化
	    ExampleA:Init()
	    CsvConfig:Init()
		PrintA:Init() -- 新增的初始化函数
	end
``` 
运行编辑器会在Output中得到以下结果:
``` lua
    [2020-04-26 22:12:03.226] [信息]PrintAModule:初始化 
    [2020-04-26 22:12:03.226] [信息] PrintA共绑定0个事件 
``` 
出现以上结果说明模块初始化成功了,但似乎我们编写的Update函数还没有执行成功，所以回到`GameMgrModule`，我们在Update函数下添加一行代码：
``` lua
	PrintA:Update(dt)
``` 
整个Update函数变成了：
``` lua	
	--- Update函数
	-- @param dt delta time 每帧时间
	function GameMgr:Update(dt)
    	-- TODO: 其他服务器模块Update
    	ExampleA:Update(dt)
		PrintA:Update(dt) -- 新增的Update函数
	end
```
再次运行编辑器，我们在Output中我们就能看到每帧都在输出如下内容：
``` lua
	[2020-04-26 22:16:39.076] 我是一个每帧都会打印的A 
``` 
至此，我们就在框架中添加了一个会每帧输出字母'A'的模块。

### 客户端模块

框架客户端模块中自带有`PlayerMgrModule`

本部分具体讲解这个模块的作用，以及如何自己编写一个客户端模块。

#### PlayerMgrModule

打开World->Global->Module->C_Module下的`PlayerMgrModule`

如同`GameMgrModule`模块一样,有初始化函数及Update函数，作用与`GameMgrModule`一样，不过这个模块是在客户端执行的

#### 编写一个客户端模块

首先在Archetype->Player->Local->ScreenGUI下新建一个`Button`，命名为`BtnPrint`，然后在World->Module->C_Module中新建一个`ModuleScript`,命名为`ButtonPrintModule`，代码如下：
``` lua
	---这是一个玩家点击对应按钮就会输出的模块
	-- @module ButtonPrintModule
	local ButtonPrint, this = {}, nil
		
	--- 初始化
	function ButtonPrint:Init()
		print('[信息]ButtonPrintModule:初始化')
		this = self
		self:InitListeners()
		
		--绑定按钮事件
		localPlayer.Local.ScreenGUI.BtnPrint.OnClick:Connect(PrintButton)
	end
		
	function ButtonPrint:InitListeners()
		EventUtil.LinkConnects(localPlayer.C_Event, ButtonPrint, 'ButtonPrint', this)
	end


	function PrintButton()
		print('[客户端]你点击了按钮')
	end
		
	return ButtonPrint
```
打开`ModuleRequireScript`,在初始化函数中增加以下代码：
``` lua
	ButtonPrint = require(Module.C_Module.ButtonPrintModule) 
```
整个文件变成了以下这样：
``` lua
	--- 将Global.Module目录下每一个用到模块提前require,定义为全局变量
	-- @script Module Defines
	-- @copyright Lilith Games, Avatar Team

	-- Utilities
	NetUtil = require(Utility.NetUtilModule)
	CsvUtil = require(Utility.CsvUtilModule)
	EventUtil = require(Utility.EventUitlModule)

	-- Defines
	GlobalDef = require(Define.GlobalDefModule)
	ConstDef = require(Define.ConstDefModule)

	-- Server Modules
	GameMgr = require(Module.S_Module.GameMgrModule)
	CsvConfig = require(Module.S_Module.CsvConfigModule)
	ExampleA = require(Module.S_Module.ExampleAModule)

	-- Client Modules
	PlayerMgr = require(Module.C_Module.PlayerMgrModule)
	ExampleB = require(Module.C_Module.ExampleBModule)
	ButtonPrint = require(Module.C_Module.ButtonPrintModule)  -- 新增的代码
``` 
在这里要注意，应该将客户端模块放在指定的地方

打开`PlayerMgrModule`,在初始化函数中加入以下的代码(希望你还记得怎么让模块初始化)：
``` lua
	ButtonPrint:Init()
``` 
然后运行编辑器，可以看到Output中有以下输出:
``` lua
	[2020-04-27 00:26:41.935] [信息]ButtonPrintModule:初始化 
```
点击界面中的按钮，Output中会增加一行输出：
``` lua
	[2020-04-27 00:26:48.410] [客户端]你点击了按钮 
```
至此，我们就编写了一个简单的客户端模块，其中涉及到了一些事件绑定，将在下一个部分进行讲解


### 双端通信
框架中提供了`NetUtilModule`模块来进行双端通信

这一部分主要讲解如何进行事件绑定、事件监听以及NetUtil模块。

#### NetUtil
打开World->Global->Utility下的`NetUtilModule`,其中内置了以下两种函数：
``` lua
	NetUtil.Fire_C(_eventName, _player, ...)

	NetUtil.Fire_S(_eventName, ...)
```
其中Fire_C是向客户端通信，Fire_S是向服务端通信。

例如：
``` lua
	NetUtil.Fire_C('PlayerRebornEvent',_player,1)
```
会触发客户端下名为`PlayerRebornEvent`的事件，传输的参数为`1`。

#### 事件监听
对于不是编辑内部自带的事件，我们可以用InitListener()的方式去监听，这个函数会用到World->Global->Utility下的`EventUtilModule`中的`EventUtil.LinkConnects(_eventFolder, _module, _moduleName, _this)`

关于这个方法的详细参数，可以[查看注释](https://github.com/lilith-avatar/avatar-ava/blob/master/Code/Luas/%5B'World'%5D%5B'Global'%5D%5B'Utility'%5D%5B'NetUtilModule'%5D.ModuleScript.lua)。

在[编写一个服务器模块](#编写一个服务器模块)和[编写一个客户端模块](#编写一个客户端模块)中，我们在Init函数里调用了InitListener(),而且在模块中定义了该方法。
``` lua
	function ButtonPrint:InitListeners()
		EventUtil.LinkConnects(localPlayer.C_Event, ButtonPrint, 'ButtonPrint', this)
	end
```
在框架中，_eventFoler参数的值在服务器端为`world.S_Event` , 在客户端的为`localPlayer.C_Event`

#### 事件绑定
对于不是编辑器内部自带的事件，我们会使用事件名+'Handler'进行绑定，但在绑定之前，应该先在Init()函数中先调用事件监听的函数。

在[编写一个客户端模块](#编写一个客户端模块)的基础上，在World->S_Event下新建一个`Custom Event`,命名为`BtnPrintEvent`

然后在S_Module下新建一个`ModuleScript`,命名为`BtnModule`，代码如下：
``` lua
	---这是接收玩家点击按钮信息的模块
	-- @module BtnModule
	local Btn, this = {}, nil
		
	--- 初始化
	function Btn:Init()
		print('[信息]BtnModule:初始化')
		this = self
		self:InitListeners()
		
	end
		
	function Btn:InitListeners()
		EventUtil.LinkConnects(world.S_Event, Btn, 'Btn', this)
	end

	function Btn:BtnPrintEventHandler()
		print('[服务器]BtnModule知道了你点击了按钮')
	end

	return Btn
```
在`ModuleRequireScript`和`GameMgrModule`中进行相应的操作（在前面的模块中讲过）

在C_Module下`ButtonPrintModule`的PrintButton函数中加入以下代码:
``` lua
	NetUtil.Fire_S('BtnPrintEvent')
``` 
运行编辑器并点击按钮后会得到以下输出:
``` lua
	[2020-04-27 01:10:08.253] [客户端]你点击了按钮 
	[2020-04-27 01:10:08.255] [信息] 服务器事件: BtnPrintEvent 
	[2020-04-27 01:10:08.270] [服务器]BtnModule知道了你点击了按钮 
```
对于编辑器内置的事件（可以查看[API文档](http://api.projectdavinci.com/)），我们仍然需要使用Connect方法绑定事件，如:
``` lua
	--- 初始化
	function ButtonPrint:Init()
		print('[信息]ButtonPrintModule:初始化')
		this = self
		self:InitListeners()
		
		--绑定按钮事件
		localPlayer.Local.ScreenGUI.BtnPrint.OnClick:Connect(PrintButton)
	end
```
中的按钮绑定事件：
``` lua
	localPlayer.Local.ScreenGUI.BtnPrint.OnClick:Connect(PrintButton)
```
这个代码可以在C_Module下的`ButtonPrintModule`中找到

至此，我们就进行了一次服务器端模块的绑定

## Plugin

本框架鼓励同学们自己开发插件，在World->Global->Plugin下自带了UI动效编辑的插件

### UI动效编辑

有关UI动效编辑的使用方法，可以查看World->Global->Plugin->FUNC_UIAnimation中的[ReadMe](https://github.com/lilith-avatar/avatar-ava/blob/master/Code/Luas/%5B'World'%5D%5B'Global'%5D%5B'Plugin'%5D%5B'FUNC_UIAnimation'%5D%5B'ReadMe'%5D.ModuleScript.lua)

## 参考手册

#### 若想快速查阅框架中自带的一些方法，可以查阅[参考手册](https://github.com/lilith-avatar/avatar-ava/wiki/Reference)

[hierarchy]: https://github.com/lilith-avatar/avatar-ava/wiki/Hierarchy
[lua_func_script]: https://github.com/lilith-avatar/avatar-ava/blob/master/code/['World']['Global']['LuaFunctionScript'].Script.lua
[lua_func_wiki]: https://wiki.lilithgames.com/x/tSkMAg

[default]: https://img.shields.io/static/v1?style=flat-square&label=编辑器&message=默认&color=blue
[out-of-date]: https://img.shields.io/static/v1?style=flat-square&label=ava&message=已作废&color=red
[entry]: https://img.shields.io/static/v1?style=flat-square&label=ava&message=入口&color=green