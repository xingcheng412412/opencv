# OpenCV 入门代码示例

本项目包含使用 C++ 和 OpenCV 实现的各类计算机视觉基础功能示例，适合 OpenCV 初学者学习参考。

## 目录结构

| 模块 | 说明 |
|------|------|
| [基础函数](基础函数/main.cpp) | 图像读取、灰度化、高斯模糊、Canny 边缘检测、膨胀与腐蚀 |
| [绘制形状和文字](绘制形状和文字/main.cpp) | 在空白图像上绘制圆形、矩形、直线及文字 |
| [调整和剪裁](调整和剪裁/main.cpp) | 图像缩放（resize）与 ROI 区域裁剪 |
| [颜色检测](颜色检测/main.cpp) | HSV 颜色空间颜色提取，配合 Trackbar 实时调节阈值 |
| [形状检测](形状检测/main.cpp) | 轮廓检测，识别三角形、正方形、矩形和圆形 |
| [透视变换](透视变换/main.cpp) | 四点透视变换，将斜视图矫正为正视图 |
| [人脸识别](人脸识别/mian.cpp) | 使用 Haar 级联分类器实时检测摄像头中的人脸 |
| [车牌检测](车牌检测/main.cpp) | 基于 HSV 颜色空间和形态学操作提取并定位车牌区域 |
| [扣除苹果](扣除苹果/main.cpp) | 利用红色 HSV 范围掩膜提取图像中的苹果区域 |
| [视频](视频/main.cpp) | 使用 VideoCapture 读取并播放本地视频文件 |
| [读摄像头](读摄像头/main.cpp) | 实时读取摄像头画面并显示 |
| [实验](实验/mian.cpp) | 人脸识别的摄像头实验版本 |

## 环境依赖

- OpenCV 4.x（需安装 `opencv2/imgcodecs`、`opencv2/highgui`、`opencv2/imgproc`、`opencv2/objdetect`）
- CMake 3.x
- C++11 或以上

## 模块说明

### 基础函数
演示 OpenCV 最核心的图像处理流程：
- `cvtColor` — 灰度化
- `GaussianBlur` — 高斯模糊降噪
- `Canny` — 边缘检测
- `dilate` / `erode` — 膨胀与腐蚀

### 绘制形状和文字
在 512×512 的白色空白图像上：
- `circle` — 绘制圆形
- `rectangle` — 绘制矩形
- `line` — 绘制直线
- `putText` — 添加文字

### 调整和剪裁
- `resize` — 按比例缩放图像（示例缩小至 50%）
- `Rect` + ROI 索引 — 裁剪指定区域

### 颜色检测
将图像转换到 HSV 空间，通过 `inRange` 提取特定颜色区域，并提供 Trackbar 界面实时调节 H/S/V 的上下阈值。

### 形状检测
图像预处理（灰度 → 模糊 → Canny → 膨胀）后使用 `findContours` 找到轮廓，再通过 `approxPolyDP` 近似多边形，根据顶点数和宽高比判断形状类型。

### 透视变换
指定图像中四个源点和目标点，调用 `getPerspectiveTransform` + `warpPerspective` 实现平面矫正。

### 人脸识别
使用 `CascadeClassifier` 加载 `haarcascade_frontalface_default.xml`，对摄像头每一帧调用 `detectMultiScale` 检测人脸并用矩形框标注。

### 车牌检测
基于 HSV 颜色筛选（黄、绿、蓝牌）结合自适应阈值和形态学操作（黑帽、闭运算、开运算）定位并提取车牌区域，最终保存多个中间结果图片。

### 扣除苹果
通过两段红色 HSV 范围（0-10 和 170-179）生成掩膜，配合形态学开闭运算去除噪声，最后用 `bitwise_and` 保留苹果区域。

## 编译方式

各模块均使用 CMake 构建，以 `基础函数` 为例：

```bash
cd 基础函数
mkdir build && cd build
cmake ..
make
./your_executable
```

## 注意

各源文件中的图片/视频路径为原始开发环境的绝对路径，运行前请修改为本机对应路径。
