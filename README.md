# 滚木 Gunmu

一个**纯本地、不联网**的安卓小工具合集：计算器、待办、加密日记、记账、缓存清理、文件校验、设备验真，外加 **50 个生活 / 编码 / 安全 / 图片 / 传感器 / 趣味小工具**。

包体约 525 KB；只内置了 ZXing 核心库用于本地二维码识别，没有广告 SDK、没有统计埋点，所有数据只存在手机本地。

> 当前版本：**1.6.0**（versionCode 16）  
> 包名：`com.example.gunmu` · minSdk 24 · targetSdk 35 · 界面语言：简体中文 / 繁體中文（中國香港）/ 繁體中文（台灣）/ English / 日本語 / 한국어 / Français / Русский / Español（共 9 种）

---

## 功能一览

| 工具 | 能做什么 |
| --- | --- |
| 滚木计算器 | 表达式 + 结果双行显示，完整保留 `12 + 3 =` 这样的算式；按键有震动、波纹与缩放反馈 |
| 滚木待办 | 新增 / 删除待办，可打类别标签；勾选完成即从主列表隐藏，进入「已完成」列表可查看与删除 |
| 滚木日记 | 全屏编辑与阅读；每篇日记独立 4 位密码，配密保问题找回；支持粗体、三种字体、插入相册图片、手绘涂画 |
| 滚木记账 | 收入 / 支出记账，余额自动汇总，内置餐饮、购物、交通、居家、娱乐、其他、工资 7 个类别 |
| 滚木释放 | 全机应用缓存统计（大字显示待清总量）、本应用缓存清理、重复文件扫描与一键删除（大小 + MD5 双重比对） |
| 滚木 MD5 | 任意文件流式计算 MD5，可复制，可粘贴一个 MD5 做一致性校验 |
| 滚木信息 | 品牌型号、系统版本、内核、ABI、核心数、GPU、分辨率与刷新率、内存、存储、电池、摄像头真实参数，并做真伪体检 |
| 50 个小工具 | 与常用工具平铺在同一张卡片墙，3 个一行；分类名以左侧小字标注（生活 / 编码 / 安全 / 文件图片 / 设备 / 趣味），离线可用 |

## 50 个工具

**生活计算（10）**：睡眠周期、日期计算、年龄生日倒计时、单位换算、电阻色环、欧姆定律 / LED 限流、摄影景深 / ND、跑步配速、BMI / BMR / TDEE、月相与日出日落。

**编码生成（10）**：时间戳转换、Cron 解析、正则测试、JSON 工具、Base64 / URL / HTML 编解码、哈希扩展（MD5 / SHA1 / SHA256）、UUID / 测试数据、颜色工具、二维码生成、二维码 / 条码识别（相册图片，本地识别）。

**安全隐私（8）**：TOTP 动态码、本地密码保险箱、密码生成与强度评估、文件保险箱（PBKDF2 + AES 加密到 App 私有目录）、文本口令加密、权限审计、已装应用清单 CSV、EXIF 查看与清除。

**文件图片（10）**：大文件排行、重复照片（体积 + MD5）、批量重命名、图片压缩、格式转换、长图拼接、证件照裁切（1 寸 / 2 寸）、图片涂抹打码、批量文字水印、多图合成 PDF。

**设备传感器（8）**：传感器总览、分贝计、屏幕尺子 / 量角器、水平仪、GPS 坐标、指南针、计步、电池健康曲线。

**趣味效率（4）**：多人计分板、随机点名 / 转盘、习惯打卡、时间胶囊。

> 每个工具都配了自绘线性图标（统一描边与主色，浅蓝圆底），与原有常用工具同一套视觉。

> 说明：文件扫描类工具需要「所有文件访问权限」；分贝计需要麦克风权限；GPS 需要定位权限；计步需要「身体活动」权限。图像类工具均为本地处理，简化算法实现（如证件照只裁切缩放、不自动换背景）。

界面：卡片圆角 22dp、输入框 16dp，页面过渡 160ms 且**按触发按钮的位置决定方向**（左边按钮从左进、右边按钮从右进，返回严格反向）。

---

## 权限说明

App 只在你主动点按钮时才申请权限，全部用于本机计算，**不上传任何内容**。

