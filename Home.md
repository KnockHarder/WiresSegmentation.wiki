**最新的版本的使用方式**
* Enhancement Panel
  * 参数pixel用于控制增强时的基准值的确定，当pixel值越接近交错区域铁丝的像素个数时，增强效果越好
  * bright和dark用于确定图像中铁丝呈亮色还是暗色
* Segmentation Panel
  * 点击SelectArea后，可以通过鼠标对选择铁丝网区域，可以裁掉远处背景，加速后继的处理
  * spacing是算法在确定参考点时，两点的最短距离。参考点的位置，可以在完成处理后选择DisplayImage中的下拉框中的points查看
  * bar在这里是阻拦的意思，当最小路径算法搜索到参考点时，会阻拦参考点附近距离"bar"以内的点，终止以这些点起始的搜索
* Display Image
  * Select下拉框用于选择想要查看的图像
  * label
    * label为0是，显示分离结果，不同的金属丝路径对应不同的标号，并以不同颜色标志
    * label大于0时，标号为label值的路径会被增强显示（加粗，红色）
    * 在画路径时，由于先后顺序，若出现路径重合，后画的路径会覆盖原有路径，因此可能出现断裂（此为分离结果差，因此不予调节）
* Note
  * 显示当前状态和错误信息

**代码组织及思路**
* 该仓库除master外有三个分支：tryMaskForCluster、tryLocalGrowing、tryMarkMethod
* 其中maskForCluster和localGrowing都是基于方向性检测，markMethod则是基于方向性增强后使用路径搜索
* 方向性检测
  * cluster算法是将方向性和距离接近的点进行聚类