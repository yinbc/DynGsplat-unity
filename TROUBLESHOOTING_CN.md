# 故障排查指南

## 问题：安装后没有渲染出动态高斯画面

### 根本原因

DynGsplat 依赖于 **Gsplat 子模块**。如果您在克隆仓库时没有使用 `--recursive` 参数，Gsplat 子模块不会被自动下载，导致渲染失败。

### 解决方案

在项目根目录运行以下命令初始化并更新子模块：

```bash
git submodule update --init --recursive
```

执行成功后，您应该看到类似以下输出：
```
Submodule path 'Gsplat': checked out '0f1cdd28c212badf6eb9bcdea2964d590ae40beb'
```

### 验证修复

检查 `Gsplat/` 目录是否包含文件：
```bash
ls -la Gsplat/
```

您应该看到 `README.md`, `package.json`, `Runtime/` 等文件和目录。

---

## Unity 项目设置检查清单

在 Gsplat 子模块正确安装后，还需要确保以下 Unity 设置正确：

### 1. 图形 API 设置 ✓

**必须使用支持的图形 API**（Gsplat 需要 wave/subgroup 操作支持）：

- **Windows**:
  - 打开 `Edit > Project Settings > Player > Other Settings`
  - 取消勾选 `Auto Graphics API for Windows`
  - 在 `Graphics APIs for Windows` 列表中添加 `Vulkan` 或 `Direct3D12`
  - 移除其他选项
  - **重启 Unity 以应用更改**

- **Android**:
  - 设置 Graphics API 为 Vulkan
  - 取消勾选 `Player > Settings for Android > Other Settings > Vulkan Settings > Apply display rotation during rendering`

### 2. 渲染管线设置 ✓

根据您使用的渲染管线进行配置：

- **Built-in Render Pipeline (BiRP)**: 无需额外设置

- **URP**:
  - 找到项目使用的 `Universal Renderer Data`
  - 点击 `Add Renderer Feature` 按钮
  - 选择 `Gsplat URP Feature`
  - **Unity 6 或更高版本**: 必须关闭 URP 设置中的 Render Graph "Compatibility Mode"！

- **HDRP**:
  - 在场景中添加 `Custom Pass` Volume 对象
  - 添加 `Gsplat HDRP Pass` 条目
  - 将 Injection Point 设置为 `Before Transparent`

### 3. 色彩空间设置 ⚠️

**重要**: 大多数 3DGS 资源是在 Gamma 空间中训练的。

- **推荐**: 设置项目色彩空间为 `Gamma`
  - `Edit > Project Settings > Player > Other Settings > Rendering > Color Space` 设为 `Gamma`
  - 注意: HDRP 不支持 Gamma 模式

- **如果必须使用 Linear 色彩空间**:
  - 选项 1 (推荐): 使用线性空间图像重新训练 3DGS 资源
  - 选项 2 (质量降低): 在 DynGsplatRenderer 组件中启用 `Gamma To Linear` 选项
  - 选项 3: 考虑使用 [aras-p/UnityGaussianSplatting](https://github.com/aras-p/UnityGaussianSplatting)

### 4. Addressables 设置 ✓

DynGsplat 依赖于 Unity 的 Addressables 包：

- 打开 `Window > Asset Management > Addressables > Groups`
- 如果提示，点击 "Create Addressables Settings" 完成初始配置
- 确保 `DynGsplat Assets` 组的 Bundle Mode 设置为 `Pack Separately`（新版本会自动设置）

### 5. 导入和使用资源 ✓

1. **导入 .dgs 文件**:
   - 将包含 `.dgs` 文件的文件夹复制或拖放到 Unity 项目的 `Assets` 文件夹中（除了 `Resources` 文件夹）
   - `.dgs` 文件会被自动导入为 `Dyn Gsplat Asset`
   - `.dgsblk` 文件会被导入为 `Dyn Gsplat Block Assets`

2. **添加渲染器**:
   - 在场景中创建新的 `Game Object`
   - 添加 `Dyn Gsplat Renderer` 组件
   - 将 `Asset Ref` 字段指向导入的 `Dyn Gsplat Asset`
   - 配置选项：
     - `Async Loading`: 异步加载开关
     - `Streaming`: 启用时最多占用两个块的内存
     - `Is Playing`: 播放/暂停
     - `Gamma To Linear`: 色彩空间转换（如果需要）

---

## 推荐的完整安装步骤

```bash
# 1. 克隆仓库（包含子模块）
git clone --recursive https://github.com/HiFi-Human/DynGsplat-unity.git

# 或者如果已经克隆但缺少子模块
cd DynGsplat-unity
git submodule update --init --recursive

# 2. 在 Unity 中打开项目

# 3. 设置图形 API (Windows 示例)
#    Edit > Project Settings > Player > Other Settings
#    取消 Auto Graphics API，添加 Vulkan 或 Direct3D12

# 4. 根据渲染管线配置 Gsplat 功能
#    - URP: 添加 Gsplat URP Feature
#    - HDRP: 添加 Gsplat HDRP Pass

# 5. 配置 Addressables
#    Window > Asset Management > Addressables > Groups
#    创建 Addressables Settings

# 6. 导入 .dgs 资源到 Assets 文件夹

# 7. 创建 GameObject 并添加 Dyn Gsplat Renderer 组件
```

---

## 仍然无法渲染？

检查以下内容：

1. **Console 错误**: 查看 Unity Console 是否有错误消息
2. **图形 API**: 确认正在使用 Vulkan 或 Direct3D12
3. **相机设置**: 确保场景中有活动的相机
4. **Layer 设置**: 检查 GameObject 的 Layer 是否被相机的 Culling Mask 包含
5. **资源完整性**: 确认 `.dgs` 文件及其 `Data/` 文件夹都已正确导入

如需更多帮助，请访问：
- [Gsplat 文档](https://github.com/wuyize25/gsplat-unity)
- [DynGsplat Issues](https://github.com/HiFi-Human/DynGsplat-unity/issues)
