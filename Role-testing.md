

# Role 测试

## 测试场景

**准备：**

下载与安装 docker & docker-compose，按照 [edge-stack](https://github.com/emqx/edge-stack) 中的步骤完成 Neuron，Edge，Kuiper 和 TDengine 的安装。

### 基本功能测试

1. 打开管理控制台 http://localhost:9081，以 admin/public 登录
2. 确认以下 3 个节点已经被加入至节点列表中
   - Neuron
   - Edge
   - Kuiper 
3. 点击对应的节点，确认无需输入用户名与密码就可以打开相关的控制台链接
4. 点击 Neuron 节点，并执行以下操作：
   - 通过界面配置，完成数据采集点设置 (TODO: 余仕帆完成详细步骤)
5. TDengine 配置 - 此步骤是否需要？
   - 创建数据库和表格
6. 点击 Kuiper 节点，并执行以下操作：
   - 查看对应的流 `neuron` 已经被创建
   - 创建并执行规则
     - SQL： `SELECT * FROM neuron`
     - Sink 目标：TDengine - 此处使用在第五步中配置好的项目
7. 使用 Modbus 模拟工具，发送模拟数据

### Neuron 用户身份测试
1. 在 admin 用户下，
   - 创建一个名为 nadmin/public 的用户，设置其 role 为 `neuornadmin`
   - 创建一个名为 nuser/public 的用户，设置其 role 为 `neuornuser`
2. 以 nadmin/public 进行登录，通过该用户创建一个新的 neuron 节点 - 还是指向通过 docker-compose 启动的容器
   - 
