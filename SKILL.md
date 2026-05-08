---
name: ui-component
description: |
  UI 组件库开发指南。用于创建新组件、编写组件文档和示例。当用户要求"创建一个组件"、"添加新组件"或"实现 xxx 组件"时使用此 Skill。
  重要：在开始开发前，需要了解项目的技术栈和现有组件模式。
metadata:
  trigger: 创建 UI 组件、添加新组件、实现 React UI 组件、组件库开发
  source: 基于 UI 组件库开发最佳实践整理
---

# UI 组件库开发 Skill

本 Skill 提供创建新 UI 组件的完整规范和流程，适用于 React + TypeScript 的现代化 UI 组件库项目。

## 项目结构

通用 React UI 组件库项目结构：

### 技术栈（示例）
- **框架**: React 18+
- **语言**: TypeScript 5.3+
- **构建工具**: Vite 4.5+
- **样式**: Less / CSS Modules / Tailwind CSS
- **文档**: VitePress / Storybook
- **图标库**: @icon-park/react / lucide-react
- **工具库**: classnames / clsx

### 关键路径
```
ComponentLibrary/
├── src/
│   ├── index.ts                    # 主入口，导出所有组件
│   ├── demo.tsx                    # 演示页面入口（重要！）
│   ├── components/                 # 组件目录
│   │   └── ComponentName/          # 单个组件目录
│   │       ├── index.tsx           # 组件主文件
│   │       ├── style.less          # 组件样式
│   │       └── type.ts             # 类型定义（可选）
│   ├── styles/
│   │   ├── variables.less          # LESS 设计变量
│   │   └── global.less             # 全局样式
│   ├── theme/                      # 主题配置
│   │   ├── index.ts                # 主题入口
│   │   └── types.ts                # 主题类型定义
│   └── docs/
│       ├── components/             # 组件文档
│       │   └── component-name.md   # 组件文档文件
│       └── .vitepress/
│           └── config.ts           # 文档配置（侧边栏）
├── examples/                       # 示例代码目录
│   ├── DemoContainer/             # 演示容器组件（重要！）
│   │   └── index.tsx               # DemoContainer 主文件
│   └── ComponentName/
│       ├── Basic.tsx               # 基础示例
│       ├── codes.ts                # 示例代码字符串（重要！）
│       └── ...                     # 其他示例文件
└── package.json
```

### 路径引用规范（必须遵守！）

**重要**：路径引用必须根据文件的实际位置计算：

| 文件位置 | 引用目标 | 正确路径 | 错误路径 |
|---------|---------|---------|---------|
| `src/demo.tsx` | Button 组件 | `./components/Button` | `./src/components/Button` |
| `src/demo.tsx` | examples 目录 | `../examples/DemoContainer` | `./examples/DemoContainer` |
| `src/demo.tsx` | codes.ts | `../examples/Button/codes` | `./examples/Button/codes` |
| `examples/Button/Basic.tsx` | Button 组件 | `../../src/components/Button` | `../src/components/Button` |

**计算方法**：
- 从当前文件位置向上（`..`）或向下（`/`）计算目录层级
- `src/demo.tsx` → `../examples/` = examples 目录
- `src/demo.tsx` → `./components/` = src/components 目录

## 组件开发流程

当用户要求创建一个新组件时，按以下步骤执行：

### 步骤 0: 了解项目上下文

在开始创建组件之前，需要了解以下信息：

#### 1. 查看项目技术栈和配置

根据项目实际情况，了解：

- **样式方案**：Less / CSS Modules / Tailwind CSS / Styled Components
- **主题系统**：是否使用 CSS 变量、主题 Provider 等
- **设计变量**：颜色、字体、间距等基础变量

#### 2. 查看现有组件实现

选择 2-3 个相似的现有组件作为参考，学习它们的实现模式：

**基础组件参考：**
- **Button** - 学习主题变量应用、尺寸适配、状态管理
- **Icon** - 学习简单的展示型组件
- **Space** - 学习布局类组件

