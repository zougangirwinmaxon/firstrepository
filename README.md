# 能源报警数据模型（Java）

这个仓库整理了能源报警查询和数据导入时用到的 Java 枚举与返回对象。查询页面可以用它们生成筛选选项、展示报警明细，导入程序可以用它们校验中文标签并汇总处理结果。

## 代码索引

| 文件 | 用途 |
| --- | --- |
| [AlarmTypeEnum.java](AlarmTypeEnum.java) | 定义报警类型及其编码，例如欠压、过流和过载 |
| [AlarmLevelEnum.java](AlarmLevelEnum.java) | 定义一般、紧急、严重三个报警等级 |
| [LabelValueVO.java](LabelValueVO.java) | 用 `label` 和 `value` 表示选项的显示名称和实际值 |
| [AlarmPageVO.java](AlarmPageVO.java) | 描述列表中的一条报警记录，包括项目、回路、设备、报警时间和详情 |
| [AlarmImportResultVO.java](AlarmImportResultVO.java) | 汇总导入总数、新增数和更新数 |

## 查询与导入的区别

查询时可以选择“全选”。导入时，记录需要填写具体的报警类型和等级。两个枚举都通过 `queryOnly` 标记仅供查询使用的选项。

```java
// 查询下拉框保留“全选”，录入表单只显示具体等级
AlarmLevelEnum.list(true);
AlarmLevelEnum.list(false);

// 校验方法接收中文标签
AlarmLevelEnum.isValidPersistedLabel("紧急");  // true
AlarmLevelEnum.isValidPersistedLabel("全选");  // false
AlarmTypeEnum.isValidPersistedLabel("欠压");   // true
```

## 在 Java 项目中使用

将文件按各自的 `package` 声明放入源码目录，在项目中引入 Lombok 并启用注解处理。枚举使用了 `Stream.toList()`，按当前写法编译需要 JDK 16 或更高版本。

仓库只包含数据模型和枚举，未提供独立启动入口、构建配置或数据库访问代码。
