# CarbonTrace

![碳踪寻迹](app/src/main/res/drawable/title.png)

**碳踪寻迹 —— 新一代生活健康解决方案**

南京理工大学「人机交互技术」课程小组项目，由 **M 组** 的刘宇翔、魏溢、许森浩、张恒玮、赵硕共同开发。

CarbonTrace 是一款面向高校师生的 Android 健康科普应用原型。用户可以在首页查看校医院的义诊通知，阅读健康科普文章，也可以直接在文章末尾答题，提交后查看得分和错题。

**Kotlin · Jetpack Compose · Material 3 · Navigation Compose · Retrofit · OkHttp**

[核心功能](#核心功能) · [交互流程](#交互流程) · [快速开始](#快速开始) · [项目结构](#项目结构)

## 核心功能

首页内置 **3 篇文章、1 场活动、2 套专题问题集**。《世界献血日》文末有 2 道题，另两套问题集各有 10 道题，共 **22 道单选题**。

| 功能 | 交互方式 |
| --- | --- |
| 首页浏览 | 在校园地图下方浏览内容卡片，通过图标区分活动、文章和问题集，查看发布日期与预计阅读时间 |
| 科普阅读 | 查看封面、作者和正文。部分文章附带随文测验，读完即可作答 |
| 专题答题 | 选择科学减重或冬季养生专题，答完全部题目后提交。每答对一题得 10 分，绿色标出正确答案，红色标出选错的答案 |
| 活动报名 | 查看义诊时间、地点和专家介绍，点击「我要报名」后可在原处取消报名 |

## 交互流程

```mermaid
flowchart LR
    A[欢迎页] --> B[登录]
    B -->|登录成功| C[首页]
    C --> D[科普文章]
    C --> E[专题问题集]
    C --> F[义诊活动]
    D -->|附有测验| G[答题]
    E --> G
    G -->|全部作答后提交| H[得分与正误反馈]
    F --> I[报名或取消报名]
    C <--> J[个人信息]
```

以 **《世界献血日》** 为例，第一题选择 **B** 后，按钮仍显示「尚未完成作答」。第二题选择 **C** 后，按钮变为「点击提交答案」。提交后，页面会提示 `正确回答的问题: 2, 得分: 20`。点击左上角返回箭头，首页会保留之前的滚动位置。

文章、活动和问题集共用同一个详情页。页面根据 `Post.type` 决定是否显示报名按钮，根据 `Post.questions` 是否为空决定是否显示测验，因此普通文章也可以附带题目。

> 首页地图是静态图片。报名状态和答题结果只保留在当前详情页，退出后不会保存，得分也不会同步到个人积分。

## 快速开始

### 构建与运行

使用 Android Studio 打开项目根目录，安装 **Android SDK Platform 35**，将 Gradle JDK 设为 **[JDK 17](https://developer.android.com/build/releases/agp-8-6-0-release-notes)**。等待 Gradle 同步完成后，选择 Android 10（API 29）或更高版本的设备或模拟器，运行 `app`。

也可以将 `JAVA_HOME` 指向 JDK 17，在项目根目录使用 PowerShell 构建和安装。

```powershell
# 构建调试版 APK
.\gradlew.bat :app:assembleDebug

# 安装到已连接的设备或已启动的模拟器
.\gradlew.bat :app:installDebug
```

调试版 APK 输出到 `app/build/outputs/apk/debug/app-debug.apk`。

### 本地体验

默认启动后进入欢迎页，登录需要后端服务。**本仓库仅包含 Android 客户端**，首页和详情页的内容均来自本地。

如果只想体验阅读、答题和报名，可在本地将 [MainActivity.kt](app/src/main/java/com/example/carbontrace/MainActivity.kt) 中的 `screenType` 初始值从 `ScreenType.LOGIN` 临时改为 `ScreenType.HOME`，重新运行应用。

```kotlin
var screenType by mutableStateOf(ScreenType.HOME)
```

此时可直接从首页打开《世界献血日》完成上面的测验。演示结束后将初始值改回 `ScreenType.LOGIN`。

### 后端联调

1. 按 [ApiService.kt](app/src/main/java/com/example/carbontrace/api/ApiService.kt) 中的接口定义准备测试服务，在 [RetrofitInstance.kt](app/src/main/java/com/example/carbontrace/api/RetrofitInstance.kt) 中将 `BASE_URL` 设为设备可访问的服务地址。
2. 如果测试服务使用 HTTP，需同步修改 [network_security_config.xml](app/src/main/res/xml/network_security_config.xml) 中允许明文访问的主机。
3. 使用已有测试账号登录。欢迎页的「注册」按钮尚未接入注册接口，个人信息页仍使用固定示例用户和积分。

> 当前网络配置会记录请求和响应正文，请仅使用测试数据，避免输入真实密码。

## 项目结构

| 模块 | 主要职责 |
| --- | --- |
| [MainActivity.kt](app/src/main/java/com/example/carbontrace/MainActivity.kt) | 应用入口，通过 `ScreenType` 切换登录流程、首页、详情页和个人信息页 |
| [LoginActivity.kt](app/src/main/java/com/example/carbontrace/LoginActivity.kt) | 欢迎页、登录表单与 Navigation Compose 路由 |
| [HomeScreen.kt](app/src/main/java/com/example/carbontrace/Home/HomeScreen.kt) | 首页卡片列表、内容选择与底部导航 |
| [PostData.kt](app/src/main/java/com/example/carbontrace/article/PostData.kt) | `Post`、`Question` 等数据模型，以及内置文章、活动和题库 |
| [ArticleScreen.kt](app/src/main/java/com/example/carbontrace/article/ArticleScreen.kt) · [PostContent.kt](app/src/main/java/com/example/carbontrace/article/PostContent.kt) | 详情页布局、活动报名、选项状态与本地判分 |
| [UserViewModel.kt](app/src/main/java/com/example/carbontrace/transfer/UserViewModel.kt) · [repository](app/src/main/java/com/example/carbontrace/repository) · [api](app/src/main/java/com/example/carbontrace/api) | 用户状态管理、数据请求封装与 Retrofit 接口定义 |
