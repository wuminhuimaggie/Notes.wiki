http://blog.csdn.net/u014380165/article/details/71667916
论文：Enhancement of SSD by concatenating feature maps for object detection 
论文链接：https://arxiv.org/abs/1705.09587

传统的SSD通过利用不同层特征做object detection，使其对scale variation有较好的鲁棒性，同时兼顾了准确率和速度，但是传统的SSD有两个小问题： 
1、因为在SSD中，不同层的feature map都是独立作为分类网络的输入，因此容易出现相同物体被不同大小的框同时检测出来。 
2、对小尺寸物体的检测效果比较差（大多数object detection算法都有这个问题）。

一方面利用分类网络增加不同层之间的feature map联系，减少重复框的出现；另一方面增加feature pyramid中feature map的个数，使其可以检测更多的小尺寸物体。