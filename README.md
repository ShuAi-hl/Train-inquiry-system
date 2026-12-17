# 列车信息查询系统

一个跑在 ARM 板上的列车信息查询程序。用 LVGL 在 framebuffer 上做界面，通过 HTTP 接口拉取列车时刻数据，显示出发地、目的地、出发和到达时间、日期等信息。

## 技术点

- LVGL（LittlevGL）图形库，基于 framebuffer 显示，evdev 处理触摸/鼠标输入
- 交叉编译，目标平台是 ARM，工具链用 arm-linux-gcc
- HTTP 请求 + cJSON 解析接口返回的 JSON 数据
- 数据接口来自 apihz.cn（需要注册账号拿 ID 和 Key）

## 使用

1. 在 `Src/HTTP.c` 里填入自己账号的 ID 和 Key
   
<img width="949" height="102" alt="image" src="https://github.com/user-attachments/assets/2e05eee5-c723-4519-ac64-18611f2bb879" />

2. 在 `build` 目录下执行 `make -j4`，生成 ARM 可执行文件 `lvgl-arm`
3. 或者直接用 `build` 目录里已经编译好的 `lvgl-arm`

接口文档见 https://www.apihz.cn/

## 结构

```
main.c        入口，初始化 LVGL、显示和输入驱动
UI/           界面布局
Src/HTTP.c    HTTP 请求
Src/List.c    数据展示
Src/cJSON.c    JSON 解析
```


