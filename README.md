# 星音收藏 MusicCollect \- Android 本地音乐歌单管理应用

# 星音收藏 MusicCollect
GitHub 仓库地址：https://github.com/gmhjhs/2025003027-musiccollect
## 项目简介
星音收藏是一款基于 **Kotlin + Jetpack Compose** 开发的 Android 本地音乐歌单管理应用，面向音乐爱好者，实现全网热歌浏览、自定义歌单创建、歌曲收藏、歌手曲目聚合、模拟音乐播放、深色主题切换等一体化功能。项目采用标准 MVVM 分层架构，结合 Room 本地数据库、Retrofit 网络请求、DataStore 轻量化持久化存储，代码解耦性高、状态管理稳定，适配屏幕旋转状态保留、网络异常兜底降级，具备成熟商用 App 的交互体验。

## 一、核心功能模块
### 1. 用户账号模块
- 模拟登录校验，用户名非空、密码长度合法性校验
- DataStore 持久化登录状态、用户名、自定义头像路径、登录密码
- 个人中心：头像相册更换、密码修改、个人信息编辑、账号登出、切换账号

### 2. 歌单管理模块
- 新建歌单：自定义歌单名称、描述文本
- 歌单删改查：删除歌单、按名称模糊搜索歌单、按创建时间/名称排序
- 歌单详情：展示当前歌单内全部歌曲，支持单曲删除、跳转播放、添加网络热歌

### 3. 歌曲与收藏模块
- 全网热歌在线拉取，一键收藏至指定本地歌单
- 收藏歌曲统一聚合页面，红心标记收藏状态
- 歌单内歌曲关键词检索（歌名/歌手双匹配）
- 播放记录自动留存，支持最近播放曲目排序

### 4. 歌手聚合模块
- 从本地收藏歌曲自动去重提取全部歌手
- 歌手专属详情页，展示该歌手所有已收藏歌曲
- 歌手头像复用该歌手第一首歌曲封面，无需额外歌手数据表

### 5. 播放器模块
- 专辑封面展示、播放/暂停、上一曲/下一曲、播放进度拖拽
- 模拟 LRC 歌词，跟随播放进度自动滚动+高亮当前行歌词
- 歌曲时长展示、进度实时刷新

### 6. 个性化主题模块
- 浅色/深色模式一键切换，DataStore 永久保存主题偏好
- 全局统一月白星紫品牌配色，Material3 动态配色适配

## 二、技术栈明细
| 层级 | 技术组件 | 用途说明 |
|------|----------|----------|
| UI 框架 | Jetpack Compose + Material 3 | 全页面无 XML 声明式UI，自定义星紫主题、圆角、卡片样式 |
| 本地数据库 | Room SQLite | 歌单、歌曲一对多关系存储，流式Flow监听数据变更 |
| 网络请求 | Retrofit2 + OkHttp + Gson | 免费公开音乐热歌接口请求，统一异常拦截 |
| 状态管理 | ViewModel + StateFlow | 页面状态生命周期安全管理，旋转屏幕数据不丢失 |
| 偏好存储 | DataStore Preferences | 登录状态、主题模式、头像路径、配置项轻量存储 |
| 页面路由 | Navigation Compose | 页面跳转、参数传递、栈管理 |
| 异步任务 | Kotlin Coroutines & Flow | IO、网络、数据库异步调度，自动生命周期取消 |
| 图片加载 | Coil Compose | 网络封面加载、加载失败占位、圆角裁剪 |
| 系统能力 | Activity Result API | 相册图片选取，自定义头像 |

## 三、数据库结构设计
### 3.1 歌单表（PlaylistEntity）
| 字段 | 数据类型 | 约束与说明 |
|------|----------|------------|
| id | Int | 主键，自增 |
| name | String | 歌单名称，非空 |
| desc | String | 歌单备注描述 |
| createTime | Long | 创建时间戳，用于排序 |

### 3.2 歌曲表（SongEntity）
| 字段 | 数据类型 | 约束与说明 |
|------|----------|------------|
| songId | Int | 主键，自增 |
| playlistId | Int | 外键，关联歌单id，一对多绑定 |
| songName | String | 歌曲名称 |
| singer | String | 演唱歌手 |
| coverUrl | String | 封面图片网络地址 |
| songUrl | String | 音源播放地址 |
| duration | Long | 歌曲总时长(毫秒) |
| isFavorite | Boolean | 收藏标记 |
| addTime | Long | 加入歌单时间戳 |
| lastPlayTime | Long | 最后播放时间戳（最近播放排序） |