**复杂组件参考：**
- **Typography** - 学习组合式组件、子组件设计
- **Tooltip / Popover** - 学习浮层组件、Portal 渲染

**重点关注：**
1. **主题变量应用模式**
   ```tsx
   // 主题变量应用示例
   const theme = useTheme();
   const componentTheme = useComponentTheme('ComponentName');

   const styles: React.CSSProperties = {
     '--comp-border-radius': `${componentTheme?.borderRadius ?? theme?.borderRadius ?? 6}px`,
   };
   ```

2. **CSS 变量命名规范**
   - 全局变量：`--{prefix}-{variable-name}`（如 `--comp-primary-color`）
   - 组件变量：`--{prefix}-{component}-{variable}`（如 `--comp-button-color-primary`）
   - 尺寸变量：根据尺寸添加后缀（如 `--comp-button-height-large`）

3. **样式优先级规则**
   - 组件级配置 > 全局主题配置 > CSS 默认值 > 样式默认值
   - 使用 CSS 变量回退机制实现

4. **组件结构设计**
   - 主组件 + 子组件的组合模式
   - Props 接口设计规范
   - 类名命名规范（BEM / Utility）

#### 3. 确定类名前缀

根据项目现有组件的命名规范确定类名前缀：

| 方案 | 前缀 | 示例 |
|------|------|------|
| 方案 A | `comp-` | `.comp-button`, `.comp-button-primary` |
| 方案 B | `lib-` | `.lib-button`, `.lib-button-primary` |
| 方案 C | `ui-` | `.ui-button`, `.ui-button-primary` |
| 方案 D | 项目缩写 | `.soui-button`, `.soui-button-primary` |

**如果没有现有规范**，使用 `comp-` 作为默认前缀。

#### 4. 主题集成检查清单

在设计新组件时，必须考虑以下主题相关的问题：

**✅ 必须支持的配置：**
- [ ] 圆角配置（borderRadius）
- [ ] 字体大小配置（fontSize）
- [ ] 主色配置（primaryColor）
- [ ] 悬停/激活状态颜色（hover/active colors）
- [ ] 控件高度配置（controlHeight）

**✅ 样式实现要求：**
- [ ] 使用 CSS 变量而非硬编码颜色值
- [ ] 支持全局主题和组件级主题两种配置方式
- [ ] 提供合理的默认值
- [ ] 正确处理配置优先级

**✅ TypeScript 类型定义：**
- [ ] 导出完整的 Props 类型
- [ ] 为枚举类型添加 JSDoc 注释
- [ ] 继承原生 HTML 属性

**示例：主题集成的完整流程**

```tsx
// 1. 在组件中获取主题配置
const theme = useTheme?.();
const componentTheme = useComponentTheme?.('ComponentName');

// 2. 计算最终值（组件级优先，否则使用全局配置）
const borderRadiusValue = componentTheme?.borderRadius ?? theme?.borderRadius ?? 6;
const fontSizeValue = componentTheme?.fontSize ?? theme?.fontSize ?? 14;

// 3. 应用到样式
const componentStyle: React.CSSProperties = {
  ...(componentTheme?.primaryColor ? {
    '--comp-component-primary': componentTheme.primaryColor,
  } : {}),
  ...(borderRadiusValue && {
    '--comp-component-border-radius': `${borderRadiusValue}px`,
  }),
  ...(fontSizeValue && {
    '--comp-component-font-size': `${fontSizeValue}px`,
  }),
} as React.CSSProperties;

// 4. 在样式中使用 CSS 变量
// style.less
.comp-component {
  --comp-component-primary: var(--comp-primary-color, #1677ff);
  --comp-component-border-radius: 6px;

  border-radius: var(--comp-component-border-radius);
  color: var(--comp-component-primary);
}
```

### 步骤 1: 创建组件文件

#### 1.1 创建组件目录

```bash
mkdir -p ComponentLibrary/src/components/ComponentName
```

#### 1.2 创建组件主文件 `index.tsx`

**标准组件模板：**

