# Deformable Convolution v2

v1讲解：[Deformable ConvNet算法详解](https://blog.csdn.net/woduitaodong2698/article/details/88258327)

论文地址：[Deformable ConvNets v2: More Deformable, Better Results](https://arxiv.org/abs/1811.11168)

开源代码：[Deformable-Convolution-V2 Github](https://github.com/chengdazhi/Deformable-Convolution-V2-PyTorch)

## 背景
CNN本质上仅限于大型模型，对几何变换建模的能力主要来自于广泛的数据增强，庞大的模型容量以及一些简单的手工模型。缺失处理几何变化的内部机制。缺失处理几何变化的内部机制。
Deformable ConvNet有两个方面的改进：
1. 在conv5层添加了一个变形卷积，Deformable convolution模型；
2. 使用了position-sensitive RoI pooling，deformable RoI pooling模型。deformable RoI pooling是CNN中第一个端到端学习池化区域的模型
这两个模型的中心思想都是增强带有额外offset的模型的空间采样定位，同时学习目标任务的offset。
![Deformable convNets](https://img-blog.csdnimg.cn/20190309220609851.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dvZHVpdGFvZG9uZzI2OTg=,size_16,color_FFFFFF,t_70)