### 3.3 核心 DAO 复杂查询
1. `getAllPlaylist()`：流式获取全部歌单，创建时间倒序
2. `searchPlaylist(keyword:String)`：歌单名称模糊检索
3. `getSongByPlaylist(playlistId:Int)`：获取指定歌单下所有歌曲
4. `searchSongInPlaylist(pid:Int,key:String)`：歌单内搜索歌名、歌手
5. `getAllFavoriteSong()`：筛选所有标记收藏的歌曲
6. `getRecentPlaySong()`：按播放时间倒序获取最近播放歌曲
7. `getDistinctSingerName()`：去重获取本地全部歌手名称
8. `getSongBySinger(singer:String)`：查询单个歌手所有收藏曲目
9. `updateSongPlayTime(songId:Int,time:Long)`：更新歌曲播放记录

## 四、MVVM 架构分层职责
1. **UI 表现层（Compose Screen）**
仅负责界面渲染、用户点击事件回调，不直接操作数据库/网络，通过 `collectAsStateWithLifecycle` 订阅 ViewModel 状态，严格遵循单向数据流。

2. **ViewModel 业务层**
持有全局 StateFlow UI 状态，封装所有业务逻辑，使用 `viewModelScope` 执行协程任务，页面销毁自动取消异步，杜绝内存泄漏；中转 UI 事件至 Repository / DAO。

3. **Repository 数据仓库层**
`NetworkRepository`：统一封装 Retrofit 请求，捕获断网、404、超时异常，失败自动返回内置 Mock 热歌数据，保障页面可用性；
本地数据源：Room DAO、DataStore 直接由 ViewModel 调用，轻量化简化中小项目架构。

4. **数据实体层**
Room 数据库实体、网络 DTO、UI 展示数据类、密封类 `UiState` 统一封装 Loading/Success/Error/Empty 四状态。

## 五、权限与运行环境要求
### 最低兼容版本
- minSdk：API 24（Android 7.0）
- targetSdk：API 34（Android 14）
### 必须声明权限
```xml
<!-- 网络请求（热歌、封面加载） -->
<uses-permission android:name="android.permission.INTERNET" />
<!-- 相册读取（自定义头像） -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

### 开发工具要求

Android Studio Hedgehog 及以上、Gradle 8\.0\+、Kotlin 2\.0

## 六、本地部署运行步骤

1. 克隆项目到本地

```bash
git clone https://github.com/gmhjhs/2025003027-musiccollect.git
```

2. Android Studio 打开项目，等待 Gradle 自动同步依赖包

3. 配置本地 Android SDK 路径，连接真机 / 启动模拟器

4. 点击顶部 Run 按钮，编译安装应用

5. 登录页输入任意非空用户名、≥3 位密码即可进入应用

## 七、项目截图说明

截图统一存放于项目根目录 `screenshots/` 文件夹，报告与 README 统一引用：

```Plain Text
screenshots/
├── login.png                // 登录启动页
├── my_playlist_home.png     // 我的歌单首页
├── create_playlist.png      // 新建歌单页面
├── hot_music.png            // 全网热歌页面
├── favorite_songs.png       // 我的收藏歌曲页
├── playlist_search_song.png // 歌单内歌曲搜索页
├── song_play.png            // 歌曲播放详情页
└── profile_center.png       // 个人中心页面
```

## 八、项目亮点

✅ 网络容错降级：线上 API 失效、无网络自动加载本地 Mock 歌曲，无空白崩溃页面
✅ 轻量化歌手聚合：不新增独立歌手表，基于现有歌曲表聚合计算，数据库轻量化
✅ 生命周期安全协程：页面销毁自动终止异步，无内存泄漏、无用回调
✅ 全局状态统一封装：加载、空数据、错误、成功四种状态统一占位组件
✅ 沉浸式播放器：歌词进度联动滚动高亮，接近商用音乐 App 交互效果
✅ 完整账号体系：登录持久化、头像自定义、密码修改、主题个性化
✅ 屏幕旋转状态保留：ViewModel 独立生命周期，横竖屏切换数据完全保留

## 九、后续迭代优化计划

1. 集成 ExoPlayer / Media3 实现真实音频播放、后台播放、通知栏控制
2. 新增歌单封面自定义、歌单导入导出 JSON 备份功能
3. 实现随机播放、循环播放、播放队列管理
4. 云端数据同步，多设备歌单互通
5. 桌面小组件快捷播放控制