```tsx
import React from 'react';
import classNames from 'classnames';
import './style.less';

// ==================== Types ====================

export interface ComponentProps {
  /** 属性说明 */
  propName?: Type;
}

// ==================== Sub-components (如有) ====================

export interface SubComponentProps {
  /** 子组件属性说明 */
  subProp?: Type;
}

export const SubComponent: React.FC<SubComponentProps> = ({ ... }) => {
  return <div>...</div>;
};

// ==================== Main Component ====================

const Component: React.FC<ComponentProps & React.HTMLAttributes<HTMLElement>> = ({
  prop1 = defaultValue,
  className,
  style,
  children,
  ...props
}) => {
  // 内部逻辑

  const componentClassName = classNames(
    'comp-component',
    `comp-component-variant`,
    {
      'comp-component-modifier': condition,
    },
    className
  );

  return (
    <div className={componentClassName} style={style} {...props}>
      {children}
    </div>
  );
};

// 附加子组件（如有）
Component.SubComponent = SubComponent;

export default Component;
```

**关键规范：**
1. 所有类名前缀统一（使用项目规范的前缀，如 `comp-`）
2. 使用 `classNames` 或 `clsx` 库处理条件类名
3. Props 接口继承原生 HTML 属性（使用 `Omit` 排除冲突属性）
4. 支持 JSDoc 注释（`/** 说明 */`）
5. 通过 `Component.SubComponent = SubComponent` 语法附加子组件
6. 解构 props 时设置默认值

#### 1.3 创建样式文件

**Less 样式模板：**

```less
// 如果项目使用 Less
@import '../../../styles/variables.less';  // 根据项目结构调整路径

// Keyframes（如有动画）
@keyframes comp-animation-name {
  from { ... }
  to { ... }
}

// Mixins（如有复用样式）
.mixin-name(@param) { ... }

// 主类名
.comp-component {
  // 基础样式
  color: @text-color;
  font-size: @font-size-base;

  // 变体
  &-variant1 { ... }
  &-variant2 { ... }

  // 状态
  &-disabled { ... }
  &-loading { ... }

  // 子元素
  &-inner { ... }
  &-content { ... }

  // 修饰符
  &--large { ... }
  &--small { ... }
}
```

**CSS Modules 样式模板：**

```css
/* style.module.css */
.component {
  /* 基础样式 */
  composes: variables from '../../../styles/variables.css';
  color: var(--comp-text-color);
  font-size: var(--comp-font-size);

  /* 变体 */
  &Variant1 { ... }
  &Variant2 { ... }

  /* 状态 */
  &Disabled { ... }
  &Loading { ... }

  /* 子元素 */
  &Inner { ... }
  &Content { ... }
}
```

**关键规范：**
1. 使用项目指定的样式方案
2. 使用 BEM 或 CSS Modules 命名规范
3. 使用 CSS 变量支持主题定制
4. 过渡动画使用项目统一的过渡变量

### 步骤 2: 导出组件

在 `src/index.ts` 中添加导出：

```typescript
// ComponentName Component
export { default as ComponentName } from './components/ComponentName';
export type { ComponentNameProps, SubComponentProps } from './components/ComponentName';
```

### 步骤 3: 创建组件文档

#### 3.1 创建文档文件

**标准文档模板：**

```markdown
# ComponentName 中文名称

简短描述组件用途。

## 何时使用

- 使用场景1
- 使用场景2
- 使用场景3

## 代码演示

### 基础用法

示例说明文字。

\```tsx
import { ComponentName } from 'your-ui-library';

export default () => (
  <ComponentName prop="value">内容</ComponentName>
);
\```

### 另一个示例

更多示例说明。

\```tsx
import { ComponentName } from 'your-ui-library';

export default () => (
  <ComponentName variant="secondary">内容</ComponentName>
);
\```

## API

### 属性

| 参数 | 说明 | 类型 | 默认值 | 版本 |
|------|------|------|--------|------|
| prop1 | 属性说明 | `type` | `default` | - |
| prop2 | 属性说明 | `type` | `default` | - |

### 事件

| 事件名 | 说明 | 类型 |
|--------|------|------|
| onClick | 点击事件 | `(e: Event) => void` |

## 设计原则

### ✅ 推荐用法

\```tsx
// 好的示例
<ComponentName prop="value" />
\```

### ❌ 避免使用

\```tsx
// 不好的示例
<ComponentName invalidProp="value" />
\```

## 无障碍访问

组件遵循 WAI-ARIA 规范的说明。

## FAQ

### 常见问题1？

解答...

### 常见问题2？

解答...

## 相关资源

- [Related Component](/components/related)
```

