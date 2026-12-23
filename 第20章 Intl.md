# 概述

[Intl ↪](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl)  对象是 ECMAScript 国际化 API 的命名空间，用于提供 **语言和地区敏感** 的功能支持，包括：

- 字符串比较（排序、搜索）
- 数字与货币格式化
- 日期和时间格式化
- 列表、复数、相对时间等自然语言规则

Intl 本身不负责翻译文案，仅负责 **格式规则**。它通常作为底层能力，被 next-intl、formatjs 等国际化框架使用。

# 属性

- [`Intl.Collator`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl/Collator)

  用于创建支持语言敏感字符串比较的对象，常用于排序和搜索。

  基本用法：

  ```js
  const collator = new Intl.Collator('zh-CN');
  
  ['张三', '李四', '王五'].sort(collator.compare);
  ```

  忽略大小写比较

  ```js
  const collator = new Intl.Collator('en', {
    sensitivity: 'base',
  });
  
  collator.compare('a', 'A'); // 0
  ```

  使用场景：

  - 表格排序
  - 搜索结果排序
  - 通讯录、字典序排列

- [`Intl.DateTimeFormat`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)

  用于创建语言敏感的日期和时间格式化对象。

  基础日期格式化：

  ```js
  const formatter = new Intl.DateTimeFormat('zh-CN');
  
  formatter.format(new Date());
  // 2025/12/21
  ```

  自定义格式

  ```js
  const formatter = new Intl.DateTimeFormat('zh-CN', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
    weekday: 'long',
  });
  
  formatter.format(new Date());
  // 2025年12月21日 星期日
  ```

  指定时区

  ```
  const formatter = new Intl.DateTimeFormat('en-US', {
    timeZone: 'Asia/Shanghai',
    hour: '2-digit',
    minute: '2-digit',
  });
  
  formatter.format(new Date());
  ```

  使用场景

  - 活动时间展示
  - 日志时间
  - SSR 场景下统一时区

- [`Intl.ListFormat`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl/ListFormat)

  用于将数组格式化为符合语言习惯的自然语言列表。

  示例：

  ```ts
  const formatter = new Intl.ListFormat('zh-CN', {
    style: 'long',
    type: 'conjunction',
  });
  
  formatter.format(['苹果', '香蕉', '橙子']);
  // 苹果、香蕉和橙子
  ```

  ```ts
  new Intl.ListFormat('en-US').format(['Apple', 'Banana', 'Orange']);
  // Apple, Banana, and Orange
  ```

  使用场景：

  - 权限说明
  - 功能描述
  - 配置提示文案

- [`Intl.NumberFormat`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)

  用于创建语言敏感的数字和货币格式化对象。

  数字格式化：

  ```js
  const formatter = new Intl.NumberFormat('zh-CN');
  
  formatter.format(1234567.89);
  // 1,234,567.89
  ```

  货币格式化：

  ```js
  const formatter = new Intl.NumberFormat('zh-CN', {
    style: 'currency',
    currency: 'CNY',
  });
  
  formatter.format(1999);
  // ¥1,999.00
  ```

  百分比：

  ```js
  const formatter = new Intl.NumberFormat('en-US', {
    style: 'percent',
  });
  
  formatter.format(0.123);
  // 12%
  ```

  使用场景：

  - 金额展示
  - 财务报表
  - 数据看板

- [`Intl.PluralRules`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl/PluralRules)

  用于确定不同语言下的复数规则。

- [`Intl.RelativeTimeFormat`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat)

  用于格式化相对时间描述。

# 方法

- [`Intl.getCanonicalLocales()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Intl/getCanonicalLocales)

  返回规范化后的区域名称列表。

  ```js
  Intl.getCanonicalLocales('zh-cn');
  // ["zh-CN"]
  ```



# 国家语言对照表

## 中文相关

| **语言** | **地区** | **标准代码** |
| -------- | -------- | ------------ |
| 简体中文 | 中国大陆 | zh-CN        |
| 简体中文 | 新加坡   | zh-SG        |
| 繁体中文 | 台湾     | zh-TW        |
| 繁体中文 | 香港     | zh-HK        |
| 繁体中文 | 澳门     | zh-MO        |

## 英语相关

| **地区** | **标准代码** |
| -------- | ------------ |
| 美国     | en-US        |
| 英国     | en-GB        |
| 加拿大   | en-CA        |
| 澳大利亚 | en-AU        |
| 新西兰   | en-NZ        |
| 印度     | en-IN        |
| 新加坡   | en-SG        |

## 欧洲常用语言

| **语言** | **地区** | **标准代码** |
| -------- | -------- | ------------ |
| 法语     | 法国     | fr-FR        |
| 法语     | 加拿大   | fr-CA        |
| 德语     | 德国     | de-DE        |
| 德语     | 奥地利   | de-AT        |
| 西班牙语 | 西班牙   | es-ES        |
| 西班牙语 | 墨西哥   | es-MX        |
| 意大利语 | 意大利   | it-IT        |
| 荷兰语   | 荷兰     | nl-NL        |
| 葡萄牙语 | 葡萄牙   | pt-PT        |
| 葡萄牙语 | 巴西     | pt-BR        |
| 俄语     | 俄罗斯   | ru-RU        |

## 亚洲常用语言

| **语言**     | **地区** | **标准代码** |
| ------------ | -------- | ------------ |
| 日语         | 日本     | ja-JP        |
| 韩语         | 韩国     | ko-KR        |
| 泰语         | 泰国     | th-TH        |
| 越南语       | 越南     | vi-VN        |
| 印度尼西亚语 | 印尼     | id-ID        |
| 马来语       | 马来西亚 | ms-MY        |
| 菲律宾语     | 菲律宾   | fil-PH       |
| 印地语       | 印度     | hi-IN        |

## 中东/非洲常用语言

| **语言**   | **地区** | **标准代码** |
| ---------- | -------- | ------------ |
| 阿拉伯语   | 沙特     | ar-SA        |
| 阿拉伯语   | 阿联酋   | ar-AE        |
| 希伯来语   | 以色列   | he-IL        |
| 土耳其语   | 土耳其   | tr-TR        |
| 波斯语     | 伊朗     | fa-IR        |
| 斯瓦希里语 | 肯尼亚   | sw-KE        |