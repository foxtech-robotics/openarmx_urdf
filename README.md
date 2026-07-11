## Package Introduction

`openarmx_urdf` is the OpenArmX robot model package. It provides URDF, Xacro, mesh, and configuration files for model display, structure reference, and web-based robot visualization.

The main robot model is:

```text
urdf/robot/openarmx_robot.urdf
```

The corresponding Xacro source is:

```text
urdf/robot/v10.urdf.xacro
```

## Contents

- `urdf`: URDF and Xacro model files
- `meshes`: visual and collision mesh files
- `config`: kinematics, inertial, and joint configuration files used by Xacro

## Usage

For web visualization, upload or open the main URDF file:

```text
urdf/robot/openarmx_robot.urdf
```

Make sure the related mesh folders remain in the same package directory structure so mesh references can be resolved correctly.

## Placement Notice

This package is intended only for model display and structure reference. It is not a ROS 2 workspace source package.

Recommended location:

```text
/home/openarmx/openarmx_ws/openarmx_urdf
```

Do not place this display package into a ROS 2 workspace `src` directory as a replacement for the real `openarmx_description` package used by robot bringup and development.

## License

This work is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0).

Copyright (c) 2026 Chengdu Changshu Robot Co., Ltd.

For details, please refer to the [LICENSE](LICENSE) file or visit: http://creativecommons.org/licenses/by-nc-sa/4.0/

## Author

- Company: Chengdu Changshu Robot Co., Ltd.
- Website: https://openarmx.com/

## Acknowledgments

This package is part of the OpenArmX robot platform ecosystem and is intended for OpenArmX robot model display and reference.

---

## Contact Us

### Chengdu Changshu Robotics Co., Ltd.

| Contact | Information |
|---------|------------|
| Email | openarmrobot@gmail.com |
| Phone/WeChat | +86-17746530375 |
| Website | <https://openarmx.com/> |
| Address | Huacheng Machinery Factory, No. 11 Xinye 8th Street, West Area, Tianjin Economic-Technological Development Area |
| Contact Person | Mr. Wang |