**文档要点：**
1. 标题格式：`# ComponentName 中文名称`
2. 必须有"何时使用"章节
3. 代码演示要有说明文字
4. API 表格要完整
5. 包含设计原则（推荐/避免）
6. 包含无障碍访问说明
7. 包含 FAQ
8. 链接到相关组件

#### 3.2 更新侧边栏配置

根据项目文档配置更新侧边栏：

```typescript
function sidebarComponents() {
  return [
    {
      text: '基础组件',  // 选择合适的分组
      collapsed: false,
      items: [
        // ... 现有组件
        { text: 'ComponentName 中文名', link: 'component-name' },
      ],
    },
  ]
}
```

### 步骤 4: 创建示例代码

#### 4.1 创建示例目录

```bash
mkdir -p ComponentLibrary/examples/ComponentName
```

#### 4.2 创建示例文件

每个示例是一个独立的 `.tsx` 文件：

```tsx
// examples/ComponentName/Basic.tsx
import React from 'react';
import ComponentName from '../../src/components/ComponentName';
import Space from '../../src/components/Space';

const Basic: React.FC = () => {
  return (
    <Space wrap>
      <ComponentName>内容</ComponentName>
    </Space>
  );
};

export default Basic;
```

**常见示例类型：**
- `Basic.tsx` - 基础用法
- `Size.tsx` - 不同尺寸
- `Status.tsx` - 不同状态
- `Variant.tsx` - 不同变体
- `Advanced.tsx` - 高级用法

#### 4.3 创建 codes.ts

```typescript
// examples/ComponentName/codes.ts

export const basicCode = `<ComponentName>
  直接写内容，不要用变量
</ComponentName>`;

export const sizeCode = `<ComponentName size="small">小</ComponentName>
<ComponentName size="middle">中</ComponentName>
<ComponentName size="large">大</ComponentName>`;

// ... 其他示例代码字符串
```

**codes.ts 规范：**
1. 每个示例对应一个导出的字符串常量
2. 命名格式：`{exampleName}Code`
3. 字符串内容是可直接运行的 JSX 代码
4. **必须与实际演示内容保持同步！**
5. 所有示例都要有对应的 code

### 步骤 5: 创建/更新 DemoContainer

**重要**：DemoContainer 必须支持 `children` 渲染，否则页面会空白！

#### DemoContainer 标准模板

```tsx
// examples/DemoContainer/index.tsx
import React from 'react';

interface DemoContainerProps {
  title: string;
  description?: string;
  code: string;
  children?: React.ReactNode;  // 关键：必须支持 children！
}

const DemoContainer: React.FC<DemoContainerProps> = ({ 
  title, 
  description, 
  code, 
  children 
}) => {
  return (
    <div style={{ marginBottom: 24 }}>
      <h4 style={{ margin: '16px 0 8px', fontSize: 14 }}>{title}</h4>
      {description && (
        <p style={{ margin: '0 0 12px', color: '#666', fontSize: 13 }}>{description}</p>
      )}
      {/* 关键：渲染 children 作为预览 */}
      <div style={{ 
        padding: 24, 
        border: '1px solid #d9d9d9', 
        borderRadius: 6,
        marginBottom: 8,
        display: 'flex',
        flexWrap: 'wrap',
        gap: 12,
        alignItems: 'center'
      }}>
        {children}
      </div>
      <pre style={{ 
        margin: 0, 
        padding: 12, 
        background: '#f5f5f5', 
        borderRadius: 6,
        fontSize: 12,
        overflow: 'auto'
      }}>
        <code>{code}</code>
      </pre>
    </div>
  );
};

export default DemoContainer;
```

