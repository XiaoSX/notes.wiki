## 输入输出
- image: 416 * 416
- output
  * grid_1 ==(13 * 13 * 3 * (5 + nb_class))==
  * grid_2 ==(26 * 26 * 3 * (5 + nb_class))==
  * grid_3 ==(52 * 52 * 3 * (5 + nb_class))==
> grid_1 输出的是分辨率小, 目标对象很大的objects； 相对应 grid_3 输出是分辨率大, 目标对象小的objects；
> grid_1为例, 有13 * 13 cells, 每个cell中有3个不同大小的anchor, 每个anchor可对应一个候选的object；
> anchor中, 预测box的对应信息$t_x, t_y, t_w, t_h,score_{objectness}, p_{class_1}, p_{class_2}$, 详细参考预测部分

## 架构
- YOLOV3
  - Darknet-53: ==yolov3的backbone, 总共有53层卷积操作, 代码中会加上BN层,Leaky_Relu层, padding层==
    * resBlock: ==5个resBlock操作, 5次下采样, 每次下采样, 分辨率会降低1倍, 最终分辨率降低为原图的1/32倍==
      * Conv2d_BN_Leaky_noBias
  - predict_out: ==主要结构是1\*1, 3*3卷积操作, 两次上采样, 最后形成3个不同尺度的grid输出==

![](CNN:-YOLOv3.assets/f87c2083.png)

```mermaid
graph TB

        subgraph Conv2d_BN_Leaky_noBias
        a1(Conv2d<br/>use_bias=False) --> a2(BatchNormalization)
        a2 --> a3(LeakyReLu)
        end




        subgraph resBlock
        b0
        b1
        subgraph resBlock_inner ["#nbsp;"]
        b2
        b3
        b4
        end
        b5

        b0(Conv2d_BN_Leaky_noBias<br/>Padding<br/>下采样<br/>filters kernal=3*3 stride=2) --> b1
        b1(X) --> b2(Conv2d_BN_Leaky_noBias<br/>filters//2 kernal=1*1)
        b2 --> b3(Conv2d_BN_Leaky_noBias<br/>filters kernal=3*3)
        b3 --> b4(Add)
        b1 --> b4
        b4 --> b5(output)
        b5 -.-> |loop n times|b1
        end



        subgraph Darknet
        c1(Conv2d_BN_Leaky_noBias<br/> filters=32, kernal=3*3<br/>Layer  0=>3) --> c2(resBlock_1<br/> filters=64, n_times=1<br/>Layer  4=>14)
        c2 --> c3(resBlock_2<br/> filters=128, n_times=2<br/>Layer  15=>32)
        c3 --> c4(resBlock_3<br/> filters=256, n_times=8<br/>Layer  33=>92)
        c4 --> c5(resBlock_4<br/> filters=512, n_times=8<br/>Layer 93=>152)
        c5 --> c6(resBlock_5<br/> filters=1024, n_times=4<br/>Layer  153=>184)
        c6 --> output
        end

```

```mermaid

graph TD


subgraph predict_out

subgraph last_layers

subgraph Conv2d_BN_Leaky_noBias_结构


bb1(X) --> bb2(filters kernal=1*1)
bb2 --> bb3(filters*2 kernal=3*3)
bb3 --> bb4(filters kernal=1*1)
bb4 --> bb5(filters *2 kernal=3*3)
bb5 --> bb6(filters kernal=1*1)
bb6 --> bb9(filter//2 kernal=1*1)
bb6 --> bb7(filters*2 kernal=3*3)
end
bb9 --> bb10(UpSampling2D<br/>上采样)


end
bb10 --> b11(Add)

b11 --> output

end

subgraph input ["#nbsp;"]
input_from_Darknet --> b11
end

subgraph predict_grid_output
bb7 --> bb8(Conv2d<br/> filters = output_dim, kernal=1*1<br/>grid_ output)
end

subgraph YOLOV3
dd0[image<br/>416*416] --> d0
d0(Darknet) --> |output|d1
d1(predict_out<br/>filters=512) --> |output<br/>上采样|d2(predict_out<br/>filters=256)

d0 --> |Darknet.resBlock_4|d2
d2 --> |output<br/>上采样|d3(predict_out<br/>filters=128)
d0 --> |Darknet.resBlock_3|d3
end

subgraph gridout ["#nbsp;"]
a1(predict_grid_output<br/>grid_1<br/> 13 * 13<br/>)
a2(predict_grid_output<br/>grid_2<br/> 26 * 26)
a3(predict_grid_output<br/>grid_3<br/> 52 * 52)
end
d1 --> a1
d2 --> a2
d3 --> a3
```

