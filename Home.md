Welcome to the POWindows wiki!
项目名称
基于python和openCV的给图形界面增加易用的滑动条功能

项目描述

- 目标：python创建滑动条，把滑动条绑定到opencv窗口

- 主要函数：cv2.getTrackbarPos();cv2.creatTrackbar()

- 示例：我们创建一个窗口和一个滑动条，通过滑动条来改变窗口的颜色。先介绍一下cv2.creatTrackbar()函数，函数的第一个参数时滑动条的名字，第二个参数时滑动条被放置的窗口的名字，第三个参数是滑动条默认值，第四个参数时滑动条的最大值，第五个参数时回调函数，每次滑动都会调用回调函数。第二个函数cv2.getTrackbarPos()，共有2个参数，第一个参数是滑动条名字，第二个时所在窗口偶，返回值是滑动条位置