### 步骤 6: 更新演示页面

#### 6.1 完整的 demo.tsx 模板

**重要**：必须包含 React 挂载代码和正确的路径引用！

```tsx
// src/demo.tsx
import React from 'react';
import { createRoot } from 'react-dom/client';  // 关键：必须有挂载代码！
import { Button } from './index';  // 引用 src/components 中的组件
import DemoContainer from '../examples/DemoContainer';  // 路径：../examples/
import * as buttonCodes from '../examples/Button/codes';  // 路径：../examples/

const App: React.FC = () => {
  return (
    <div style={{ padding: 24, maxWidth: 800, margin: '0 auto' }}>
      <h1 style={{ marginBottom: 24 }}>UI Component Library</h1>

      {/* ComponentName 组件演示 */}
      <section style={{ marginBottom: 48 }}>
        <h2 style={{ marginBottom: 24, paddingBottom: 12, borderBottom: '2px solid #1677ff' }}>
          ComponentName 中文名称
        </h2>

        {/* 关键：DemoContainer 必须包含 children */}
        <DemoContainer
          title="基础用法"
          description="示例说明文字。"
          code={componentCodes.basicCode}
        >
          <ComponentName>预览内容</ComponentName>
          <ComponentName type="primary">Primary</ComponentName>
        </DemoContainer>

        <DemoContainer
          title="尺寸"
          description="不同尺寸的按钮。"
          code={componentCodes.sizeCode}
        >
          <ComponentName size="large">Large</ComponentName>
          <ComponentName size="middle">Middle</ComponentName>
          <ComponentName size="small">Small</ComponentName>
        </DemoContainer>
      </section>
    </div>
  );
};

// 关键：必须有挂载代码！
const container = document.getElementById('root');
if (container) {
  const root = createRoot(container);
  root.render(<App />);
}
```

#### 6.2 路径引用规则

| demo.tsx 位置 | 引用目标 | 正确路径 | 错误示例 |
|---------------|---------|---------|---------|
| `src/demo.tsx` | src/index.ts | `./index` | `./src/index` |
| `src/demo.tsx` | Button 组件 | `./components/Button` | 错误 |
| `src/demo.tsx` | DemoContainer | `../examples/DemoContainer` | `./examples/DemoContainer` |
| `src/demo.tsx` | codes.ts | `../examples/Button/codes` | `./examples/Button/codes` |

### 步骤 7: 丰富文档内容

在创建基础文档后，建议添加更多实用示例以提升文档质量：

#### 7.1 添加高级用法示例

在文档的"代码演示"部分添加更多场景：

- **多行文本** - 展示如何处理长文本
- **富文本内容** - 展示如何在 title 中使用 HTML 元素
- **禁用状态处理** - 展示如何为禁用元素添加 Tooltip
- **组合触发方式** - 展示如何使用多种触发方式
- **实际应用场景** - 结合其他组件的实际用例

#### 7.2 完善 FAQ

根据组件特性，添加常见问题解答，例如：

- 组件与其他类似组件的区别
- 常见问题的解决方案
- 最佳实践和注意事项
- 特殊场景的使用方法

#### 7.3 添加设计原则

提供正反示例对比，帮助开发者正确使用组件：

```markdown
### ✅ 推荐用法

\```tsx
// 好的示例
<ComponentName prop="value" />
\`

### ❌ 避免使用

\```tsx
// 不好的示例
<ComponentName invalidProp="value" />
\`
```

### 步骤 8: 验证构建

```bash
npm run build
```

确保没有 TypeScript 错误和构建错误。

## 设计变量参考

### 颜色变量（推荐值）