对象检测算法中, YOLO是one-stage算法, 即同时预测**bbox的位置信息**和对**bbox里的object分类**.
## 预测
模型输出: $output=[t_x, t_y, t_w, t_h,score_{objectness}, p_{class_1}, p_{class_2}, ...., p_{class_n}]$    
### 1. bbox的坐标和objectness_score
$$x_{center}=\sigma(t_x) + c_x\tag{1}$$  $$y_{center}=\sigma(t_y) + c_y\tag{2}$$ $$w_{object}=w_{anchor} * e^{t_w}\tag{3}$$  $$h_{object}=h_{anchor} * e^{t_h}\tag{4}$$
> 公式(1)(2)的中心点坐标是相对于grid的, 不是原image；
> 公式(3)(4)中anchor的width和height被称为bbox的先验；
> 所以yolo直接预测的是bbox的中心点坐标$[-\infty, +\infty]$, 然后sigmoid函数压缩到(0, 1), 表示相对grid中cell左上角的偏移, 公式(1)中$c_x, c_y$代表grid中, cell的坐标；对于宽和高, yolo直接预测的是bbox相对于anchor的对应边的比值然后在取对数, ==印象中yolo9000论文里提到这么做是为了好训练?==

>论文中提到yolo预测objectness_score是通过逻辑回归(==是sigmoid, 把值压缩到了[0, 1]?==)


### 2. 类别预测
  - softmax函数
### 3. 多scale预测
  - 类似FPN网络, 指抽取feature在不同的下采样level上, ==分辨率高的feature, 语义信息丰富, 粒度细；分辨率低的feature, 语义信息少, 粒度粗?==
  - 多scale抽特征, 在很多论文中都用了, yolo, fpn, maskrcnn, unet++
### 4. 特征抽取
  - Darknet-53: Darknet是resnet与其他的混合版. 作者对比了Darknet-53 和resnet-101, resnet-152, 结论是Darknet-53 和resnet-152有similar performance, 而且Darknet-53比resnet-152快了2倍, 原因是resnet层数太多了, 不efficient

## 损失
四部分损失: **$[loss_{xy} + loss_{wh} + loss_{objectness} + loss_{class}]$**


>计算损失的时候, grid predict的每一个cell中都会有一个预测box, 会为每一个预测bbox匹配最优的groud_truth(iou最大), 如果bbox中实际没有groud_truth, 就不会产生坐标, 宽高, 类别损失, 但可能会有objectness损失(如果预测box与真实box覆盖面积超过阈值的时候, 该cell中的预测box会有objectness损失).

1. $loss_{xy}$ 坐标损失:
$$\sum_{object}{(c_{pred} - c_{true}) * scale}\tag{5}$$
>$c_{pred}$ 表示object在grid上的中心点坐标, scale是比例因子, object面积越大, scale越小
2.  $loss_{wh}$ 宽高损失:

$$\sum_{objcet}{(t_{pred} - t_{true}) * scale}\tag{6}$$
>$t_{pred}$ 表示$t_w, t_h$即模型直接预测的值, scale同上
>==只有有object的grid有$loss_{xy}$, $loss_{wh}$==

3. $loss_{objectness}$ 是否包含对象损失 :
$$ \sum_{object}{(conf_{pred}-conf_{true}) * scale_{obj}} + \sum_{noobj}{(iou > 0.5) * scale_{noobj}}\tag{7}$$
> $iou > 0.5$ 如上所述, 每一个预测的bbox与某个true_box覆盖率超过0.5, 虽然实际中该bbox中没有对象, 也产生损失；scale是比例因子.

4. $loss_{class}$ 类别损失 :
$$loss_{class} = \sum_{object}{softmax\_cross\_entropy}\tag{8}$$
>==只有有object的grid有$loss_{class}$==
## 评估

有objectness, 且classification正确的    
recall_50 = iou>0.5; recall_75 = iou>0.75

## anchor的作用
==anchor 其实没什么作用?==, 因为模型学习的是相对anchor width和height的比值； 模型认为细粒度的grid, 可以有比较多的objects存在, 粗粒度的grid, 相对允许的objects个数少一些；
## 实际训练标注样本
- 训练中添加没有object的图片, 应该是没用的, 因为不会产生loss


## references
[Keras代码](https://github.com/experiencor/keras-yolo3)
