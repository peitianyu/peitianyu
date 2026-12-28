<div align="center">

# Hi there 👋 I'm Pei Tianyu

**SLAM 算法工程师 · C/C++ 底层玩家 · 喜欢把轮子从零造一遍**

*SLAM algorithm engineer · C/C++ low-level tinkerer · rebuilding wheel from scratch*

[![Email](https://img.shields.io/badge/1216582461%40qq.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:1216582461@qq.com)
![WeChat](https://img.shields.io/badge/WeChat-pty21821-07C160?style=flat&logo=wechat&logoColor=white)
[![Website](https://img.shields.io/badge/Blog-peitianyu.github.io-0f9d58?style=flat&logo=hexo&logoColor=white)](https://peitianyu.github.io/blog/)
![Visitors](https://profile-counter.glitch.me/peitianyu/count.svg)

</div>

---

## 👨‍💻 关于我 / About

- 🧭 坐标苏州，扫地机器人公司 SLAM 算法工程师 / SLAM algorithm engineer at a sweeper robot company, Suzhou.
- 🔨 喜欢把东西从零写一遍：激光 & 视觉 SLAM、因子图优化、编译器、嵌入式固件、终端 UI。
- 🪶 尽量少依赖：不少项目是**单头文件或纯 C** 实现，拉下来就能跑。
- 🤝 欢迎交流合作：[1216582461@qq.com](mailto:1216582461@qq.com) · 微信 `pty21821`

## 🔥 精选 / Featured

| 项目 | 一句话 |
| --- | --- |
| [**NotaCode**](https://github.com/peitianyu/NotaCode) | 轻量如记事本、顺手如 IDE 的原生 Win32 代码编辑器（几十 MB 内存，自带 AI Agent / 终端 / Git 图谱） |
| [**lite_slam**](https://github.com/peitianyu/lite_slam) ![stars](https://img.shields.io/github/stars/peitianyu/lite_slam?style=flat&label=%E2%98%85) | 2D 激光 SLAM 从零实现，Eigen + OpenCV，代码短到能一口气读完 |
| [**VGICP_SLAM**](https://github.com/peitianyu/VGICP_SLAM) | 纯 LiDAR 的 VGICP SLAM：体素分布地图 + 回环 + 位姿图优化，KITTI seq00 可复现 |
| [**factor_graph**](https://github.com/peitianyu/factor_graph) ![stars](https://img.shields.io/github/stars/peitianyu/factor_graph?style=flat&label=%E2%98%85) | 轻量 C++ 因子图优化库，模板化的 variable / factor，方便自己造因子 |
| [**TODO**](https://github.com/peitianyu/TODO) | Todo+ 便签：单文件 exe、无账号无云，数据就是一堆 Markdown 文件 |
| [**mini-3dgs-px**](https://github.com/peitianyu/mini-3dgs-px) | ~1000 行纯 C 的像素风 3DGS：SDF 雕刻 → 高斯 splat → EWA 渲染 → 索引色 PNG，零依赖 tcc 编译 |

## 📚 全部项目 / All Repositories

> 44 个公开项目，按 **SLAM · 工具框架 · 嵌入式 · GUI · 笔记** 分类。点标题跳转 👇

| 分类 | 关键词 | 数量 |
| --- | --- | :--: |
| [🧭 SLAM](#-slam) | 激光 / 视觉 SLAM · 传感器融合 · 优化 · 规划 | 11 |
| [🧰 工具框架](#-工具框架--tools--frameworks) | 编辑器 · 测试平台 · 日志 · 编译器 · 行为树 | 15 |
| [🔌 嵌入式](#-嵌入式--embedded) | C51 / C251 / 8051 工具链 · STC 固件 | 6 |
| [🖼️ GUI](#-gui) | 2D 绘图 · 3DGS 渲染 · 终端 UI · TUI 浏览器 · 原理图工具 | 7 |
| [📝 笔记](#-笔记--notes) | 学习笔记 · 论文合集 · 博客 | 5 |

### 🧭 SLAM

| 项目 | 语言 | ⭐ | 简介 |
| --- | :--: | :--: | --- |
| [my_own_vins](https://github.com/peitianyu/my_own_vins) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/my_own_vins?style=flat&label=%E2%98%85) | 从零重构 VINS-Fusion 的视觉惯性里程计：纯 Eigen 的 core（零 ROS / OpenCV）+ 手写 LM 优化器 + 滑窗因子图与边缘化 |
| [soft2](https://github.com/peitianyu/soft2) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/soft2?style=flat&label=%E2%98%85) | SOFT2 双目视觉里程计从零实现：纯 Eigen 核心（零 ROS / OpenCV）+ MHPC 透视矫正匹配 + 迭代本质矩阵 + 尺度/右目外参联合估计 + 地面平面 + 极线 BA，附 imgui 可视化 Lab |
| [lite_slam](https://github.com/peitianyu/lite_slam) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/lite_slam?style=flat&label=%E2%98%85) | 从零实现的 2D 激光 SLAM，只依赖 Eigen（OpenCV 仅用于显示） |
| [VGICP_SLAM](https://github.com/peitianyu/VGICP_SLAM) | C | ![s](https://img.shields.io/github/stars/peitianyu/VGICP_SLAM?style=flat&label=%E2%98%85) | 纯 LiDAR VGICP SLAM：稠密体素地图 + 回环验证 + 6x6 块稀疏 Cholesky 位姿图 |
| [tt_3d_slam](https://github.com/peitianyu/tt_3d_slam) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/tt_3d_slam?style=flat&label=%E2%98%85) | 自研 3D 激光 SLAM 框架（PCL + Eigen + OpenCV） |
| [my_own_vo](https://github.com/peitianyu/my_own_vo) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/my_own_vo?style=flat&label=%E2%98%85) | 双目视觉里程计 + 自研因子图优化 |
| [factor_graph](https://github.com/peitianyu/factor_graph) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/factor_graph?style=flat&label=%E2%98%85) | 因子图优化库：开放的 variable / factor 接口，附 4 种示例 |
| [imu_gps_fuse_test](https://github.com/peitianyu/imu_gps_fuse_test) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/imu_gps_fuse_test?style=flat&label=%E2%98%85) | IMU 与 GPS 融合定位的最小实验 |
| [slide_window_test](https://github.com/peitianyu/slide_window_test) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/slide_window_test?style=flat&label=%E2%98%85) | 多传感器融合里滑动窗口流程的极简实现 |
| [octree](https://github.com/peitianyu/octree) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/octree?style=flat&label=%E2%98%85) | 四叉树 / 八叉树，支持自定义数据类型与可视化回调 |
| [path_planning](https://github.com/peitianyu/path_planning) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/path_planning?style=flat&label=%E2%98%85) | 路径规划练习：邻接表、栅格地图、避障 |

### 🧰 工具框架 / Tools & Frameworks

| 项目 | 语言 | ⭐ | 简介 |
| --- | :--: | :--: | --- |
| [NotaCode](https://github.com/peitianyu/NotaCode) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/NotaCode?style=flat&label=%E2%98%85) | 轻量原生 Win32 代码编辑器，内置 AI Agent、终端、Git 图谱、文件树（基于 Notepad4） |
| [TODO](https://github.com/peitianyu/TODO) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/TODO?style=flat&label=%E2%98%85) | Todo+ 便签：卡片墙 + 桌面贴纸 + 托盘常驻，数据就是 Markdown 文件 |
| [mini_test_c](https://github.com/peitianyu/mini_test_c) | C | ![s](https://img.shields.io/github/stars/peitianyu/mini_test_c?style=flat&label=%E2%98%85) | 单头文件 C 单元测试框架，靠链接器 section 自动收集用例 |
| [test_example](https://github.com/peitianyu/test_example) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/test_example?style=flat&label=%E2%98%85) | C++ 测试模板：断言、backtrace、日志一把梭 |
| [new_test_platform](https://github.com/peitianyu/new_test_platform) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/new_test_platform?style=flat&label=%E2%98%85) | 模块化测试平台，数据处理 / 配置 / 绘图 / 计时 |
| [c_tests](https://github.com/peitianyu/c_tests) | C | ![s](https://img.shields.io/github/stars/peitianyu/c_tests?style=flat&label=%E2%98%85) | C 语言测试模板 |
| [mini_log](https://github.com/peitianyu/mini_log) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/mini_log?style=flat&label=%E2%98%85) | 轻量日志库：缓存、分文件、文件数上限可配 |
| [yaml_parser](https://github.com/peitianyu/yaml_parser) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/yaml_parser?style=flat&label=%E2%98%85) | 轻量 C++ YAML 读写解析器 |
| [bt_tree](https://github.com/peitianyu/bt_tree) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/bt_tree?style=flat&label=%E2%98%85) | 行为树模板实现，方便看清底层原理 |
| [tt_bt](https://github.com/peitianyu/tt_bt) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/tt_bt?style=flat&label=%E2%98%85) | 行为树脚本语言，单头文件实现 |
| [slam_platform](https://github.com/peitianyu/slam_platform) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/slam_platform?style=flat&label=%E2%98%85) | 类 ROS 的多进程发布订阅（共享内存） |
| [matrix_c](https://github.com/peitianyu/matrix_c) | C | ![s](https://img.shields.io/github/stars/peitianyu/matrix_c?style=flat&label=%E2%98%85) | 纯 C 矩阵库，为嵌入式场景准备 |
| [tcc_posix](https://github.com/peitianyu/tcc_posix) | C | ![s](https://img.shields.io/github/stars/peitianyu/tcc_posix?style=flat&label=%E2%98%85) | 纯 POSIX 双平台编译链（TCC + musl + midipix）：一份源码出 Windows exe 与 Linux 静态 ELF |
| [tinycc](https://github.com/peitianyu/tinycc) | C | ![s](https://img.shields.io/github/stars/peitianyu/tinycc?style=flat&label=%E2%98%85) | Tiny C Compiler 中文注释 / 改造版 |
| [ws_blog](https://github.com/peitianyu/ws_blog) | JavaScript | ![s](https://img.shields.io/github/stars/peitianyu/ws_blog?style=flat&label=%E2%98%85) | C → WebAssembly 的最小浏览器调用示例 |

### 🔌 嵌入式 / Embedded

| 项目 | 语言 | ⭐ | 简介 |
| --- | :--: | :--: | --- |
| [c51cc](https://github.com/peitianyu/c51cc) | C | ![s](https://img.shields.io/github/stars/peitianyu/c51cc?style=flat&label=%E2%98%85) | 自研 C51 编译器，含 C251 指令模拟与 SSA 中间表示 |
| [c51_compiloer](https://github.com/peitianyu/c51_compiloer) | C | ![s](https://img.shields.io/github/stars/peitianyu/c51_compiloer?style=flat&label=%E2%98%85) | ttcc：C11 → Keil C51 源到源翻译器，可自动生成 8051 HEX |
| [tt8051](https://github.com/peitianyu/tt8051) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/tt8051?style=flat&label=%E2%98%85) | 8051 汇编 → HEX 工具 |
| [sdcc_stc_example](https://github.com/peitianyu/sdcc_stc_example) | C | ![s](https://img.shields.io/github/stars/peitianyu/sdcc_stc_example?style=flat&label=%E2%98%85) | STC 系列 SDCC 编译 + stc8prog 烧录模板 |
| [c251_utils](https://github.com/peitianyu/c251_utils) | C | ![s](https://img.shields.io/github/stars/peitianyu/c251_utils?style=flat&label=%E2%98%85) | WSL1 下调用 Keil C251 编译的工具脚本 |
| [ornithopter_ctrl](https://github.com/peitianyu/ornithopter_ctrl) | C | ![s](https://img.shields.io/github/stars/peitianyu/ornithopter_ctrl?style=flat&label=%E2%98%85) | 扑翼机控制：STC8G 上 PPM → PWM 舵机驱动 |

### 🖼️ GUI

| 项目 | 语言 | ⭐ | 简介 |
| --- | :--: | :--: | --- |
| [2d_plot](https://github.com/peitianyu/2d_plot) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/2d_plot?style=flat&label=%E2%98%85) | 2D 绘图 / SVG 小工具：点、线、圆、矩形、文字、栅格，支持动画 |
| [X11_GUI](https://github.com/peitianyu/X11_GUI) | C | ![s](https://img.shields.io/github/stars/peitianyu/X11_GUI?style=flat&label=%E2%98%85) | 基于 X11 的 2D SLAM 可视化控件（线 / 点 / 栅格 / 位姿） |
| [tt_tui](https://github.com/peitianyu/tt_tui) | C | ![s](https://img.shields.io/github/stars/peitianyu/tt_tui?style=flat&label=%E2%98%85) | 单头文件终端 UI 库：文本框、下拉框、按键读取、光标移动 |
| [html_tui](https://github.com/peitianyu/html_tui) | C | ![s](https://img.shields.io/github/stars/peitianyu/html_tui?style=flat&label=%E2%98%85) | 终端里的迷你浏览器：渲染 HTML + CSS 并支持焦点 / 点击 / 输入 |
| [tui](https://github.com/peitianyu/tui) | C | ![s](https://img.shields.io/github/stars/peitianyu/tui?style=flat&label=%E2%98%85) | 基于 microui 的终端日志查看器 |
| [sch_draw](https://github.com/peitianyu/sch_draw) | C | ![s](https://img.shields.io/github/stars/peitianyu/sch_draw?style=flat&label=%E2%98%85) | 纯 C 原理图设计工具：自研文本格式、TUI 交互、网表提取 |
| [mini-3dgs-px](https://github.com/peitianyu/mini-3dgs-px) | C | ![s](https://img.shields.io/github/stars/peitianyu/mini-3dgs-px?style=flat&label=%E2%98%85) | 极简像素风 3DGS：SDF 雕刻 → 高斯 splat → EWA 渲染 → 索引色 PNG，零依赖 tcc 编译 |

### 📝 笔记 / Notes

| 项目 | 语言 | ⭐ | 简介 |
| --- | :--: | :--: | --- |
| [post](https://github.com/peitianyu/post) | Markdown | ![s](https://img.shields.io/github/stars/peitianyu/post?style=flat&label=%E2%98%85) | 长期更新的学习笔记：SLAM、工程、机器学习、硬件、飞机…… |
| [paper](https://github.com/peitianyu/paper) | PDF | ![s](https://img.shields.io/github/stars/peitianyu/paper?style=flat&label=%E2%98%85) | SLAM / 机器人 / 编译相关的论文合集 |
| [blog](https://github.com/peitianyu/blog) | HTML | ![s](https://img.shields.io/github/stars/peitianyu/blog?style=flat&label=%E2%98%85) | 个人博客（Hexo 构建，GitHub Pages 发布） |
| [all_test](https://github.com/peitianyu/all_test) | C++ | ![s](https://img.shields.io/github/stars/peitianyu/all_test?style=flat&label=%E2%98%85) | 日常算法练习：ICP、BA、RANSAC、四叉树、FFT…… |
| [imgs](https://github.com/peitianyu/imgs) | — | ![s](https://img.shields.io/github/stars/peitianyu/imgs?style=flat&label=%E2%98%85) | 笔记与博客用的图床 |

---

## 🔭 正在关注 / Current Interests

- Deep Learning
- C251 C Compiler
- Robotic Arm Control
- SLAM

## 🛠 技术栈 / Tech Stack

![C](https://img.shields.io/badge/-C-A8B9CC?style=flat&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![CMake](https://img.shields.io/badge/-CMake-064F8C?style=flat&logo=cmake&logoColor=white)
![Eigen](https://img.shields.io/badge/-Eigen-3C4C7F?style=flat&logo=eigen&logoColor=white)
![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![PCL](https://img.shields.io/badge/-PCL-6E9F18?style=flat&logo=pointcloud&logoColor=white)
![ROS](https://img.shields.io/badge/-ROS-22314E?style=flat&logo=ros&logoColor=white)
![MATLAB](https://img.shields.io/badge/-MATLAB-e16737?style=flat&logo=mathworks&logoColor=white)
![8051](https://img.shields.io/badge/-8051-4B8BBE?style=flat&label=%C2%B5C&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?style=flat&logo=markdown&logoColor=white)

<table>
  <tr>
    <td>
      <a href="https://github.com/anuraghazra/github-readme-stats">
        <img src="https://github-readme-stats.vercel.app/api?username=peitianyu&show_icons=true&theme=tokyonight" alt="peitianyu's GitHub stats" width="400">
      </a>
    </td>
    <td>
      <a href="https://github.com/anuraghazra/github-readme-stats">
        <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=peitianyu&layout=compact&theme=tokyonight&langs_count=8" alt="Top Langs" width="340">
      </a>
    </td>
  </tr>
</table>

[![peitianyu's activity graph](https://github-readme-activity-graph.vercel.app/graph?username=peitianyu&theme=react)](https://github.com/ashutosh00710/github-readme-activity-graph)
