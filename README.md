# BarrageScroll 评论滚动组件

一个用于 uni-app 的垂直滚动评论组件，支持循环播放、自定义样式和滚动速度。

## 项目结构

```
rotatex-barrage-scroll/
├── uni_modules/                          # uni_modules 插件目录
│   └── hb-barrage-scroll/                # 插件根目录
│       ├── package.json                  # 插件配置文件（必需）
│       ├── readme.md                     # 插件说明文档
│       ├── changelog.md                  # 更新日志
│       └── components/                   # 组件目录
│           └── hb-barrage-scroll/        # 组件文件夹
│               └── hb-barrage-scroll.vue # 组件文件
├── pages/                                # 示例页面
│   └── index/
│       └── index.vue                     # 示例页面
├── manifest.json                         # uni-app 配置
└── pages.json                            # 页面配置
```

## 快速开始

### 开发测试

1. 在 HBuilderX 中打开项目
2. 运行到浏览器或小程序进行测试
3. 查看 `pages/index/index.vue` 了解使用示例

### 发布到插件市场

1. 打开 HBuilderX
2. 右键点击 `uni_modules/hb-barrage-scroll` 目录
3. 选择 "发布到插件市场"
4. 按照提示填写插件信息并发布

### 打包分发

只需要打包 `uni_modules/hb-barrage-scroll/` 整个目录：

```bash
# 在项目根目录执行
cd uni_modules
zip -r hb-barrage-scroll.zip hb-barrage-scroll/
```

## 安装使用

### 从插件市场安装

1. 在 HBuilderX 中打开你的项目
2. 打开插件市场，搜索 "BarrageScroll" 或 "hb-barrage-scroll"
3. 点击安装到项目

### 手动安装

将 `uni_modules/hb-barrage-scroll` 目录复制到你项目的 `uni_modules` 目录下。

### 使用组件

在 `easycom` 模式下（uni-app 默认开启），无需手动引入，直接使用：

```vue
<template>
  <view>
    <hb-barrage-scroll 
      :barrageList="dataList" 
      :barrageScrollSpeed="2" 
      :barrageItemHeight="50" 
      :showAreaCount="5" 
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      dataList: [
        { id: 0, content: '效果好极了！' },
        { id: 1, content: '发货快 质量不错' }
      ]
    }
  }
}
</script>
```

## 详细文档

查看插件详细文档：[uni_modules/hb-barrage-scroll/readme.md](./uni_modules/hb-barrage-scroll/readme.md)

## 开发说明

### 修改组件

组件源文件位于：`uni_modules/hb-barrage-scroll/components/hb-barrage-scroll/hb-barrage-scroll.vue`

### 更新版本

1. 修改 `uni_modules/hb-barrage-scroll/package.json` 中的 `version` 字段
2. 在 `uni_modules/hb-barrage-scroll/changelog.md` 中添加更新日志
3. 重新发布到插件市场

## 特性

- 垂直向上滚动动画
- 循环播放评论列表
- 自定义滚动速度
- 自定义样式
- 自动文本截断
- 顶部渐变遮罩效果
- 响应式设计（rpx 单位）
- 自动清理定时器

## 支持平台

- H5
- 微信小程序
- Vue2

## 许可证

MIT

