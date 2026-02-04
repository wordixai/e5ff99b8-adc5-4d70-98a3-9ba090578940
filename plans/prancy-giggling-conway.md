# AI 虚拟试衣应用 - 实现计划

## 产品概述

一款时尚现代风格的 AI 虚拟试衣应用，用户上传照片后选择衣服，AI 自动生成穿着效果。

## 用户流程

```
首页 → 上传照片 → 选择衣服 → AI处理(等待) → 查看结果 → 下载/分享
```

## 核心功能

| 功能 | 描述 |
|------|------|
| 📷 照片上传 | 拖拽上传或拍照，支持裁剪调整 |
| 👗 衣服选择 | 预设服装库 + 自定义上传衣服图片 |
| 🤖 AI换衣 | 调用 Replicate IDM-VTON 模型生成效果 |
| 🔄 对比查看 | 前后对比滑块，支持缩放 |
| 💾 结果保存 | 下载高清图片 |

## AI 服务方案

**推荐: Replicate + IDM-VTON 模型**
- 按次付费 (~$0.05-0.15/次)
- 处理时间: 15-45秒
- 高质量输出 (1024x1024)
- 通过 Supabase Edge Function 调用，保护 API Key

## 设计风格

**时尚现代风格**
- 渐变色: 玫瑰粉 → 紫罗兰 → 深蓝
- 玻璃拟态卡片效果
- 流畅的 Framer Motion 动画
- 奢华金色点缀

## 文件结构

```
src/
├── pages/
│   ├── Index.tsx          # 首页(落地页)
│   └── TryOn.tsx          # 试衣主页面
├── components/
│   ├── tryon/
│   │   ├── PhotoUploader.tsx    # 照片上传
│   │   ├── GarmentSelector.tsx  # 衣服选择
│   │   ├── ProcessingView.tsx   # 处理等待
│   │   ├── ResultViewer.tsx     # 结果展示
│   │   └── ComparisonSlider.tsx # 对比滑块
│   ├── layout/
│   │   └── Header.tsx           # 导航头部
│   └── shared/
│       ├── GlassCard.tsx        # 玻璃卡片
│       └── GradientButton.tsx   # 渐变按钮
├── stores/
│   └── tryOnStore.ts      # Zustand 状态管理
├── hooks/
│   ├── useTryOn.ts        # AI调用 hook
│   └── useImageUpload.ts  # 图片上传 hook
└── lib/
    └── animations.ts      # 动画配置

supabase/functions/
├── tryon-generate/        # 发起AI生成
└── tryon-status/          # 查询生成状态
```

## 实现步骤

### 阶段1: 设计系统
1. 更新 `index.css` - 添加时尚配色、渐变、玻璃效果变量
2. 更新 `tailwind.config.ts` - 扩展颜色、动画配置

### 阶段2: 基础组件
3. 创建 `GlassCard` - 玻璃拟态卡片
4. 创建 `GradientButton` - 渐变按钮
5. 创建 `Header` - 顶部导航

### 阶段3: 核心功能组件
6. 创建 `PhotoUploader` - 拖拽上传 + 预览
7. 创建 `GarmentSelector` - 衣服选择网格
8. 创建 `ProcessingView` - 加载动画 + 进度
9. 创建 `ComparisonSlider` - 前后对比
10. 创建 `ResultViewer` - 结果展示 + 下载

### 阶段4: 状态管理
11. 创建 `tryOnStore.ts` - Zustand 全局状态
12. 创建 `useTryOn.ts` - React Query API调用

### 阶段5: 后端集成
13. 启用 Supabase 集成
14. 创建 Edge Function `tryon-generate`
15. 创建 Edge Function `tryon-status`
16. 配置 `REPLICATE_API_TOKEN`

### 阶段6: 页面整合
17. 更新 `Index.tsx` - 时尚落地页
18. 创建 `TryOn.tsx` - 主试衣流程页面
19. 更新路由配置

## 关键技术点

- **图片处理**: 客户端压缩到 1024x1024，上传至 Supabase Storage
- **API轮询**: React Query 每2秒查询生成状态
- **错误处理**: Toast 提示 + 重试机制
- **响应式**: 移动端使用 Drawer 导航

## 验证方式

1. 上传一张人物照片
2. 从预设衣服中选择一件
3. 点击生成，等待 AI 处理
4. 查看生成结果，测试对比滑块
5. 下载结果图片
