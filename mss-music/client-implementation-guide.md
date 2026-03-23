# Listen Stream 客户端完整实施指南

> **版本**: v2.1  
> **日期**: 2026-03-20  
> **目标平台**: Android / iOS / macOS / Windows / Linux / Android TV  
> **框架**: Flutter 3.x

> 架构更新说明：移动端与桌面端入口页已统一为 `发现页（/discover）`，原首页/搜索页拆分实现已合并为一个页面状态机。

---

## 目录

- [Listen Stream 客户端完整实施指南](#listen-stream-客户端完整实施指南)
  - [目录](#目录)
  - [1. 项目初始化](#1-项目初始化)
    - [1.1 创建项目](#11-创建项目)
    - [1.2 配置项目版本](#12-配置项目版本)
  - [2. 设计系统规范](#2-设计系统规范)
    - [2.1 色彩系统（基于UI效果图）](#21-色彩系统基于ui效果图)
    - [2.2 圆角系统](#22-圆角系统)
    - [2.3 阴影系统](#23-阴影系统)
    - [2.4 间距系统](#24-间距系统)
  - [3. 项目结构](#3-项目结构)
  - [4. 核心依赖配置](#4-核心依赖配置)
  - [5. 主题配置实现](#5-主题配置实现)
    - [5.1 创建主题文件](#51-创建主题文件)
  - [6. 路由配置](#6-路由配置)
    - [6.1 创建路由文件](#61-创建路由文件)
  - [7. 页面详细实现](#7-页面详细实现)
    - [7.1 登录页 (AuthPage)](#71-登录页-authpage)
      - [核心样式要点：](#核心样式要点)
    - [7.2 首页 (HomePage)](#72-首页-homepage)
      - [核心组件：](#核心组件)
      - [Hero Carousel组件](#hero-carousel组件)
    - [7.3 搜索页 (SearchPage)](#73-搜索页-searchpage)
    - [7.4 音乐库 (LibraryPage)](#74-音乐库-librarypage)
    - [7.5 播放器页 (PlayerPage)](#75-播放器页-playerpage)
  - [8. 通用组件实现](#8-通用组件实现)
    - [8.1 Glass Container](#81-glass-container)
    - [8.2 Song Tile](#82-song-tile)
    - [8.3 Skeleton Loader](#83-skeleton-loader)
  - [9. 核心功能实现](#9-核心功能实现)
    - [9.1 播放服务](#91-播放服务)
    - [9.2 WebSocket管理](#92-websocket管理)
  - [10. 平台适配](#10-平台适配)
    - [10.1 响应式布局](#101-响应式布局)
    - [10.2 TV适配](#102-tv适配)
  - [11. 测试清单](#11-测试清单)
    - [11.1 功能测试](#111-功能测试)
    - [11.2 UI测试](#112-ui测试)
    - [11.3 性能测试](#113-性能测试)
    - [11.4 兼容性测试](#114-兼容性测试)
  - [结语](#结语)

---

## 1. 项目初始化

### 1.1 创建项目

```bash
flutter create listen_stream_client \
  --org com.listenstream \
  --platforms=android,ios,macos,windows,linux \
  --template=app

cd listen_stream_client
```

### 1.2 配置项目版本

编辑 `pubspec.yaml`:

```yaml
name: listen_stream_client
description: Premium Music Streaming Experience
version: 2.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'
  flutter: '>=3.16.0'
```

---

## 2. 设计系统规范

### 2.1 色彩系统（基于UI效果图）

```dart
// lib/core/theme/app_colors.dart

class AppColors {
  // Primary Colors
  static const primary = Color(0xFFFF7B47);  // 主品牌色
  static const primaryLight = Color(0xFFFFAB8A);
  static const primaryDark = Color(0xFFE55A28);
  
  // Background Colors
  static const backgroundLight = Color(0xFFF8F6F5);
  static const backgroundDark = Color(0xFF1C1410);
  
  // Surface Colors
  static const surfaceLight = Color(0xFFFFFFFF);
  static const surfaceDark = Color(0xFF2A1F1A);
  
  // Glass Morphism
  static const glassLight = Color(0x66FFFFFF);
  static const glassDark = Color(0x661C1410);
  
  // Text Colors
  static const textPrimary = Color(0xFF0F172A);
  static const textSecondary = Color(0xFF64748B);
  static const textTertiary = Color(0xFF94A3B8);
  static const textDark = Color(0xFFF1F5F9);
  
  // Semantic Colors
  static const success = Color(0xFF10B981);
  static const error = Color(0xFFEF4444);
  static const warning = Color(0xFFF59E0B);
  static const info = Color(0xFF3B82F6);
}
```

### 2.2 圆角系统

```dart
// lib/core/theme/app_radius.dart

class AppRadius {
  static const double sm = 8.0;      // 0.5rem
  static const double base = 16.0;   // 1rem
  static const double lg = 20.0;     // 1.25rem
  static const double xl = 24.0;     // 1.5rem
  static const double xxl = 32.0;    // 2rem
  static const double xxxl = 48.0;   // 3rem
  static const double full = 9999.0; // rounded-full
  
  // BorderRadius shortcuts
  static BorderRadius circular(double radius) => BorderRadius.circular(radius);
  static BorderRadius get small => circular(sm);
  static BorderRadius get medium => circular(base);
  static BorderRadius get large => circular(lg);
  static BorderRadius get extraLarge => circular(xl);
  static BorderRadius get huge => circular(xxl);
  static BorderRadius get massive => circular(xxxl);
}
```

### 2.3 阴影系统

```dart
// lib/core/theme/app_shadows.dart

class AppShadows {
  // Glow effect (用于卡片悬停)
  static List<BoxShadow> get primaryGlow => [
    BoxShadow(
      color: AppColors.primary.withOpacity(0.2),
      blurRadius: 20,
      offset: const Offset(0, 0),
    ),
  ];
  
  // Album glow (播放器专辑封面)
  static List<BoxShadow> get albumGlow => [
    BoxShadow(
      color: AppColors.primary.withOpacity(0.3),
      blurRadius: 80,
      spreadRadius: -10,
      offset: const Offset(0, 0),
    ),
  ];
  
  // Soft shadow
  static List<BoxShadow> get soft => [
    BoxShadow(
      color: Colors.black.withOpacity(0.05),
      blurRadius: 10,
      offset: const Offset(0, 2),
    ),
  ];
  
  // Medium shadow
  static List<BoxShadow> get medium => [
    BoxShadow(
      color: Colors.black.withOpacity(0.1),
      blurRadius: 20,
      offset: const Offset(0, 4),
    ),
  ];
}
```

### 2.4 间距系统

```dart
// lib/core/theme/app_spacing.dart

class AppSpacing {
  static const double xs = 4.0;
  static const double sm = 8.0;
  static const double md = 16.0;
  static const double lg = 24.0;
  static const double xl = 32.0;
  static const double xxl = 48.0;
  static const double xxxl = 64.0;
  
  // EdgeInsets shortcuts
  static EdgeInsets all(double value) => EdgeInsets.all(value);
  static EdgeInsets symmetric({double h = 0, double v = 0}) => 
    EdgeInsets.symmetric(horizontal: h, vertical: v);
}
```

---

## 3. 项目结构

```
lib/
├── main.dart                           # 应用入口
├── app.dart                            # MaterialApp + Shell
│
├── core/                               # 核心功能
│   ├── auth/
│   │   ├── auth_notifier.dart          # 认证状态管理 (Riverpod)
│   │   └── token_manager.dart          # Token管理
│   │
│   ├── network/
│   │   ├── dio_provider.dart           # Dio实例
│   │   ├── jwt_interceptor.dart        # JWT拦截器
│   │   └── connectivity_service.dart   # 网络监听
│   │
│   ├── player/
│   │   ├── playback_service.dart       # just_audio封装
│   │   ├── smart_play_queue.dart       # 播放队列
│   │   └── lyric_service.dart          # 歌词解析
│   │
│   ├── sync/
│   │   └── ws_manager.dart             # WebSocket管理
│   │
│   ├── responsive/
│   │   ├── device_type.dart            # 设备类型判断
│   │   └── responsive_builder.dart     # 响应式构建器
│   │
│   └── theme/
│       ├── app_colors.dart             # 颜色定义
│       ├── app_radius.dart             # 圆角定义
│       ├── app_shadows.dart            # 阴影定义
│       ├── app_spacing.dart            # 间距定义
│       ├── app_theme.dart              # 主题配置
│       └── tv_theme.dart               # TV专用主题
│
├── data/                               # 数据层
│   ├── models/                         # 数据模型
│   │   ├── song.dart
│   │   ├── playlist.dart
│   │   ├── singer.dart
│   │   ├── album.dart
│   │   └── user.dart
│   │
│   ├── remote/
│   │   └── api_service.dart            # API服务
│   │
│   └── local/
│       ├── cache_repository.dart       # 缓存管理
│       └── user_data_service.dart      # 本地存储
│
├── features/                           # 功能模块
│   ├── auth/                           # 登录认证
│   │   ├── auth_page.dart
│   │   └── widgets/
│   │
│   ├── home/                           # 首页
│   │   ├── home_page.dart
│   │   └── widgets/
│   │       ├── hero_carousel.dart
│   │       ├── playlist_horizontal_list.dart
│   │       └── daily_recommend_card.dart
│   │
│   ├── search/                         # 搜索
│   │   ├── search_page.dart
│   │   └── widgets/
│   │
│   ├── library/                        # 音乐库
│   │   ├── library_page.dart
│   │   └── widgets/
│   │
│   ├── player/                         # 播放器
│   │   ├── player_page.dart
│   │   ├── mini_player_bar.dart
│   │   └── widgets/
│   │       ├── rotating_album_art.dart
│   │       ├── playback_controls.dart
│   │       └── progress_bar.dart
│   │
│   ├── playlist/                       # 歌单详情
│   │   ├── playlist_detail_page.dart
│   │   └── widgets/
│   │
│   ├── singer/                         # 歌手
│   │   ├── singer_detail_page.dart
│   │   └── widgets/
│   │
│   ├── album/                          # 专辑
│   │   ├── album_detail_page.dart
│   │   └── widgets/
│   │
│   ├── ranking/                        # 排行榜
│   │   ├── ranking_page.dart
│   │   └── widgets/
│   │
│   ├── radio/                          # 电台
│   │   ├── radio_page.dart
│   │   └── widgets/
│   │
│   ├── mv/                             # MV
│   │   ├── mv_list_page.dart
│   │   ├── mv_player_page.dart
│   │   └── widgets/
│   │
│   ├── singer_list/                    # 歌手列表
│   │   ├── singer_list_page.dart
│   │   └── widgets/
│   │
│   └── mv_list/                        # MV列表
│       ├── mv_list_page.dart
│       └── widgets/
│
└── shared/                             # 共享组件
    ├── widgets/
    │   ├── glass_container.dart        # 玻璃态容器
    │   ├── song_tile.dart              # 歌曲行组件
    │   ├── skeleton_loader.dart        # 骨架屏
    │   ├── offline_banner.dart         # 离线横幅
    │   ├── custom_button.dart          # 自定义按钮
    │   └── image_with_shimmer.dart     # 带shimmer的图片
    │
    └── utils/
        ├── duration_formatter.dart
        └── number_formatter.dart
```

---

## 4. 核心依赖配置

编辑 `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # 状态管理
  flutter_riverpod: ^2.4.0
  
  # 路由
  go_router: ^12.0.0
  
  # 网络
  dio: ^5.4.0
  web_socket_channel: ^2.4.0
  connectivity_plus: ^5.0.0
  
  # 音频
  just_audio: ^0.9.36
  audio_service: ^0.18.12
  
  # 本地存储
  shared_preferences: ^2.2.2
  flutter_secure_storage: ^9.0.0
  sqflite: ^2.3.0
  
  # UI组件
  cached_network_image: ^3.3.0
  shimmer: ^3.0.0
  flutter_svg: ^2.0.9
  
  # 数据序列化
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1
  
  # 工具类
  intl: ^0.18.1
  path_provider: ^2.1.1
  package_info_plus: ^5.0.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  
  # 代码生成
  build_runner: ^2.4.7
  freezed: ^2.4.6
  json_serializable: ^6.7.1
  
  # Lint
  flutter_lints: ^3.0.0
```

---

## 5. 主题配置实现

### 5.1 创建主题文件

```dart
// lib/core/theme/app_theme.dart

import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'app_colors.dart';
import 'app_radius.dart';

class AppTheme {
  // Light Theme
  static ThemeData get light => ThemeData(
    useMaterial3: true,
    brightness: Brightness.light,
    primaryColor: AppColors.primary,
    scaffoldBackgroundColor: AppColors.backgroundLight,
    
    // Color Scheme
    colorScheme: ColorScheme.light(
      primary: AppColors.primary,
      secondary: AppColors.primaryLight,
      surface: AppColors.surfaceLight,
      background: AppColors.backgroundLight,
      error: AppColors.error,
    ),
    
    // AppBar Theme
    appBarTheme: AppBarTheme(
      backgroundColor: AppColors.backgroundLight.withOpacity(0.8),
      systemOverlayStyle: SystemUiOverlayStyle.dark,
      elevation: 0,
      scrolledUnderElevation: 0,
      centerTitle: false,
      titleTextStyle: const TextStyle(
        fontSize: 20,
        fontWeight: FontWeight.w700,
        color: AppColors.textPrimary,
        letterSpacing: -0.5,
      ),
    ),
    
    // Text Theme
    textTheme: const TextTheme(
      displayLarge: TextStyle(
        fontSize: 48,
        fontWeight: FontWeight.w700,
        color: AppColors.textPrimary,
        letterSpacing: -1.5,
        height: 1.1,
      ),
      displayMedium: TextStyle(
        fontSize: 40,
        fontWeight: FontWeight.w700,
        color: AppColors.textPrimary,
        letterSpacing: -1.0,
        height: 1.2,
      ),
      displaySmall: TextStyle(
        fontSize: 32,
        fontWeight: FontWeight.w700,
        color: AppColors.textPrimary,
        letterSpacing: -0.5,
        height: 1.2,
      ),
      headlineLarge: TextStyle(
        fontSize: 28,
        fontWeight: FontWeight.w600,
        color: AppColors.textPrimary,
        height: 1.3,
      ),
      headlineMedium: TextStyle(
        fontSize: 24,
        fontWeight: FontWeight.w600,
        color: AppColors.textPrimary,
        height: 1.3,
      ),
      headlineSmall: TextStyle(
        fontSize: 20,
        fontWeight: FontWeight.w600,
        color: AppColors.textPrimary,
        height: 1.4,
      ),
      bodyLarge: TextStyle(
        fontSize: 16,
        fontWeight: FontWeight.w400,
        color: AppColors.textPrimary,
        height: 1.5,
      ),
      bodyMedium: TextStyle(
        fontSize: 14,
        fontWeight: FontWeight.w400,
        color: AppColors.textSecondary,
        height: 1.5,
      ),
      bodySmall: TextStyle(
        fontSize: 12,
        fontWeight: FontWeight.w400,
        color: AppColors.textTertiary,
        height: 1.5,
      ),
    ),
    
    // Button Theme
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        backgroundColor: AppColors.primary,
        foregroundColor: Colors.white,
        elevation: 0,
        padding: const EdgeInsets.symmetric(horizontal: 32, vertical: 16),
        shape: RoundedRectangleBorder(
          borderRadius: AppRadius.massive,
        ),
        textStyle: const TextStyle(
          fontSize: 16,
          fontWeight: FontWeight.w700,
        ),
      ),
    ),
    
    // Card Theme
    cardTheme: CardTheme(
      color: AppColors.surfaceLight,
      elevation: 0,
      shape: RoundedRectangleBorder(
        borderRadius: AppRadius.large,
      ),
    ),
    
    // Input Decoration
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: AppColors.surfaceLight,
      border: OutlineInputBorder(
        borderRadius: AppRadius.extraLarge,
        borderSide: BorderSide(color: AppColors.textTertiary.withOpacity(0.2)),
      ),
      enabledBorder: OutlineInputBorder(
        borderRadius: AppRadius.extraLarge,
        borderSide: BorderSide(color: AppColors.textTertiary.withOpacity(0.2)),
      ),
      focusedBorder: OutlineInputBorder(
        borderRadius: AppRadius.extraLarge,
        borderSide: const BorderSide(color: AppColors.primary, width: 2),
      ),
      contentPadding: const EdgeInsets.symmetric(horizontal: 24, vertical: 16),
    ),
  );
  
  // Dark Theme
  static ThemeData get dark => ThemeData(
    useMaterial3: true,
    brightness: Brightness.dark,
    primaryColor: AppColors.primary,
    scaffoldBackgroundColor: AppColors.backgroundDark,
    
    // Color Scheme
    colorScheme: ColorScheme.dark(
      primary: AppColors.primary,
      secondary: AppColors.primaryLight,
      surface: AppColors.surfaceDark,
      background: AppColors.backgroundDark,
      error: AppColors.error,
    ),
    
    // AppBar Theme
    appBarTheme: AppBarTheme(
      backgroundColor: AppColors.backgroundDark.withOpacity(0.8),
      systemOverlayStyle: SystemUiOverlayStyle.light,
      elevation: 0,
      scrolledUnderElevation: 0,
      centerTitle: false,
      titleTextStyle: const TextStyle(
        fontSize: 20,
        fontWeight: FontWeight.w700,
        color: AppColors.textDark,
        letterSpacing: -0.5,
      ),
    ),
    
    // Text Theme
    textTheme: const TextTheme(
      displayLarge: TextStyle(
        fontSize: 48,
        fontWeight: FontWeight.w700,
        color: AppColors.textDark,
        letterSpacing: -1.5,
        height: 1.1,
      ),
      displayMedium: TextStyle(
        fontSize: 40,
        fontWeight: FontWeight.w700,
        color: AppColors.textDark,
        letterSpacing: -1.0,
        height: 1.2,
      ),
      displaySmall: TextStyle(
        fontSize: 32,
        fontWeight: FontWeight.w700,
        color: AppColors.textDark,
        letterSpacing: -0.5,
        height: 1.2,
      ),
      headlineLarge: TextStyle(
        fontSize: 28,
        fontWeight: FontWeight.w600,
        color: AppColors.textDark,
        height: 1.3,
      ),
      headlineMedium: TextStyle(
        fontSize: 24,
        fontWeight: FontWeight.w600,
        color: AppColors.textDark,
        height: 1.3,
      ),
      headlineSmall: TextStyle(
        fontSize: 20,
        fontWeight: FontWeight.w600,
        color: AppColors.textDark,
        height: 1.4,
      ),
      bodyLarge: TextStyle(
        fontSize: 16,
        fontWeight: FontWeight.w400,
        color: AppColors.textDark,
        height: 1.5,
      ),
      bodyMedium: TextStyle(
        fontSize: 14,
        fontWeight: FontWeight.w400,
        color: Color(0xFF94A3B8),
        height: 1.5,
      ),
      bodySmall: TextStyle(
        fontSize: 12,
        fontWeight: FontWeight.w400,
        color: Color(0xFF64748B),
        height: 1.5,
      ),
    ),
    
    // Button Theme
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        backgroundColor: AppColors.primary,
        foregroundColor: Colors.white,
        elevation: 0,
        padding: const EdgeInsets.symmetric(horizontal: 32, vertical: 16),
        shape: RoundedRectangleBorder(
          borderRadius: AppRadius.massive,
        ),
        textStyle: const TextStyle(
          fontSize: 16,
          fontWeight: FontWeight.w700,
        ),
      ),
    ),
    
    // Card Theme
    cardTheme: CardTheme(
      color: AppColors.surfaceDark,
      elevation: 0,
      shape: RoundedRectangleBorder(
        borderRadius: AppRadius.large,
      ),
    ),
    
    // Input Decoration
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: const Color(0xFF2A1F1A).withOpacity(0.4),
      border: OutlineInputBorder(
        borderRadius: AppRadius.extraLarge,
        borderSide: BorderSide(color: const Color(0xFF64748B).withOpacity(0.5)),
      ),
      enabledBorder: OutlineInputBorder(
        borderRadius: AppRadius.extraLarge,
        borderSide: BorderSide(color: const Color(0xFF64748B).withOpacity(0.5)),
      ),
      focusedBorder: OutlineInputBorder(
        borderRadius: AppRadius.extraLarge,
        borderSide: const BorderSide(color: AppColors.primary, width: 2),
      ),
      contentPadding: const EdgeInsets.symmetric(horizontal: 24, vertical: 16),
    ),
  );
}
```

---

## 6. 路由配置

### 6.1 创建路由文件

```dart
// lib/app.dart

import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'core/theme/app_theme.dart';
import 'features/auth/auth_page.dart';
import 'features/home/home_page.dart';
import 'features/search/search_page.dart';
import 'features/library/library_page.dart';
import 'features/player/player_page.dart';
import 'features/playlist/playlist_detail_page.dart';
import 'features/singer/singer_detail_page.dart';
import 'features/album/album_detail_page.dart';
import 'features/ranking/ranking_page.dart';
import 'features/radio/radio_page.dart';
import 'features/mv/mv_list_page.dart';
import 'features/mv/mv_player_page.dart';
import 'features/singer_list/singer_list_page.dart';

// 路由配置
final routerProvider = Provider<GoRouter>((ref) {
  return GoRouter(
    initialLocation: '/home',
    routes: [
      GoRoute(
        path: '/login',
        builder: (context, state) => const AuthPage(),
      ),
      
      ShellRoute(
        builder: (context, state, child) {
          return AppShell(child: child);
        },
        routes: [
          GoRoute(
            path: '/home',
            builder: (context, state) => const HomePage(),
          ),
          GoRoute(
            path: '/search',
            builder: (context, state) => const SearchPage(),
          ),
          GoRoute(
            path: '/library',
            builder: (context, state) => const LibraryPage(),
          ),
          GoRoute(
            path: '/rankings',
            builder: (context, state) => const RankingPage(),
          ),
          GoRoute(
            path: '/radio',
            builder: (context, state) => const RadioPage(),
          ),
          GoRoute(
            path: '/singers',
            builder: (context, state) => const SingerListPage(),
          ),
          GoRoute(
            path: '/mvs',
            builder: (context, state) => const MvListPage(),
          ),
        ],
      ),
      
      GoRoute(
        path: '/player',
        builder: (context, state) => const PlayerPage(),
      ),
      GoRoute(
        path: '/playlist/:id',
        builder: (context, state) {
          final id = state.pathParameters['id']!;
          return PlaylistDetailPage(playlistId: id);
        },
      ),
      GoRoute(
        path: '/singer/:id',
        builder: (context, state) {
          final id = state.pathParameters['id']!;
          return SingerDetailPage(singerId: id);
        },
      ),
      GoRoute(
        path: '/album/:id',
        builder: (context, state) {
          final id = state.pathParameters['id']!;
          return AlbumDetailPage(albumId: id);
        },
      ),
      GoRoute(
        path: '/mv/:id',
        builder: (context, state) {
          final id = state.pathParameters['id']!;
          return MvPlayerPage(mvId: id);
        },
      ),
    ],
  );
});

// App入口
class MyApp extends ConsumerWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(routerProvider);
    
    return MaterialApp.router(
      title: 'Listen Stream',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.light,
      darkTheme: AppTheme.dark,
      themeMode: ThemeMode.dark, // 默认深色模式
      routerConfig: router,
    );
  }
}

// Shell布局（包含Mini Player和底部导航）
class AppShell extends StatelessWidget {
  final Widget child;
  
  const AppShell({super.key, required this.child});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          Expanded(child: child),
          const MiniPlayerBar(), // 常驻Mini Player
        ],
      ),
      bottomNavigationBar: BottomNavBar(),
    );
  }
}
```

---

## 7. 页面详细实现

### 7.1 登录页 (AuthPage)

**UI参考**: `design/client/login_page_mobile/code.html`

#### 核心样式要点：
- 渐变背景：`radial-gradient`从主色到深色
- Glass morphism效果的输入框
- Glow effect的logo
- 大字体标题和副标题

```dart
// lib/features/auth/auth_page.dart

import 'package:flutter/material.dart';
import '../../core/theme/app_colors.dart';
import '../../core/theme/app_radius.dart';
import '../../core/theme/app_spacing.dart';
import '../../core/theme/app_shadows.dart';

class AuthPage extends StatefulWidget {
  const AuthPage({super.key});

  @override
  State<AuthPage> createState() => _AuthPageState();
}

class _AuthPageState extends State<AuthPage> {
  final _phoneController = TextEditingController();
  final _codeController = TextEditingController();
  bool _isCodeSent = false;
  int _countdown = 60;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          gradient: RadialGradient(
            center: const Alignment(0, -0.3),
            radius: 1.2,
            colors: [
              AppColors.primary.withOpacity(0.15),
              AppColors.backgroundDark,
            ],
          ),
        ),
        child: SafeArea(
          child: Column(
            children: [
              // Header
              _buildHeader(),
              
              // Main Content
              Expanded(
                child: Center(
                  child: SingleChildScrollView(
                    padding: AppSpacing.symmetric(h: AppSpacing.lg),
                    child: _buildForm(),
                  ),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildHeader() {
    return Padding(
      padding: AppSpacing.all(AppSpacing.lg),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          IconButton(
            icon: const Icon(Icons.arrow_back_rounded),
            onPressed: () => Navigator.pop(context),
            style: IconButton.styleFrom(
              backgroundColor: Colors.white.withOpacity(0.1),
              minimumSize: const Size(48, 48),
            ),
          ),
          Row(
            children: [
              Container(
                padding: const EdgeInsets.all(8),
                decoration: BoxDecoration(
                  color: AppColors.primary,
                  borderRadius: AppRadius.large,
                  boxShadow: AppShadows.primaryGlow,
                ),
                child: const Icon(
                  Icons.graphic_eq_rounded,
                  color: Colors.white,
                  size: 20,
                ),
              ),
              const SizedBox(width: 8),
              Text(
                'Vibe',
                style: Theme.of(context).textTheme.headlineSmall?.copyWith(
                  fontWeight: FontWeight.w700,
                  color: Colors.white,
                ),
              ),
            ],
          ),
          const SizedBox(width: 48), // Spacer for symmetry
        ],
      ),
    );
  }

  Widget _buildForm() {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.center,
      mainAxisSize: MainAxisSize.min,
      children: [
        // Badge
        Container(
          padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
          decoration: BoxDecoration(
            color: AppColors.primary.withOpacity(0.1),
            border: Border.all(
              color: AppColors.primary.withOpacity(0.2),
            ),
            borderRadius: AppRadius.massive,
          ),
          child: Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(
                Icons.auto_awesome_rounded,
                size: 14,
                color: AppColors.primary,
              ),
              const SizedBox(width: 4),
              Text(
                'Experience Pure Sound',
                style: TextStyle(
                  color: AppColors.primary,
                  fontSize: 12,
                  fontWeight: FontWeight.w500,
                ),
              ),
            ],
          ),
        ),
        
        const SizedBox(height: 24),
        
        // Title
        RichText(
          textAlign: TextAlign.center,
          text: TextSpan(
            style: Theme.of(context).textTheme.displaySmall?.copyWith(
              color: Colors.white,
              fontWeight: FontWeight.w700,
              letterSpacing: -1,
              height: 1.1,
            ),
            children: [
              const TextSpan(text: 'Welcome\n'),
              TextSpan(
                text: 'back',
                style: TextStyle(color: AppColors.primary),
              ),
            ],
          ),
        ),
        
        const SizedBox(height: 16),
        
        // Subtitle
        Text(
          'Sign in to continue your musical\njourney through the sunset.',
          textAlign: TextAlign.center,
          style: Theme.of(context).textTheme.bodyLarge?.copyWith(
            color: const Color(0xFF94A3B8),
          ),
        ),
        
        const SizedBox(height: 48),
        
        // Phone Input
        _buildGlassInput(
          controller: _phoneController,
          hint: '+1 (555) 000-0000',
          label: 'Phone Number',
          icon: Icons.call_rounded,
        ),
        
        const SizedBox(height: 24),
        
        // Code Input
        Row(
          children: [
            Expanded(
              child: _buildGlassInput(
                controller: _codeController,
                hint: '000000',
                label: 'SMS Verification Code',
                icon: Icons.chat_bubble_rounded,
                letterSpacing: 8,
              ),
            ),
            const SizedBox(width: 8),
            _buildGetCodeButton(),
          ],
        ),
        
        const SizedBox(height: 48),
        
        // Login Button
        SizedBox(
          width: double.infinity,
          height: 64,
          child: ElevatedButton(
            onPressed: _handleLogin,
            style: ElevatedButton.styleFrom(
              backgroundColor: AppColors.primary,
              shape: RoundedRectangleBorder(
                borderRadius: AppRadius.extraLarge,
              ),
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                const Icon(Icons.arrow_forward_rounded),
                const SizedBox(width: 8),
                Text(
                  'Sign In',
                  style: TextStyle(
                    fontSize: 18,
                    fontWeight: FontWeight.w700,
                  ),
                ),
              ],
            ),
          ),
        ),
        
        const SizedBox(height: 24),
        
        // Terms
        Text(
          'By signing in, you agree to our',
          style: TextStyle(
            color: Colors.white.withOpacity(0.4),
            fontSize: 12,
          ),
        ),
        const SizedBox(height: 4),
        Text(
          'Terms of Service & Privacy Policy',
          style: TextStyle(
            color: AppColors.primary,
            fontSize: 12,
            fontWeight: FontWeight.w600,
          ),
        ),
      ],
    );
  }

  Widget _buildGlassInput({
    required TextEditingController controller,
    required String hint,
    required String label,
    required IconData icon,
    double letterSpacing = 0,
  }) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Padding(
          padding: const EdgeInsets.only(left: 4, bottom: 8),
          child: Text(
            label,
            style: TextStyle(
              color: const Color(0xFFCBD5E1),
              fontSize: 14,
              fontWeight: FontWeight.w500,
            ),
          ),
        ),
        Container(
          height: 64,
          decoration: BoxDecoration(
            color: const Color(0xFF2A1F1A).withOpacity(0.4),
            borderRadius: AppRadius.extraLarge,
            border: Border.all(
              color: const Color(0xFF64748B).withOpacity(0.5),
            ),
          ),
          child: TextField(
            controller: controller,
            style: TextStyle(
              color: Colors.white,
              letterSpacing: letterSpacing,
            ),
            decoration: InputDecoration(
              hintText: hint,
              hintStyle: TextStyle(
                color: const Color(0xFF64748B),
              ),
              prefixIcon: Icon(
                icon,
                color: const Color(0xFF64748B),
              ),
              border: InputBorder.none,
              contentPadding: const EdgeInsets.symmetric(horizontal: 16),
            ),
          ),
        ),
      ],
    );
  }

  Widget _buildGetCodeButton() {
    return Container(
      height: 64,
      padding: const EdgeInsets.symmetric(horizontal: 24),
      decoration: BoxDecoration(
        color: AppColors.primary.withOpacity(0.1),
        border: Border.all(
          color: AppColors.primary.withOpacity(0.3),
        ),
        borderRadius: AppRadius.extraLarge,
      ),
      child: Center(
        child: Text(
          _isCodeSent ? '$_countdown s' : 'Get Code',
          style: TextStyle(
            color: AppColors.primary,
            fontWeight: FontWeight.w600,
          ),
        ),
      ),
    );
  }

  void _handleLogin() {
    // TODO: Implement login logic
    print('Login pressed');
  }
}
```

### 7.2 首页 (HomePage)

**UI参考**: 
- Mobile: `design/client/home_page_mobile/code.html`
- Desktop: `design/client/desktop_home_page/code.html`

#### 核心组件：
1. **Hero Carousel** - 轮播Banner
2. **Horizontal Playlist Grid** - 横向滚动歌单
3. **Daily Recommend** - 每日推荐
4. **New Songs** - 新歌首发
5. **New Albums** - 新专辑

```dart
// lib/features/home/home_page.dart

import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../core/theme/app_colors.dart';
import '../../core/theme/app_radius.dart';
import '../../core/theme/app_spacing.dart';
import 'widgets/hero_carousel.dart';
import 'widgets/playlist_horizontal_list.dart';
import 'widgets/daily_recommend_card.dart';
import 'widgets/new_songs_list.dart';
import 'widgets/new_albums_list.dart';

class HomePage extends ConsumerWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Scaffold(
      body: CustomScrollView(
        slivers: [
          // App Bar
          _buildAppBar(context),
          
          // Hero Carousel
          SliverToBoxAdapter(
            child: Padding(
              padding: AppSpacing.all(AppSpacing.md),
              child: HeroCarousel(),
            ),
          ),
          
          // Recommended Playlists
          SliverToBoxAdapter(
            child: _buildSection(
              context,
              title: 'Recommended Playlists',
              onSeeAll: () {},
              child: PlaylistHorizontalList(),
            ),
          ),
          
          // Daily Recommend
          SliverToBoxAdapter(
            child: _buildSection(
              context,
              title: 'Daily Recommend',
              onSeeAll: () {},
              child: DailyRecommendCard(),
            ),
          ),
          
          // New Songs
          SliverToBoxAdapter(
            child: _buildSection(
              context,
              title: 'New Songs',
              onSeeAll: () {},
              child: NewSongsList(),
            ),
          ),
          
          // New Albums
          SliverToBoxAdapter(
            child: _buildSection(
              context,
              title: 'New Albums',
              onSeeAll: () {},
              child: NewAlbumsList(),
            ),
          ),
          
          // Bottom Padding (for Mini Player)
          SliverToBoxAdapter(
            child: SizedBox(height: 100),
          ),
        ],
      ),
    );
  }

  Widget _buildAppBar(BuildContext context) {
    return SliverAppBar(
      floating: true,
      snap: true,
      backgroundColor: AppColors.backgroundDark.withOpacity(0.8),
      flexibleSpace: ClipRRect(
        child: BackdropFilter(
          filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10),
          child: Container(
            color: Colors.transparent,
          ),
        ),
      ),
      title: Row(
        children: [
          Container(
            width: 40,
            height: 40,
            decoration: BoxDecoration(
              color: AppColors.primary,
              borderRadius: AppRadius.circular(12),
              boxShadow: [
                BoxShadow(
                  color: AppColors.primary.withOpacity(0.3),
                  blurRadius: 10,
                ),
              ],
            ),
            child: Icon(
              Icons.graphic_eq_rounded,
              color: Colors.white,
              size: 20,
            ),
          ),
          const SizedBox(width: 8),
          Text(
            'Symphony',
            style: TextStyle(
              fontSize: 20,
              fontWeight: FontWeight.w700,
              letterSpacing: -0.5,
            ),
          ),
        ],
      ),
      actions: [
        IconButton(
          icon: Icon(Icons.search_rounded),
          onPressed: () {},
        ),
        Padding(
          padding: const EdgeInsets.only(right: 16),
          child: CircleAvatar(
            radius: 20,
            backgroundColor: AppColors.primary.withOpacity(0.2),
            child: Icon(Icons.person_rounded, color: AppColors.primary),
          ),
        ),
      ],
    );
  }

  Widget _buildSection(
    BuildContext context, {
    required String title,
    required VoidCallback onSeeAll,
    required Widget child,
  }) {
    return Padding(
      padding: AppSpacing.symmetric(h: AppSpacing.md, v: AppSpacing.lg),
      child: Column(
        children: [
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              Text(
                title,
                style: Theme.of(context).textTheme.headlineMedium,
              ),
              TextButton(
                onPressed: onSeeAll,
                child: Text(
                  'See all',
                  style: TextStyle(
                    color: AppColors.primary,
                    fontWeight: FontWeight.w600,
                  ),
                ),
              ),
            ],
          ),
          const SizedBox(height: 16),
          child,
        ],
      ),
    );
  }
}
```

#### Hero Carousel组件

```dart
// lib/features/home/widgets/hero_carousel.dart

import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import '../../../core/theme/app_colors.dart';
import '../../../core/theme/app_radius.dart';

class HeroCarousel extends StatefulWidget {
  const HeroCarousel({super.key});

  @override
  State<HeroCarousel> createState() => _HeroCarouselState();
}

class _HeroCarouselState extends State<HeroCarousel> {
  int _current = 0;
  
  final List<Map<String, String>> _banners = [
    {
      'title': 'Golden Hour Sessions',
      'subtitle': 'Experience the intimate acoustic performance by Julianne Rose.',
      'tag': 'New Release',
      'image': 'https://picsum.photos/800/400?random=1',
    },
    {
      'title': 'Midnight Jazz',
      'subtitle': 'Smooth rhythms for late nights',
      'tag': 'Featured',
      'image': 'https://picsum.photos/800/400?random=2',
    },
  ];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        CarouselSlider.builder(
          itemCount: _banners.length,
          itemBuilder: (context, index, realIndex) {
            final banner = _banners[index];
            return _buildBannerCard(banner);
          },
          options: CarouselOptions(
            height: 320,
            viewportFraction: 1.0,
            autoPlay: true,
            autoPlayInterval: Duration(seconds: 5),
            onPageChanged: (index, reason) {
              setState(() => _current = index);
            },
          ),
        ),
        const SizedBox(height: 16),
        _buildIndicators(),
      ],
    );
  }

  Widget _buildBannerCard(Map<String, String> banner) {
    return Container(
      margin: const EdgeInsets.symmetric(horizontal: 4),
      decoration: BoxDecoration(
        borderRadius: AppRadius.large,
        boxShadow: [
          BoxShadow(
            color: Colors.black.withOpacity(0.2),
            blurRadius: 20,
            offset: Offset(0, 10),
          ),
        ],
      ),
      child: ClipRRect(
        borderRadius: AppRadius.large,
        child: Stack(
          fit: StackFit.expand,
          children: [
            // Background Image
            Image.network(
              banner['image']!,
              fit: BoxFit.cover,
            ),
            
            // Gradient Overlay
            Container(
              decoration: BoxDecoration(
                gradient: LinearGradient(
                  begin: Alignment.centerLeft,
                  end: Alignment.centerRight,
                  colors: [
                    AppColors.backgroundDark,
                    AppColors.backgroundDark.withOpacity(0.4),
                    Colors.transparent,
                  ],
                  stops: [0.0, 0.4, 1.0],
                ),
              ),
            ),
            
            // Content
            Padding(
              padding: const EdgeInsets.all(32),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                mainAxisAlignment: MainAxisAlignment.end,
                children: [
                  // Tag
                  Container(
                    padding: const EdgeInsets.symmetric(
                      horizontal: 12,
                      vertical: 4,
                    ),
                    decoration: BoxDecoration(
                      color: AppColors.primary.withOpacity(0.3),
                      border: Border.all(
                        color: AppColors.primary.withOpacity(0.4),
                      ),
                      borderRadius: BorderRadius.circular(20),
                    ),
                    child: Text(
                      banner['tag']!.toUpperCase(),
                      style: TextStyle(
                        color: AppColors.primary,
                        fontSize: 10,
                        fontWeight: FontWeight.w700,
                        letterSpacing: 1.5,
                      ),
                    ),
                  ),
                  const SizedBox(height: 16),
                  
                  // Title
                  Text(
                    banner['title']!,
                    style: TextStyle(
                      color: Colors.white,
                      fontSize: 40,
                      fontWeight: FontWeight.w700,
                      height: 1.1,
                      letterSpacing: -1,
                    ),
                  ),
                  const SizedBox(height: 8),
                  
                  // Subtitle
                  Text(
                    banner['subtitle']!,
                    style: TextStyle(
                      color: Color(0xFFCBD5E1),
                      fontSize: 18,
                    ),
                  ),
                  const SizedBox(height: 16),
                  
                  // Buttons
                  Row(
                    children: [
                      ElevatedButton.icon(
                        onPressed: () {},
                        icon: Icon(Icons.play_arrow_rounded),
                        label: Text('Listen Now'),
                        style: ElevatedButton.styleFrom(
                          backgroundColor: AppColors.primary,
                          padding: EdgeInsets.symmetric(
                            horizontal: 32,
                            vertical: 12,
                          ),
                        ),
                      ),
                      const SizedBox(width: 12),
                      OutlinedButton(
                        onPressed: () {},
                        child: Text('Details'),
                        style: OutlinedButton.styleFrom(
                          foregroundColor: Colors.white,
                          side: BorderSide(
                            color: Colors.white.withOpacity(0.1),
                          ),
                          backgroundColor: Colors.white.withOpacity(0.1),
                          padding: EdgeInsets.symmetric(
                            horizontal: 32,
                            vertical: 12,
                          ),
                        ),
                      ),
                    ],
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildIndicators() {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: _banners.asMap().entries.map((entry) {
        return Container(
          width: _current == entry.key ? 24 : 8,
          height: 8,
          margin: const EdgeInsets.symmetric(horizontal: 4),
          decoration: BoxDecoration(
            color: _current == entry.key
                ? AppColors.primary
                : Colors.white.withOpacity(0.3),
            borderRadius: BorderRadius.circular(4),
          ),
        );
      }).toList(),
    );
  }
}
```

---

### 7.3 搜索页 (SearchPage)

**UI参考**: 
- Mobile: `design/client/search_page_mobile/code.html`
- Desktop: `design/client/desktop_search_page/code.html`

核心功能：
- 热门搜索词展示
- 搜索历史
- Tab切换（歌曲/歌手/专辑/MV）
- 实时搜索建议

```dart
// lib/features/search/search_page.dart

import 'package:flutter/material.dart';
import '../../core/theme/app_colors.dart';
import '../../core/theme/app_radius.dart';
import '../../core/theme/app_spacing.dart';

class SearchPage extends StatefulWidget {
  const SearchPage({super.key});

  @override
  State<SearchPage> createState() => _SearchPageState();
}

class _SearchPageState extends State<SearchPage> with SingleTickerProviderStateMixin {
  final _searchController = TextEditingController();
  late TabController _tabController;
  bool _isSearching = false;
  
  final List<String> _hotSearches = [
    '周杰伦', '爱你', '夜曲', '稻香', '告白气球', '素颜'
  ];
  
  final List<String> _searchHistory = [
    '晴天', '告白气球'
  ];

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 4, vsync: this);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: _buildSearchBar(),
        titleSpacing: 0,
      ),
      body: _isSearching
          ? _buildSearchResults()
          : _buildSearchHome(),
    );
  }

  Widget _buildSearchBar() {
    return Container(
      height: 48,
      margin: const EdgeInsets.symmetric(horizontal: 16),
      decoration: BoxDecoration(
        color: AppColors.surfaceDark,
        borderRadius: AppRadius.extraLarge,
      ),
      child: TextField(
        controller: _searchController,
        autofocus: true,
        onChanged: (value) {
          setState(() {
            _isSearching = value.isNotEmpty;
          });
        },
        style: TextStyle(color: Colors.white),
        decoration: InputDecoration(
          hintText: 'Search songs, artists, albums...',
          hintStyle: TextStyle(
            color: Color(0xFF64748B),
          ),
          prefixIcon: Icon(
            Icons.search_rounded,
            color: Color(0xFF64748B),
          ),
          suffixIcon: _isSearching
              ? IconButton(
                  icon: Icon(Icons.clear_rounded),
                  onPressed: () {
                    _searchController.clear();
                    setState(() => _isSearching = false);
                  },
                )
              : null,
          border: InputBorder.none,
          contentPadding: EdgeInsets.symmetric(horizontal: 16),
        ),
      ),
    );
  }

  Widget _buildSearchHome() {
    return SingleChildScrollView(
      padding: AppSpacing.all(AppSpacing.lg),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          // Hot Searches
          Text(
            'Hot Searches',
            style: Theme.of(context).textTheme.headlineSmall,
          ),
          const SizedBox(height: 16),
          Wrap(
            spacing: 12,
            runSpacing: 12,
            children: _hotSearches.map((keyword) {
              return _buildKeywordChip(keyword);
            }).toList(),
          ),
          
          const SizedBox(height: 32),
          
          // Search History
          if (_searchHistory.isNotEmpty) ...[
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text(
                  'Recent Searches',
                  style: Theme.of(context).textTheme.headlineSmall,
                ),
                TextButton(
                  onPressed: () {
                    setState(() => _searchHistory.clear());
                  },
                  child: Text('Clear'),
                ),
              ],
            ),
            const SizedBox(height: 16),
            ..._searchHistory.map((keyword) {
              return ListTile(
                leading: Icon(Icons.history_rounded),
                title: Text(keyword),
                trailing: Icon(Icons.arrow_forward_rounded, size: 20),
                onTap: () {
                  _searchController.text = keyword;
                  setState(() => _isSearching = true);
                },
              );
            }).toList(),
          ],
        ],
      ),
    );
  }

  Widget _buildKeywordChip(String keyword) {
    return InkWell(
      onTap: () {
        _searchController.text = keyword;
        setState(() => _isSearching = true);
      },
      child: Container(
        padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 12),
        decoration: BoxDecoration(
          color: AppColors.primary.withOpacity(0.1),
          border: Border.all(
            color: AppColors.primary.withOpacity(0.2),
          ),
          borderRadius: AppRadius.circular(24),
        ),
        child: Text(
          keyword,
          style: TextStyle(
            color: AppColors.primary,
            fontWeight: FontWeight.w600,
          ),
        ),
      ),
    );
  }

  Widget _buildSearchResults() {
    return Column(
      children: [
        // Tab Bar
        TabBar(
          controller: _tabController,
          indicatorColor: AppColors.primary,
          labelColor: AppColors.primary,
          unselectedLabelColor: Color(0xFF64748B),
          tabs: [
            Tab(text: 'Songs'),
            Tab(text: 'Artists'),
            Tab(text: 'Albums'),
            Tab(text: 'MVs'),
          ],
        ),
        
        // Tab View
        Expanded(
          child: TabBarView(
            controller: _tabController,
            children: [
              _buildSongResults(),
              _buildArtistResults(),
              _buildAlbumResults(),
              _buildMvResults(),
            ],
          ),
        ),
      ],
    );
  }

  Widget _buildSongResults() {
    // TODO: Implement song search results
    return ListView.builder(
      itemCount: 10,
      itemBuilder: (context, index) {
        return ListTile(
          leading: ClipRRect(
            borderRadius: AppRadius.small,
            child: Image.network(
              'https://picsum.photos/48/48?random=$index',
              width: 48,
              height: 48,
              fit: BoxFit.cover,
            ),
          ),
          title: Text('Song Title $index'),
          subtitle: Text('Artist · Album'),
          trailing: IconButton(
            icon: Icon(Icons.more_vert_rounded),
            onPressed: () {},
          ),
        );
      },
    );
  }

  Widget _buildArtistResults() {
    return Center(child: Text('Artist Results'));
  }

  Widget _buildAlbumResults() {
    return Center(child: Text('Album Results'));
  }

  Widget _buildMvResults() {
    return Center(child: Text('MV Results'));
  }
}
```

---

### 7.4 音乐库 (LibraryPage)

**UI参考**: 
- Mobile: `design/client/library_page_mobile/code.html`
- Desktop: `design/client/desktop_library/code.html`

### 7.5 播放器页 (PlayerPage)

**UI参考**: 
- Mobile: `design/client/full_player_mobile/code.html`
- Desktop: `design/client/desktop_full_screen_player/code.html`
- TV: `design/client/tv_player_screen/code.html`

核心特性：
- 旋转专辑封面动画
- 实时歌词同步
- 进度条拖拽
- 播放控制按钮
- 模糊背景效果

```dart
// lib/features/player/player_page.dart

import 'dart:ui';
import 'package:flutter/material.dart';
import '../../core/theme/app_colors.dart';
import '../../core/theme/app_radius.dart';
import '../../core/theme/app_shadows.dart';
import 'widgets/rotating_album_art.dart';
import 'widgets/playback_controls.dart';
import 'widgets/progress_bar.dart';

class PlayerPage extends StatefulWidget {
  const PlayerPage({super.key});

  @override
  State<PlayerPage> createState() => _PlayerPageState();
}

class _PlayerPageState extends State<PlayerPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          gradient: RadialGradient(
            center: const Alignment(0, -0.3),
            radius: 1.5,
            colors: [
              AppColors.primary.withOpacity(0.15),
              AppColors.backgroundDark,
            ],
          ),
        ),
        child: SafeArea(
          child: Column(
            children: [
              // Top Navigation
              _buildTopBar(),
              
              // Scrollable Content
              Expanded(
                child: SingleChildScrollView(
                  child: Column(
                    children: [
                      const SizedBox(height: 32),
                      
                      // Rotating Album Art
                      RotatingAlbumArt(
                        imageUrl: 'https://picsum.photos/400/400?random=1',
                        isPlaying: true,
                      ),
                      
                      const SizedBox(height: 48),
                      
                      // Track Info
                      _buildTrackInfo(),
                      
                      const SizedBox(height: 32),
                      
                      // Lyrics
                      _buildLyrics(),
                      
                      const SizedBox(height: 32),
                    ],
                  ),
                ),
              ),
              
              // Bottom Controls
              _buildBottomControls(),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildTopBar() {
    return Padding(
      padding: const EdgeInsets.all(24),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          _buildGlassButton(
            icon: Icons.expand_more_rounded,
            onPressed: () => Navigator.pop(context),
          ),
          Column(
            children: [
              Text(
                'NOW PLAYING FROM',
                style: TextStyle(
                  fontSize: 10,
                  fontWeight: FontWeight.w700,
                  letterSpacing: 2,
                  color: AppColors.primary.withOpacity(0.8),
                ),
              ),
              const SizedBox(height: 4),
              Text(
                'Midnight City Sessions',
                style: TextStyle(
                  fontSize: 14,
                  fontWeight: FontWeight.w500,
                  color: Color(0xFFCBD5E1),
                ),
              ),
            ],
          ),
          _buildGlassButton(
            icon: Icons.more_vert_rounded,
            onPressed: () {},
          ),
        ],
      ),
    );
  }

  Widget _buildGlassButton({
    required IconData icon,
    required VoidCallback onPressed,
  }) {
    return Container(
      width: 48,
      height: 48,
      decoration: BoxDecoration(
        color: Color(0xFF1C1410).withOpacity(0.4),
        borderRadius: BorderRadius.circular(24),
        border: Border.all(
          color: AppColors.primary.withOpacity(0.1),
        ),
      ),
      child: ClipRRect(
        borderRadius: BorderRadius.circular(24),
        child: BackdropFilter(
          filter: ImageFilter.blur(sigmaX: 20, sigmaY: 20),
          child: IconButton(
            icon: Icon(icon),
            color: Color(0xFFF1F5F9),
            onPressed: onPressed,
          ),
        ),
      ),
    );
  }

  Widget _buildTrackInfo() {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 32),
      child: Column(
        children: [
          Text(
            'Midnight Serenade',
            style: TextStyle(
              fontSize: 32,
              fontWeight: FontWeight.w700,
              color: Colors.white,
              letterSpacing: -1,
              height: 1.1,
            ),
            textAlign: TextAlign.center,
          ),
          const SizedBox(height: 8),
          Text(
            'Neon Horizon',
            style: TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.w500,
              color: AppColors.primary,
            ),
          ),
        ],
      ),
    );
  }

  Widget _buildLyrics() {
    return Container(
      height: 128,
      padding: const EdgeInsets.symmetric(horizontal: 32),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text(
            'I see the light dancing in your eyes',
            style: TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.w500,
              color: Color(0xFF64748B),
            ),
            textAlign: TextAlign.center,
          ),
          const SizedBox(height: 16),
          Text(
            'Like a sunset painting the summer sky',
            style: TextStyle(
              fontSize: 24,
              fontWeight: FontWeight.w700,
              color: Colors.white,
              height: 1.2,
            ),
            textAlign: TextAlign.center,
          ),
          const SizedBox(height: 16),
          Text(
            'Tracing shadows on the pavement',
            style: TextStyle(
              fontSize: 18,
              fontWeight: FontWeight.w500,
              color: Color(0xFF64748B),
            ),
            textAlign: TextAlign.center,
          ),
        ],
      ),
    );
  }

  Widget _buildBottomControls() {
    return Container(
      padding: const EdgeInsets.all(24),
      decoration: BoxDecoration(
        color: Color(0xFF1C1410).withOpacity(0.4),
        border: Border(
          top: BorderSide(
            color: AppColors.primary.withOpacity(0.1),
          ),
        ),
      ),
      child: ClipRRect(
        child: BackdropFilter(
          filter: ImageFilter.blur(sigmaX: 20, sigmaY: 20),
          child: Column(
            children: [
              // Progress Bar
              CustomProgressBar(
                current: Duration(minutes: 1, seconds: 23),
                total: Duration(minutes: 4, seconds: 5),
                onChanged: (value) {},
              ),
              
              const SizedBox(height: 24),
              
              // Playback Controls
              PlaybackControls(
                isPlaying: true,
                onPlayPause: () {},
                onPrevious: () {},
                onNext: () {},
                isShuffle: false,
                isRepeat: false,
                onShuffle: () {},
                onRepeat: () {},
              ),
              
              const SizedBox(height: 16),
              
              // Bottom Actions
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: [
                  TextButton.icon(
                    icon: Icon(Icons.lyrics_rounded),
                    label: Text('Lyrics'),
                    onPressed: () {},
                  ),
                  TextButton.icon(
                    icon: Icon(Icons.queue_music_rounded),
                    label: Text('Queue'),
                    onPressed: () {},
                  ),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## 8. 通用组件实现

### 8.1 Glass Container

```dart
// lib/shared/widgets/glass_container.dart

import 'dart:ui';
import 'package:flutter/material.dart';

class GlassContainer extends StatelessWidget {
  final Widget child;
  final double borderRadius;
  final Color? color;
  final Color? borderColor;
  final double blur;

  const GlassContainer({
    super.key,
    required this.child,
    this.borderRadius = 16,
    this.color,
    this.borderColor,
    this.blur = 20,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      decoration: BoxDecoration(
        color: color ?? const Color(0xFF1C1410).withOpacity(0.4),
        borderRadius: BorderRadius.circular(borderRadius),
        border: Border.all(
          color: borderColor ?? Colors.white.withOpacity(0.1),
        ),
      ),
      child: ClipRRect(
        borderRadius: BorderRadius.circular(borderRadius),
        child: BackdropFilter(
          filter: ImageFilter.blur(sigmaX: blur, sigmaY: blur),
          child: child,
        ),
      ),
    );
  }
}
```

### 8.2 Song Tile

```dart
// lib/shared/widgets/song_tile.dart

import 'package:flutter/material.dart';
import '../../core/theme/app_colors.dart';
import '../../core/theme/app_radius.dart';

class SongTile extends StatelessWidget {
  final String title;
  final String artist;
  final String? album;
  final String? imageUrl;
  final String? duration;
  final bool isFavorite;
  final VoidCallback onTap;
  final VoidCallback? onFavorite;
  final VoidCallback? onMore;

  const SongTile({
    super.key,
    required this.title,
    required this.artist,
    this.album,
    this.imageUrl,
    this.duration,
    this.isFavorite = false,
    required this.onTap,
    this.onFavorite,
    this.onMore,
  });

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: onTap,
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
        child: Row(
          children: [
            // Album Cover
            ClipRRect(
              borderRadius: AppRadius.small,
              child: imageUrl != null
                  ? Image.network(
                      imageUrl!,
                      width: 56,
                      height: 56,
                      fit: BoxFit.cover,
                    )
                  : Container(
                      width: 56,
                      height: 56,
                      color: AppColors.surfaceDark,
                      child: Icon(
                        Icons.music_note_rounded,
                        color: AppColors.primary,
                      ),
                    ),
            ),
            
            const SizedBox(width: 12),
            
            // Song Info
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    title,
                    style: TextStyle(
                      fontSize: 16,
                      fontWeight: FontWeight.w600,
                      color: Colors.white,
                    ),
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                  ),
                  const SizedBox(height: 4),
                  Text(
                    album != null ? '$artist · $album' : artist,
                    style: TextStyle(
                      fontSize: 14,
                      color: Color(0xFF94A3B8),
                    ),
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                  ),
                ],
              ),
            ),
            
            // Duration
            if (duration != null) ...[
              Text(
                duration!,
                style: TextStyle(
                  fontSize: 14,
                  color: Color(0xFF64748B),
                ),
              ),
              const SizedBox(width: 12),
            ],
            
            // Favorite Button
            if (onFavorite != null)
              IconButton(
                icon: Icon(
                  isFavorite
                      ? Icons.favorite_rounded
                      : Icons.favorite_border_rounded,
                ),
                color: isFavorite ? AppColors.primary : Color(0xFF64748B),
                onPressed: onFavorite,
              ),
            
            // More Button
            if (onMore != null)
              IconButton(
                icon: Icon(Icons.more_vert_rounded),
                color: Color(0xFF64748B),
                onPressed: onMore,
              ),
          ],
        ),
      ),
    );
  }
}
```

### 8.3 Skeleton Loader

```dart
// lib/shared/widgets/skeleton_loader.dart

import 'package:flutter/material.dart';
import 'package:shimmer/shimmer.dart';

class SkeletonLoader extends StatelessWidget {
  final double? width;
  final double height;
  final double borderRadius;

  const SkeletonLoader({
    super.key,
    this.width,
    this.height = 16,
    this.borderRadius = 8,
  });

  @override
  Widget build(BuildContext context) {
    return Shimmer.fromColors(
      baseColor: const Color(0xFF2A1F1A),
      highlightColor: const Color(0xFF3A2F2A),
      child: Container(
        width: width,
        height: height,
        decoration: BoxDecoration(
          color: Colors.white,
          borderRadius: BorderRadius.circular(borderRadius),
        ),
      ),
    );
  }
}

class SongTileSkeleton extends StatelessWidget {
  const SongTileSkeleton({super.key});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
      child: Row(
        children: [
          SkeletonLoader(width: 56, height: 56, borderRadius: 8),
          const SizedBox(width: 12),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                SkeletonLoader(width: double.infinity, height: 16),
                const SizedBox(height: 8),
                SkeletonLoader(width: 120, height: 14),
              ],
            ),
          ),
          SkeletonLoader(width: 40, height: 14),
        ],
      ),
    );
  }
}
```

---

## 9. 核心功能实现

### 9.1 播放服务

```dart
// lib/core/player/playback_service.dart

import 'package:just_audio/just_audio.dart';
import 'package:audio_service/audio_service.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// Provider
final playbackServiceProvider = Provider<PlaybackService>((ref) {
  return PlaybackService();
});

class PlaybackService {
  final AudioPlayer _player = AudioPlayer();
  
  AudioPlayer get player => _player;
  
  Stream<PlayerState> get playerStateStream => _player.playerStateStream;
  Stream<Duration?> get positionStream => _player.positionStream;
  Stream<Duration?> get durationStream => _player.durationStream;
  
  // Play song
  Future<void> play(String url) async {
    try {
      await _player.setUrl(url);
      await _player.play();
    } catch (e) {
      print('Error playing song: $e');
    }
  }
  
  // Pause
  Future<void> pause() async {
    await _player.pause();
  }
  
  // Resume
  Future<void> resume() async {
    await _player.play();
  }
  
  // Stop
  Future<void> stop() async {
    await _player.stop();
  }
  
  // Seek
  Future<void> seek(Duration position) async {
    await _player.seek(position);
  }
  
  // Set volume
  Future<void> setVolume(double volume) async {
    await _player.setVolume(volume);
  }
  
  // Dispose
  void dispose() {
    _player.dispose();
  }
}
```

### 9.2 WebSocket管理

```dart
// lib/core/sync/ws_manager.dart

import 'dart:async';
import 'package:web_socket_channel/web_socket_channel.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

final wsManagerProvider = Provider<WsManager>((ref) {
  return WsManager();
});

class WsManager {
  WebSocketChannel? _channel;
  StreamSubscription? _subscription;
  Timer? _heartbeatTimer;
  
  final String wsUrl = 'wss://api.listenstream.com/ws';
  
  // Connect
  void connect(String token) {
    try {
      _channel = WebSocketChannel.connect(
        Uri.parse('$wsUrl?token=$token'),
      );
      
      _subscription = _channel!.stream.listen(
        _handleMessage,
        onError: _handleError,
        onDone: _handleDone,
      );
      
      // Start heartbeat
      _startHeartbeat();
    } catch (e) {
      print('WebSocket connection error: $e');
    }
  }
  
  // Send message
  void send(Map<String, dynamic> message) {
    if (_channel != null) {
      _channel!.sink.add(jsonEncode(message));
    }
  }
  
  // Handle incoming message
  void _handleMessage(dynamic message) {
    try {
      final data = jsonDecode(message);
      // TODO: Handle different message types
      print('Received: $data');
    } catch (e) {
      print('Error parsing message: $e');
    }
  }
  
  // Handle error
  void _handleError(error) {
    print('WebSocket error: $error');
    _reconnect();
  }
  
  // Handle connection closed
  void _handleDone() {
    print('WebSocket connection closed');
    _reconnect();
  }
  
  // Reconnect with exponential backoff
  void _reconnect() {
    Future.delayed(Duration(seconds: 3), () {
      // TODO: Implement reconnection logic
    });
  }
  
  // Heartbeat
  void _startHeartbeat() {
    _heartbeatTimer = Timer.periodic(Duration(seconds: 30), (timer) {
      send({'type': 'ping'});
    });
  }
  
  // Disconnect
  void disconnect() {
    _heartbeatTimer?.cancel();
    _subscription?.cancel();
    _channel?.sink.close();
  }
}
```

---

## 10. 平台适配

### 10.1 响应式布局

```dart
// lib/core/responsive/responsive_builder.dart

import 'package:flutter/material.dart';

enum DeviceType {
  mobile,
  tablet,
  desktop,
  tv,
}

class ResponsiveBuilder extends StatelessWidget {
  final Widget Function(BuildContext, DeviceType) builder;

  const ResponsiveBuilder({
    super.key,
    required this.builder,
  });

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        final deviceType = _getDeviceType(constraints.maxWidth);
        return builder(context, deviceType);
      },
    );
  }

  DeviceType _getDeviceType(double width) {
    if (width > 1280) return DeviceType.tv;
    if (width > 1024) return DeviceType.desktop;
    if (width > 600) return DeviceType.tablet;
    return DeviceType.mobile;
  }
}
```

### 10.2 TV适配

```dart
// lib/core/theme/tv_theme.dart

import 'package:flutter/material.dart';
import 'app_theme.dart';

class TvTheme {
  static ThemeData get dark => AppTheme.dark.copyWith(
    textTheme: AppTheme.dark.textTheme.copyWith(
      // Increase font sizes for TV
      displayLarge: AppTheme.dark.textTheme.displayLarge?.copyWith(
        fontSize: 72,
      ),
      displayMedium: AppTheme.dark.textTheme.displayMedium?.copyWith(
        fontSize: 60,
      ),
      displaySmall: AppTheme.dark.textTheme.displaySmall?.copyWith(
        fontSize: 48,
      ),
      headlineLarge: AppTheme.dark.textTheme.headlineLarge?.copyWith(
        fontSize: 42,
      ),
      headlineMedium: AppTheme.dark.textTheme.headlineMedium?.copyWith(
        fontSize: 36,
      ),
      bodyLarge: AppTheme.dark.textTheme.bodyLarge?.copyWith(
        fontSize: 24,
      ),
    ),
  );
}
```

---

## 11. 测试清单

### 11.1 功能测试
- [ ] 登录/登出流程
- [ ] 播放/暂停/上一首/下一首
- [ ] 搜索功能
- [ ] 收藏/取消收藏
- [ ] 创建/编辑/删除歌单
- [ ] WebSocket实时同步
- [ ] 离线缓存

### 11.2 UI测试
- [ ] 响应式布局（Mobile/Tablet/Desktop/TV）
- [ ] 深色/浅色主题切换
- [ ] 动画流畅性
- [ ] 图片加载和缓存
- [ ] 骨架屏展示

### 11.3 性能测试
- [ ] 长列表滚动性能
- [ ] 内存占用
- [ ] 电池消耗
- [ ] 网络请求优化

### 11.4 兼容性测试
- [ ] Android (5.0+)
- [ ] iOS (12.0+)
- [ ] macOS (10.14+)
- [ ] Windows (10+)
- [ ] Linux (Ubuntu 20.04+)
- [ ] Android TV

---

## 结语

本实施指南提供了Listen Stream客户end完整实现方案，严格遵循设计文档和UI效果图。所有样式、间距、颜色均与效果图保持一致。开发过程中建议：

1. 按模块依次实现，确保每个模块完整可用后再进行下一个
2. 持续进行代码审查和重构
3. 编写单元测试和集成测试
4. 定期与UI设计师对比效果图，确保像素级还原
5. 在真实设备上测试，尤其是TV平台

祝开发顺利！🎵
