## 目录

> - [GameManager](#GameManager)
>    - [GameMgrModule](#GameMgrModule)
>       - [服务器模块初始化](#服务器模块初始化)
>       - [服务器模块Update函数](#服务器模块Update函数)
>    - [PlayerMgrModule](#PlayerMgrModule)
> - [启用Update](#启用Update)
>    - [ServerMain](#ServerMain)
>    - [PlayerMain](#PlayerMain)
> - [服务器模块](#服务器模块)
> - [客户端模块](#客户端模块)
> - [模块引用](#模块引用)
> - [事件监听](#事件监听)
>    - [服务器事件](#服务器事件)
>    - [客户端事件](#客户端事件)
> - [事件绑定](#事件绑定)
>    - [CustomEvent](#CustomEvent)
>    - [编辑器内置事件](#编辑器内置事件)
> - [事件触发](#事件触发)
>    - [服务器事件触发](#服务器事件触发)
>    - [客户端事件触发](#客户端事件触发)
> - [事件广播](#事件广播)
> - [读表操作](#读表操作)
>    - [添加表](#添加表)
>    - [预读表](#预读表)
>    - [调用表](#调用表)



## GameManager
游戏流程的控制模块

### GameMgrModule
服务器模块的控制模块

#### 服务器模块初始化

在GameMgrModule的Init()函数中加入服务器模块的初始化函数

```lua
YourServerModule:Init()
```

#### 服务器模块Update函数

在GameMgrModule的Update(dt)函数中加入服务器模块的Update函数

```lua
YourServerModule:Update(dt)
```

### PlayerMgrModule

客户端模块的控制模块，初始化及Update函数用法可参考[`GameMgrModule`](#GameMgrModule)

## 启用Update

框架没有默认执行`GameMgrModule`和`PlayerMgrModule`中的Update函数，需要进行手动添加

### ServerMain

打开World->S_Code->ServerMain ,加入如下代码：

```lua
invoke(
    function()
        GameMgr:StartUpdate()
    end
)
```

### PlayerMain

打开Archetype->Player->Local->C_Code->PlayerMain,加入如下代码：

```lua
invoke(
    function()
        PlayerMgr:StartUpdate()
    end
)
```


## 服务器模块

存放在Module->S_Module下的模块

## 客户端模块

存放在Module->C_Module下的模块

## 模块引用

打开World->Global->ModuleRequireScript

```lua
YourModule = require(_yourModuleFolder.YourModule)
```

## 事件监听

### 服务器事件

```lua
EventUtil.LinkConnects(world.S_Event, YouServerModule, 'YouServerModule', this)
```

### 客户端事件

```lua
EventUtil.LinkConnects(localPlayer.C_Event, YouClientModule, 'YouClientModule', this)
```

## 事件绑定

### CustomEvent

事件名+'Handler'

```lua
YourModule:YourCustomEventHandler()
```

### 编辑器内置事件

InitListener()中使用Connect绑定

## 事件触发

### 服务器端事件触发

```lua
NetUtil.Fire_S(_eventName, ...)
```

### 客户端事件触发

```lua
NetUtil.Fire_C(_eventName,_player, ...)
```

## 事件广播

框架内置了向客户端广播的函数

```lua
NetUtil.Broadcast(_eventName, ...)
```

## 读表操作

在World->Global->Module->S_Module中自带了一个`CsvConfigModule`,他是通过`CsvUtilModule`实现的

### 添加表

将`.csv`文件存放在World->Global->Csv目录下

### 预读表

在CsvConfig.PreLoad下添加对应表的信息，这个表会在模块初始化时预读。

### 调用表

    CsvConfig.YourTableName