```less
// 语义化颜色
@primary-color: #1677ff;
@success-color: #52c41a;
@warning-color: #faad14;
@error-color: #ff4d4f;
@info-color: #1677ff;

// 文本颜色
@text-color: rgba(0, 0, 0, 0.88);
@text-color-secondary: rgba(0, 0, 0, 0.65);
@text-color-disabled: rgba(0, 0, 0, 0.25);

// 边框颜色
@border-color: #d9d9d9;
@border-color-hover: #40a9ff;
```

### 尺寸变量

```less
@border-radius-base: 6px;
@border-radius-sm: 4px;
@border-radius-lg: 8px;

@font-size-base: 14px;
@font-size-sm: 12px;
@font-size-lg: 16px;

@control-height-base: 32px;
@control-height-sm: 24px;
@control-height-lg: 40px;
```

### 间距变量（4px 基准）

```less
@padding-xs: 4px;
@padding-sm: 8px;
@padding-md: 16px;
@padding-lg: 24px;
@padding-xl: 32px;

@margin-xs: 4px;
@margin-sm: 8px;
@margin-md: 16px;
@margin-lg: 24px;
@margin-xl: 32px;
```

### 过渡变量

```less
@transition-duration: 0.3s;
@transition-duration-fast: 0.15s;
@transition-timing-function: ease-in-out;
```

## 组件命名规范

| 项目 | 命名规则 | 示例 |
|------|---------|------|
| 组件目录 | PascalCase | `Button`, `ConfigProvider` |
| 组件文件名 | index.tsx | `index.tsx` |
| 样式文件名 | style.less / style.module.css | `style.less` |
| CSS 类名 | kebab-case with prefix | `.comp-button`, `.comp-button-primary` |
| 文档文件 | kebab-case | `button.md`, `config-provider.md` |
| 示例目录 | PascalCase | `Button`, `ConfigProvider` |
| 示例文件 | PascalCase | `Basic.tsx`, `Size.tsx` |

## TypeScript 类型规范

1. **Props 接口命名**: `{ComponentName}Props`
2. **枚举类型命名**: `{ComponentName}{PropertyName}`，如 `ButtonType`, `ButtonSize`
3. **使用 JSDoc 注释**: 每个属性都要有说明
4. **继承原生属性**: 使用 `Omit<React.HTMLAttributes<Element>, 'conflict'>`

```typescript
export type ButtonType = 'default' | 'primary' | 'dashed';

export interface ButtonProps extends Omit<React.ButtonHTMLAttributes<HTMLButtonElement>, 'type'> {
  /** 按钮类型 */
  type?: ButtonType;
  /** 按钮尺寸 */
  size?: 'large' | 'middle' | 'small';
}
```

## 最佳实践

### 组件设计
1. 保持组件单一职责
2. 提供合理的默认值
3. 支持受控和非受控模式
4. 考虑无障碍访问（ARIA 属性）
5. 支持键盘操作

### 样式设计
1. 使用设计变量，避免硬编码
2. 支持主题定制（CSS 变量）
3. 考虑响应式适配
4. 添加过渡动画提升体验

### 文档编写
1. 示例代码要可运行
2. API 文档要完整准确
3. 提供正反示例对比
4. 包含常见问题解答

## 检查清单

创建组件后，确认完成以下事项：

### 路径和导入检查（最容易出错！）
- [ ] **demo.tsx 引用 Button 组件用 `./components/Button`**
- [ ] **demo.tsx 引用 examples 目录用 `../examples/`**（不是 `./examples/`）
- [ ] **demo.tsx 引用 codes.ts 用 `../examples/ComponentName/codes`**
- [ ] **组件 import 语句正确**：`import { Button } from './index';`

### DemoContainer 检查（必须验证！）
- [ ] **DemoContainer 支持 children 属性**
- [ ] **DemoContainer 实际渲染 children**：`{children}`
- [ ] **demo.tsx 中的 DemoContainer 包含 children 内容**

### codes.ts 检查
- [ ] **所有示例都有对应的 code 字符串**
- [ ] **code 字符串内容与实际演示一致**
- [ ] **codes.ts 导出名称与 demo.tsx 引用一致**

