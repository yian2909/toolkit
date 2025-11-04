# 鸿蒙基础工具包 (HarmonyOS Base Toolkit)

[![version](https://img.shields.io/badge/version-1.0.0-blue)](https://gitee.com/your-username/your-repo)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS-5.0+-red)](https://developer.harmonyos.com/)
[![license](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)

一个专为鸿蒙应用开发设计的基础工具库，集成了常用的字符串处理、时间日期操作、JSON 转换和本地存储等功能，让开发更高效、代码更简洁。

## ✨ 特性

### 🎯 字符串工具 (StringUtils)
- **智能空值处理** - 安全的 null 和 undefined 处理
- **多种格式验证** - 邮箱、手机号、身份证等格式验证
- **字符串格式化** - 驼峰命名、下划线命名转换
- **文本处理** - 截断、填充、掩码等常用操作

### ⏰ 时间工具 (DateUtils)
- **时间格式化** - 灵活的时间日期格式化
- **时间计算** - 日期加减、时间差计算
- **相对时间** - 显示"刚刚"、"3分钟前"等友好格式
- **时间获取** - 获取某年/某月/某周的第一天

### 📄 JSON 工具 (JsonUtils)
- **安全序列化** - 自动处理循环引用和特殊类型
- **快速解析** - 高性能的 JSON 解析和序列化
- **类型转换** - 对象与 JSON 字符串的便捷转换
- **数据验证** - JSON 格式验证和错误处理

### 💾 本地存储工具 (StorageUtils)
- **统一接口** - 同时支持 Preferences 和数据库存储
- **数据加密** - 敏感数据的自动加密存储
- **类型安全** - 完整 TypeScript/ETS 类型支持
- **批量操作** - 高效的数据批量读写

### 📱 设备信息工具 (DeviceInfo)
- **设备型号识别** - 获取设备型号和品牌信息
- **系统版本检测** - 读取 HarmonyOS 完整版本信息
- **设备类型判断** - 识别手机、平板、电视、穿戴设备等类型
- **SDK 版本管理** - 获取 API Level 用于兼容性处理
- **完整设备信息** - 一键获取所有设备相关信息的对象

### 🔢 数学工具 (MathKit)
- **数字格式化** - 千分位分隔显示，支持自定义小数位数
- **百分比计算** - 精确计算完成率、进度等百分比数值
- **随机数生成** - 生成指定范围的随机整数和随机小数
- **数值范围限制** - 确保数值在指定最小最大值范围内
- **精确舍入** - 四舍五入、向上取整、向下取整到指定小数位
- **统计分析** - 计算数组的平均值、总和、最大值、最小值

### 📝 日志工具 (Logger)
- **鸿蒙原生集成** - 基于 @kit.PerformanceAnalysisKit 的 hilog 系统
- **统一格式化** - 自动格式化日志输出，包含域名和前缀标识
- **性能优化** - 使用鸿蒙原生日志系统，性能高效

## 🚀 快速开始

### 安装

#### 方式一：通过 ohpm 安装（推荐）
```bash
ohpm install @yian2909/toolkit_core
```

#### 方式二：本地依赖
在项目的 `oh-package.json5` 中添加依赖：
```json
{
  "dependencies": {
    "@yian2909/toolkit_core": "^1.0.0"
  }
}
```

### 基本使用

```typescript
import { StringUtils, DateUtils, MathKit, DeviceInfo } from '@mqxu/toolkit_core';

// 1. 字符串工具
const uuid = StringUtils.generateUUID();
console.log(uuid); // "550e8400-e29b-41d4-a716-446655440000"

const isValid = StringUtils.isEmail('test@example.com'); // true
const masked = StringUtils.maskPhone('13812345678'); // "138****5678"

// 2. 日期工具
const now = new Date();
const formatted = DateUtils.format(now, 'yyyy-MM-dd HH:mm:ss');
const relative = DateUtils.fromNow(new Date(Date.now() - 3600000)); // "1小时前"

// 3. 数学工具
const percent = MathKit.percentage(45, 100); // 45
const formatted = MathKit.formatNumber(1234567); // "1,234,567"

// 4. 设备信息
const model = DeviceInfo.getModel(); // "HUAWEI Mate 60"
const osVersion = DeviceInfo.getOSVersion(); // "HarmonyOS 4.0.0"
```
## 🔧 API 文档

## StringUtils - 字符串工具类

| 方法 | 说明 | 示例 |
|------|------|------|
| `generateUUID()` | 生成 UUID | `StringUtils.generateUUID()` |
| `isEmail(email)` | 校验邮箱格式 | `StringUtils.isEmail('test@example.com')` |
| `isPhone(phone)` | 校验手机号 | `StringUtils.isPhone('13812345678')` |
| `maskPhone(phone)` | 手机号脱敏 | `StringUtils.maskPhone('13812345678') → "138****5678"` |
| `maskEmail(email)` | 邮箱脱敏 | `StringUtils.maskEmail('test@example.com') → "t***@example.com"` |
| `base64Encode(str)` | Base64 编码 | `StringUtils.base64Encode('Hello')` |
| `base64Decode(str)` | Base64 解码 | `StringUtils.base64Decode('SGVsbG8=')` |
| `isEmpty(str)` | 判断字符串是否为空 | `StringUtils.isEmpty('') → true` |
| `truncate(str, maxLength)` | 字符串截取 | `StringUtils.truncate('很长的文字', 5)` |
| `stripHtml(html)` | 移除 HTML 标签 | `StringUtils.stripHtml('<p>Hello</p>')` |
| `capitalize(str)` | 首字母大写 | `StringUtils.capitalize('hello') → "Hello"` |

## DateUtils - 日期工具类

| 方法 | 说明 | 示例 |
|------|------|------|
| `format(date, pattern)` | 日期格式化 | `DateUtils.format(new Date(), 'yyyy-MM-dd')` |
| `fromNow(date)` | 相对时间 | `DateUtils.fromNow(date) → "3小时前"` |
| `diffDays(start, end)` | 计算天数差 | `DateUtils.diffDays(start, end)` |
| `diffHours(start, end)` | 计算小时差 | `DateUtils.diffHours(start, end)` |
| `diffMinutes(start, end)` | 计算分钟差 | `DateUtils.diffMinutes(start, end)` |
| `formatDuration(seconds)` | 格式化时长 | `DateUtils.formatDuration(3661) → "01:01:01"` |
| `formatDurationReadable(seconds)` | 人类可读时长 | `DateUtils.formatDurationReadable(3661) → "1小时1分钟"` |
| `isToday(date)` | 是否为今天 | `DateUtils.isToday(new Date())` |
| `isYesterday(date)` | 是否为昨天 | `DateUtils.isYesterday(date)` |
| `getStartOfWeek()` | 本周第一天 | `DateUtils.getStartOfWeek()` |

## MathKit - 数学工具类

| 方法 | 说明 | 示例 |
|------|------|------|
| `formatNumber(num, decimals)` | 数字格式化 | `MathKit.formatNumber(1234567) → "1,234,567"` |
| `percentage(part, total, decimals)` | 计算百分比 | `MathKit.percentage(45, 100) → 45` |
| `randomInt(min, max)` | 随机整数 | `MathKit.randomInt(1, 10)` |
| `randomFloat(min, max, decimals)` | 随机小数 | `MathKit.randomFloat(1, 10, 2)` |
| `clamp(value, min, max)` | 数值范围限制 | `MathKit.clamp(150, 0, 100) → 100` |
| `round(value, decimals)` | 四舍五入 | `MathKit.round(3.14159, 2) → 3.14` |
| `average(numbers)` | 计算平均值 | `MathKit.average([1, 2, 3]) → 2` |
| `sum(numbers)` | 计算总和 | `MathKit.sum([1, 2, 3]) → 6` |
| `max(numbers)` | 获取最大值 | `MathKit.max([1, 5, 3]) → 5` |
| `min(numbers)` | 获取最小值 | `MathKit.min([1, 5, 3]) → 1` |

## DeviceInfo - 设备信息工具类

| 方法 | 说明 | 示例 |
|------|------|------|
| `getModel()` | 获取设备型号 | `DeviceInfo.getModel() → "HUAWEI Mate 60"` |
| `getOSVersion()` | 获取系统版本 | `DeviceInfo.getOSVersion() → "HarmonyOS 4.0.0"` |
| `getBrand()` | 获取设备品牌 | `DeviceInfo.getBrand() → "HUAWEI"` |
| `getDeviceType()` | 获取设备类型 | `DeviceInfo.getDeviceType() → "phone"` |
| `getSDKVersion()` | 获取 SDK 版本 | `DeviceInfo.getSDKVersion() → 12` |
| `getDeviceId()` | 获取设备唯一标识 | `DeviceInfo.getDeviceId()` |
| `getFullInfo()` | 获取完整设备信息 | `DeviceInfo.getFullInfo()` |

## JsonConverter - JSON 转换工具类

| 方法 | 说明 | 示例 |
|------|------|------|
| `toJson(obj, pretty)` | 对象转 JSON | `JsonConverter.toJson({ name: '张三' })` |
| `fromJson<T>(jsonStr)` | JSON 转对象 | `JsonConverter.fromJson<User>(jsonStr)` |
| `safeJsonParse<T>(jsonStr, defaultValue)` | 安全解析 | `JsonConverter.safeJsonParse(str, {})` |
| `deepClone<T>(obj)` | 深拷贝 | `JsonConverter.deepClone(original)` |
| `isValidJson(str)` | 判断是否为合法 JSON | `JsonConverter.isValidJson('{"a":1}')` |

## Logger - 日志工具类

| 方法 | 说明 | 示例 |
|------|------|------|
| `debug(...args)` | 调试级别日志 | `Logger.debug('调试信息')` |
| `info(...args)` | 信息级别日志 | `Logger.info('业务信息')` |
| `warn(...args)` | 警告级别日志 | `Logger.warn('警告信息')` |
| `error(...args)` | 错误级别日志 | `Logger.error('错误信息')` |

## 🛠️ 开发指南

### 参与贡献
我们欢迎任何形式的贡献！请阅读 [贡献指南](CONTRIBUTING.md) 了解如何参与项目开发。

### 开发环境设置
```bash
# 克隆项目
git clone https://gitee.com/yian2909/toolkit.git

# 安装依赖
ohpm install
```

## 📄 许可证

本项目采用 Apache License 2.0 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。
