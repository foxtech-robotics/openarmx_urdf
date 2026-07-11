## 包简介

`openarmx_urdf` 是 OpenArmX 机器人模型包，主要用于存放 URDF、Xacro、网格模型和配置文件，方便进行模型展示、结构参考和网页端机器人可视化。

主模型文件为：

```text
urdf/robot/openarmx_robot.urdf
```

对应的 Xacro 源文件为：

```text
urdf/robot/v10.urdf.xacro
```

## 内容说明

- `urdf`：URDF 和 Xacro 模型文件
- `meshes`：可视化和碰撞网格文件
- `config`：Xacro 使用的运动学、惯量和关节配置文件

## 使用方式

用于网页展示时，优先使用主 URDF 文件：

```text
urdf/robot/openarmx_robot.urdf
```

使用时请保持相关 mesh 文件夹的目录结构不变，以便 URDF 中的模型资源能够被正确加载。

## 放置位置说明

本包仅用于模型展示和结构参考，不是 ROS 2 工作空间源码包。

推荐放置位置：

```text
/home/openarmx/openarmx_ws/openarmx_urdf
```

不要将本展示包放入 ROS 2 工作空间的 `src` 目录中替代真实的 `openarmx_description` 包。真实包用于整机启动和开发调试，本展示包只用于模型查看。

## 许可证

本作品采用知识共享 署名-非商业性使用-相同方式共享 4.0 国际许可协议 (CC BY-NC-SA 4.0) 进行许可。

版权所有 (c) 2026 成都长数机器人有限公司 (Chengdu Changshu Robot Co., Ltd.)

详情请参阅 [LICENSE](LICENSE) 文件或访问：http://creativecommons.org/licenses/by-nc-sa/4.0/

## 作者

- 公司: Chengdu Changshu Robot Co., Ltd. (成都长数机器人有限公司)
- 网站: https://openarmx.com/

## 致谢

本包是 OpenArmX 机器人平台生态系统的一部分，主要用于 OpenArmX 机器人模型展示和结构参考。

---

## 联系我们

### 成都长数机器人有限公司

| 联系方式 | 信息 |
|---------|------|
| 邮箱 | openarmrobot@gmail.com |
| 电话/微信 | +86-17746530375 |
| 官网 | <https://openarmx.com/> |
| 地址 | 天津经济技术开发区西区新业八街11号华诚机械厂 |
| 联系人 | 王先生 |
