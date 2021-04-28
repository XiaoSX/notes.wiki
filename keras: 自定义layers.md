# 定义keras layers

## 什么是layers
- state
- compution

>tf.keras.layers.Layer 是keras中layer对象的基类, custom layer对象继承该类即可. layer对象包括它的state(即该layer的weights和bias, 是tf.Variable.将weidhts和bias定义为该类的属性的时候, 计算图会自动跟踪和更新这些变量的state)和计算图(call 函数, 输入输出都是tensor, 默认dtype为tf.float32)

```python
class Linear(keras.layers.Layer):
    # add_weight方法指定变量的name, shape, 初始化方法, 正则项, 是否trainable
    def __init__(self, units=32, input_dim=32):
        super(Linear, self).__init__()
        self.w = self.add_weight(
            shape=(input_dim, units), initializer="random_normal", trainable=True
        )
        self.b = self.add_weight(shape=(units,), initializer="zeros", trainable=True)

    def call(self, inputs):
        return tf.matmul(inputs, self.w) + self.b
```
## layers常用属性, 方法
```
常用属性:
  layers.name
  layers.weights
  layers.input; layers.output
  layers.losses; layers.metrics
常用方法:
  layers.get_weights # 返回list of array, 不包括变量名
  layers.set_weights
  layers.add_weight layers.add_loss; layers.add_metric  # 多用在自定义层的call方法中
```
## 构建layers, 添加损失和metrics
```python
class Linear(keras.layers.Layer):
    def __init__(self, ):
      # 定义参数
      # 其他已经定义layer的初始化
      pass

    def build(self, input_shape):
      # 延迟定义变量, 用于初始化的时候shape未知的变量
      # 在call之前, 自动调用
      pass

    def call(self, input_tensor, training=True, mask=False):
      # input_tensor->output_tensor
      # self.add_loss 添加损失
      # self.add_metric 添加metric
      # 两个特殊关键字参数, training用于训练和infer不同行为；mask一般用在rnn上
      pass

    def get_config(self, ):
      # 层的配置, 序列化对象的时候用到, 只有可以序列化的对象, 才可以记录到模型的拓扑结构中
      # 一般自定义的layer, 函数, 实现get_config以使对象可序列化
      pass

```
## 定义loss
keras 提供了两种loss函数定义, 函数句柄和类句柄, 其中函数句柄不支持自动约减, 返回的是batch个loss, 类句柄自动在batch上约减. 应用在fit函数上时无差别, 框架会自动约减.如下:    
- class handles: keras.losses.SparseCategoricalCrossentropy
- function handles: keras.losses.sparse_categorical_crossentropy


```python
# 实现接口的任意函数, 都可以传到compile中
def loss_fn(y_true, y_pred):
  # 可以返回batch上的loss, 也可返回约减的loss
  pass

# 可以在自定义的layer的call函数中, 调用add_loss添加
```

## 定义metrics
调用fit函数时会显示metrics, 也会记录在fit返回的history对象中.
调用model.evaluate也会返回metrics
```python
# 继承Metric对象, 可维护一些state, 方便跟踪train和infer不同情况, 灵活
class Metric()

# 实现接口
def metric_fn(y_true, y_pred):
  # 返回batch_size上的metrics 和 约减的metric都可以
  pass

# 调用add_metric方法
```

## 可序列化
> Keras Model 包含模型架构, 各层参数配置, 参数值, 优化方法, loss方法和metrics方法；如果要restore一个keras模型, 假设上诉要素都需要load回来, 那么custom 的layers和loss函数就需要序列化保存. 自定义layers的加载需要get_config和set_config, 如果没有实现, load的时候默认执行call再走一遍, 可能会存在平台相关的移植风险, 导致load不成功；自定义的函数,需要注册custom object.
## reference
- [base_layer](https://keras.io/api/layers/base_layer/#add_loss-method)
- [custom layers](https://keras.io/guides/making_new_layers_and_models_via_subclassing/)
- [metric](https://keras.io/api/metrics/)
- [loss](https://keras.io/api/losses/)
- [序列化](https://keras.io/guides/serialization_and_saving/#custom-objects)