| 权限 | 用途 | 何时申请 |
| --- | --- | --- |
| `VIBRATE` | 计算器按键震动（可在设置里关闭） | 安装即声明，无弹窗 |
| `MANAGE_EXTERNAL_STORAGE` | 扫描相册 / 下载 / 文档目录里的重复文件 | 点「开始扫描」时跳系统「所有文件访问」页 |
| `PACKAGE_USAGE_STATS` | 读取其他应用的缓存大小（使用情况访问权限） | 点「扫描缓存 / 去授权」时跳系统特殊权限页 |
| `READ_EXTERNAL_STORAGE`（≤ Android 12） | 旧系统上的文件读取 | 首次扫描时系统弹窗 |
| `INTERNET` | 仅占位，App 不发起任何网络请求 | — |

> 说明：Android 不允许第三方应用清除**其他应用**的缓存（`CLEAR_APP_CACHE` 为系统私有权限），因此「一键清空」只清理滚木自身缓存，其余应用会列出来并提供跳转到系统应用详情页逐个手动清理。

---

## 构建

工程刻意不依赖 Gradle：云端环境只有 JDK 和手工摆放的 Android SDK，所以用 `build.sh` 串起最小打包链。

依赖：

- JDK 17（Temurin 便携版即可）
- Android SDK `build-tools/34.0.0`（aapt2 / d8 / zipalign / apksigner）
- Android SDK `platforms/android-35/android.jar`

步骤（`build.sh` 已封装）：

```bash
bash build.sh
```

内部依次执行：

1. `aapt2 compile` 编译全部资源
2. `aapt2 link` 生成 `resources.ap_` 与 `R.java`
3. `javac --release 11` 编译 Java 源码
4. `d8 --min-api 24` 生成 `classes.dex`
5. 合并 `classes.dex` 进 APK
6. `zipalign -p 4` 对齐
7. `apksigner` 用 `debug.keystore` 签名，输出 `Gunmu-<版本>.apk`

重建签名（可选）：

```bash
keytool -genkeypair -keystore debug.keystore -alias androiddebugkey \
  -storepass android -keypass android -keyalg RSA -keysize 2048 -validity 10000 \
  -dname "CN=Android Debug,O=Android,C=US"
```

---

## 目录结构

```
gunmu-apk/
├── build.sh                     # 极简打包脚本（aapt2 → javac → d8 → zipalign → apksigner）
├── debug.keystore               # 调试签名
└── app/src/main/
    ├── AndroidManifest.xml
    ├── java/com/example/gunmu/
    │   ├── BaseActivity.java        # 语言包装 + 状态栏留白 + 方向感知转场
    │   ├── LocaleHelper.java        # 简体 / 繁體(香港) / English
    │   ├── MainActivity.java        # 启动页
    │   ├── ToolboxActivity.java     # 七宫格工具箱
    │   ├── CalculatorActivity.java
    │   ├── TodoActivity.java / CompletedTodoActivity.java
    │   ├── DiaryActivity.java / DiaryEditActivity.java / DiaryDrawActivity.java / DrawingView.java
    │   ├── LedgerActivity.java
    │   ├── StorageActivity.java     # 缓存统计 + 重复文件
    │   ├── Md5Activity.java
    │   ├── DeviceInfoActivity.java
    │   └── SettingsActivity.java / AboutActivity.java
    └── res/
        ├── layout/                # 12 个页面布局
        ├── drawable/              # 线性矢量图标 + 圆角/波纹背景
        ├── anim/                  # 四向位移转场 + 对话框淡入
        └── values{,-zh-rHK,-en}/  # 三套文案，各 197 条 key
```

---

## 已知限制

- **其他应用的缓存只能查看、不能批量清除**：非 root 设备没有对应权限，需在系统设置里逐个清。
- **重复文件删除**按「保留修改时间最新的一份」处理，不判断目录重要性，删除不可恢复，请确认文件名后再操作。
- **真伪体检是启发式判断**（模拟器指纹、`test-keys` 签名、摄像头缺失、机型字段伪造），不是官方认证检测，深度改机可能查不出来。
- 电池温度 / 电压、摄像头参数由厂商驱动上报，个别机型返回 0 或读不到时显示 `-`。
- 尚未做云端真机自动化测试，发版前只做静态校验（清单、资源、dex 文案、签名）。

---

## 版本与更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

---

## 作者

**By JZH** · 仅供学习与娱乐，请勿用于商业用途。