### React 挂载检查
- [ ] **demo.tsx 包含 `import { createRoot } from 'react-dom/client'`**
- [ ] **demo.tsx 包含挂载代码**
- [ ] **html 中有 `<div id="root"></div>`**

### 功能检查
- [ ] **页面能正常显示组件预览**
- [ ] **代码示例能正确显示**
- [ ] **运行 `npm run dev` 无报错**
- [ ] **运行 `npm run build` 无错误**

### 代码质量检查
- [ ] 组件文件 `src/components/ComponentName/index.tsx` 已创建
- [ ] 样式文件已创建
- [ ] 已在 `src/index.ts` 中导出组件和类型
- [ ] 文档文件已创建
- [ ] 示例目录 `examples/ComponentName/` 已创建
- [ ] 至少创建了 `Basic.tsx` 示例
- [ ] 创建了 `codes.ts` 代码字符串文件
- [ ] 组件类名前缀统一
- [ ] 样式导入了设计变量
- [ ] Props 有 JSDoc 注释
- [ ] 文档包含 API 表格
- [ ] 文档包含设计原则

## 快速开始模板

复制以下模板快速开始新组件开发：

### demo.tsx 完整模板

```tsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import { ComponentName } from './index';
import DemoContainer from '../examples/DemoContainer';
import * as componentCodes from '../examples/ComponentName/codes';

const App: React.FC = () => {
  return (
    <div style={{ padding: 24, maxWidth: 800, margin: '0 auto' }}>
      <h1 style={{ marginBottom: 24 }}>UI Component Library</h1>

      {/* ComponentName 组件演示 */}
      <section style={{ marginBottom: 48 }}>
        <h2 style={{ marginBottom: 24, paddingBottom: 12, borderBottom: '2px solid #1677ff' }}>
          ComponentName 中文名称
        </h2>

        <DemoContainer
          title="基础用法"
          description="示例说明。"
          code={componentCodes.basicCode}
        >
          <ComponentName>内容</ComponentName>
        </DemoContainer>
      </section>
    </div>
  );
};

// 必须有挂载代码！
const container = document.getElementById('root');
if (container) {
  const root = createRoot(container);
  root.render(<App />);
}
```

### DemoContainer 完整模板

```tsx
import React from 'react';

interface DemoContainerProps {
  title: string;
  description?: string;
  code: string;
  children?: React.ReactNode;
}

const DemoContainer: React.FC<DemoContainerProps> = ({ 
  title, 
  description, 
  code, 
  children 
}) => {
  return (
    <div style={{ marginBottom: 24 }}>
      <h4 style={{ margin: '16px 0 8px', fontSize: 14 }}>{title}</h4>
      {description && (
        <p style={{ margin: '0 0 12px', color: '#666', fontSize: 13 }}>{description}</p>
      )}
      <div style={{ 
        padding: 24, 
        border: '1px solid #d9d9d9', 
        borderRadius: 6,
        marginBottom: 8,
        display: 'flex',
        flexWrap: 'wrap',
        gap: 12,
        alignItems: 'center'
      }}>
        {children}
      </div>
      <pre style={{ 
        margin: 0, 
        padding: 12, 
        background: '#f5f5f5', 
        borderRadius: 6,
        fontSize: 12,
        overflow: 'auto'
      }}>
        <code>{code}</code>
      </pre>
    </div>
  );
};

export default DemoContainer;
```

### index.tsx 模板

```tsx
import React from 'react';
import classNames from 'classnames';
import './style.less';

export interface ComponentNameProps {
  /** 属性说明 */
  propName?: string;
}

const ComponentName: React.FC<ComponentNameProps & React.HTMLAttributes<HTMLDivElement>> = ({
  propName = 'default',
  className,
  style,
  children,
  ...props
}) => {
  const componentClassName = classNames(
    'comp-component',
    className
  );

  return (
    <div className={componentClassName} style={style} {...props}>
      {children}
    </div>
  );
};

export default ComponentName;
```

### style.less 模板

```less
@import '../../../styles/variables.less';

.comp-component {
  color: @text-color;
  font-size: @font-size-base;
}
```
