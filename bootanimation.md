# 关于 android 开机画面定制

在 android 中主要是通过 system/bin/bootanimation 来显示开机或关机画面的，其主要代码存放在

    frameworks/base/cmds/bootanimation/bootanimation_main.cpp

文件中主要是获取 system/media/bootanimation.zip 文件里面的 dest.txt 文件的配置项，然后解析出相应的图片，通过 gl 的画板将图片以 dest.txt 文件中定义的帧率来刷新界面。

## dest.txt 格式说明

    width height fps
    bgColor
    type count pause path

常见的如下：

    800 480 5
    p 0 0 folder1

其主要说明下：

    1) 单行以 \n 为结束位，只能识别上述三种类型数据格式

    2) 如果 type 为 'c', 则表示直到动画播放完毕才结束动画

该部分的解析说明相关代码为 frameworks/base/cmds/bootanimation/BootAnimation.cpp 文件中的 BootAnimation:movie() 函数进行的：

    Animation animation;
    int bgColor = 0x00; //init background color black

    // Parse the description file
    for (;;) {
        const char* endl = strstr(s, "\n");
        if (!endl) break;
        String8 line(s, endl - s);
        const char* l = line.string();
        int fps, width, height, count, pause;
        char path[256];
        char pathType;
		XLOGD("[BootAnimation %s %d]l=%s",__FUNCTION__,__LINE__,l);
		
        if (sscanf(l, "%d %d %d", &width, &height, &fps) == 3) {
            XLOGD("> w=%d, h=%d, fps=%d", width, height, fps); // add log
            animation.width = width;
            animation.height = height;
            animation.fps = fps;
        } else if (sscanf(l, "%x", &bgColor) == 1) {
            XLOGD("> bgColor=%d", bgColor); 
        } else if (sscanf(l, " %c %d %d %s", &pathType, &count, &pause, path) == 4) {
            XLOGD("> type=%c, count=%d, pause=%d, path=%s", pathType, count, pause, path); // add log
            Animation::Part part;
            part.playUntilComplete = pathType == 'c';
            part.count = count;
            part.pause = pause;
            part.path = path;
            animation.parts.add(part);
        }

        s = ++endl;
    }

从上述内容来看该解析方式没有使用背景可定制的方式。

## bootanimation.zip 制作
使用 windows 系统的 winrar 文件压缩工具就可以，然后需要注意的是采用  **存储**  模式来进行压缩 zip 格式文件，否则不能使用哦。

在 ubuntu 下可以只用使用 

    zip bootanimation.zip folder1/ desc.txt

这种方式来打 bootanimation.zip 开机动画包即可。