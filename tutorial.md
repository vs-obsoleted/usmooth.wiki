
# 快速上手

## Unity Editor 设置

0. __在开始之前，需要确保已导入 GooldOldSockets 这个包，usmooth 依赖这个包在普通的 Unity 账号下正常工作__  
    ![gos](images/gos.png?raw=true)  

1. __把 usmooth_for_unity 目录复制到游戏工程的 Assets 目录下__  
    ![tut0](images/usmooth_tutor_00.png?raw=true)  
      
2. __把 UsMain.cs 挂到一个 game object 上__  
    ![tut1](images/usmooth_tutor_01.png?raw=true)  
      
3. __运行游戏，如有监听端口的 Log 打印出来，即说明 usmooth 已成功运行__  
    ![tut2](images/usmooth_tutor_02.png?raw=true)  

## usmooth 客户端设置

1. __运行 usmooth.app.exe__   
    ![tut3](images/usmooth_tutor_03.png?raw=true)  
      
2. __填入目标机器的 ip (本机的话无需修改)，点击 Connect 连接到目标游戏__  
    ![tut4](images/usmooth_tutor_04.png?raw=true)  
      
3. __成功连上后点击 Realtime 栏，就可以看到当前的实时数据了。__  
    ![tut5](images/usmooth_tutor_05.png?raw=true)  
      

## 功能展示

1. __双击任一 Mesh / Material / Texture，可看到相关的引用和被引用关系 (浅绿色)__   
    ![tut6](images/usmooth_tutor_06.png?raw=true)  

2. __选中 Mesh 后使用 “定位物件” 可在编辑器的场景视图内定位并查看当前选中的物件__   
    ![tut7](images/usmooth_tutor_07.png?raw=true)  

3. __当在编辑器的场景视图内选中物件时，usmooth 内所有对应的依赖项都会浅蓝色高亮显示__ (这个功能目前需要开启 Tools/usmooth 菜单下的 usmooth 窗口才能正常使用，哪位同学能告诉我如何在不打开窗口的情况下响应 selection change 事件就可以不需要这个窗口了)
    ![tut8](images/usmooth_tutor_08.png?raw=true)  

4. __所有列表中的信息都是可排序的，在 Texture 一栏可查到每张贴图的实际内存开销__
    ![tut9](images/usmooth_tutor_09.png?raw=true)


## 更多信息

- [这里](https://github.com/SeaSunOpenSource/usmooth) 是项目的初始页面，可以看到设计目标和功能列表。  
- [这里](https://github.com/SeaSunOpenSource/usmooth/blob/master/release_notes.md) 是已经发布版本的 Release Notes。  
- [这里](https://github.com/SeaSunOpenSource/usmooth/milestones/0.2) 是后续 (v0.2) 的开发计划。  

