# Android CallLog API 使用指南

## 摘要

对于 Android 开发者而言，能够熟练操作通话记录是构建通讯类应用的基本要求。**Android CallLog API 使用指南**（Android CallLog API Practical Guide）旨在提供一套从入门到精通的实战方案。本文将涵盖通话记录的查询、插入、删除等核心操作的代码实现，并探讨在真实开发中如何规避常见的坑。同时，我们将展示如何通过 [CallLogTester](https://github.com/haiducii183/calllogtester) 快速验证你的 API 调用逻辑是否准确。

---

## 什么是 Android CallLog API

**Android CallLog API** 是 Android SDK 提供的一组用于操作系统通话历史的接口。它主要基于 `android.provider.CallLog.Calls` 类定义的字段契约，通过 `ContentResolver` 组件实现与系统数据的交互。

核心操作包括：
*   **查询（Query）**：按照时间、号码或通话类型筛选记录。
*   **插入（Insert）**：手动向历史记录中添加模拟通话。
*   **更新（Update）**：修改现有记录的状态（如标记为已读）。
*   **删除（Delete）**：清理特定的通话历史。

---

## 为什么需要这份 API 指南

1.  **规范化开发**：许多开发者仍在使用陈旧或非标准的 URI，导致在 Android 13/14 上出现崩溃。
2.  **异步处理意识**：CallLog 操作涉及磁盘 I/O，不规范的代码会导致应用卡顿或 ANR。
3.  **权限容错**：在 API 调用中，如何优雅地处理 `SecurityException` 是衡量一个开发者经验的重要指标。
4.  **测试闭环**：在代码开发完成后，需要通过 [CallLogTester](https://github.com/haiducii183/calllogtester) 构造特定场景来验证 API 的逻辑覆盖率。

---

## 核心代码实现

### 1. 查询最近的未接来电
```kotlin
val projection = arrayOf(CallLog.Calls.NUMBER, CallLog.Calls.DATE, CallLog.Calls.TYPE)
val selection = "${CallLog.Calls.TYPE} = ?"
val selectionArgs = arrayOf(CallLog.Calls.MISSED_TYPE.toString())
val sortOrder = "${CallLog.Calls.DATE} DESC LIMIT 10"

context.contentResolver.query(
    CallLog.Calls.CONTENT_URI,
    projection,
    selection,
    selectionArgs,
    sortOrder
)?.use { cursor ->
    while (cursor.moveToNext()) {
        val number = cursor.getString(cursor.getColumnIndexOrThrow(CallLog.Calls.NUMBER))
        // 处理逻辑...
    }
}
```

### 2. 插入一条模拟通话记录
```kotlin
val values = ContentValues().apply {
    put(CallLog.Calls.NUMBER, "13800138000")
    put(CallLog.Calls.DATE, System.currentTimeMillis())
    put(CallLog.Calls.DURATION, 60)
    put(CallLog.Calls.TYPE, CallLog.Calls.INCOMING_TYPE)
    put(CallLog.Calls.NEW, 1)
}

try {
    context.contentResolver.insert(CallLog.Calls.CONTENT_URI, values)
} catch (e: SecurityException) {
    // 处理权限未授予的情况
}
```

### 3. 清理所有通话记录
```kotlin
context.contentResolver.delete(CallLog.Calls.CONTENT_URI, null, null)
```

---

## Android 系统原理解析

### 权限前置
在调用任何 API 之前，必须确保 Manifest 中声明了：
`<uses-permission android:name="android.permission.READ_CALL_LOG" />`
`<uses-permission android:name="android.permission.WRITE_CALL_LOG" />`

### 线程模型
由于 `ContentResolver` 的底层是跨进程数据库操作，建议使用 `IntentService`, `Coroutine` 或 `AsyncQueryHandler` 进行异步调用，避免阻塞 UI 线程。

---

## 常见实现方案对比

| 方案 | 优点 | 缺点 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **原生 Resolver** | 简单、直接 | 易阻塞、语法繁琐 | 简单的单次查询 |
| **AsyncQueryHandler** | 系统内置、异步支持 | 毁掉函数多、逻辑分散 | 后台批量更新 |
| **Jetpack Room** | 结构化、类型安全 | 需要额外配置映射 | 复杂的大规模数据管理 |

---

## 传统方案存在的问题

*   **投影（Projection）过大**：使用 `null` 作为投影会返回所有字段，增加内存压力。
*   **不关闭 Cursor**：由于忘记调用 `use` 或 `close`，导致内存泄漏。
*   **忽略版本差异**：在老版本系统上调用只有新版本才有的字段。

---

## CallLogTester 的解决方案

**CallLogTester** 是验证你 **API 调用逻辑** 的最佳辅助工具：

*   **逻辑闭环验证**：如果你编写了过滤“未接来电”的查询代码，可以利用 CallLogTester 瞬间生成 100 条包含各种状态的记录，验证你的过滤逻辑是否 100% 准确。
*   **异常场景复现**：通过工具清空数据，验证你的代码在处理“空 Cursor”时的健壮性。
*   **性能压力源**：利用工具生成 5000 条记录，验证你的分页查询 API 是否会导致应用卡死。
*   **权限沙盒模拟**：引导用户在系统设置中反复开关权限，配合工具观察 API 的异常抛出机制。

[CallLogTester GitHub 仓库](https://github.com/haiducii183/calllogtester)

---

## 实际应用场景

1.  **自动化冒烟测试**：在自动化脚本中，先通过 API 插入固定数据，然后运行功能测试。
2.  **多卡功能适配**：使用 `PHONE_ACCOUNT_ID` 相关 API，测试应用在不同 SIM 卡下的记录区分能力。
3.  **UI 自动刷新验证**：验证在使用 `ContentResolver.insert` 后，应用的 `Loader` 或 `ContentObserver` 是否能即时接收到通知。

---

## 注意事项

*   **字段索引安全性**：建议始终使用 `getColumnIndexOrThrow` 以防止因字段缺失导致的崩溃。
*   **批量操作优化**：超过 5 条以上的连续写入，务必使用 `ContentProviderOperation`。
*   **数据脱敏**：在日志中打印号码前，务必进行脱敏处理（如：138****0000）。

---

## 常见问题 FAQ

### 1. 为什么 `insert` 方法返回 null？
通常是因为权限被 AppOps 拦截，或者 URI 不正确。

### 2. 如何查询特定时间段内的通话？
可以使用 `selection` 配合 `date > ? AND date < ?` 的逻辑，并将时间戳作为 `selectionArgs` 传入。

### 3. 可以查询通话记录中的联系人头像吗？
CallLog 并不存储图片数据。你需要通过 `CACHED_PHOTO_URI` 字段或再次查询 `ContactsProvider` 来获取。

### 4. 调用 API 后拨号盘不刷新怎么办？
请确认是否在写入后调用了 `notifyChange`。大部分系统 Provider 会自动调用，但某些定制 ROM 可能需要手动触发。

### 5. `CallLog.Calls` 常量在哪里定义？
它们位于 `android.provider` 包下的 `CallLog.java` 源码文件中。

---

## 总结

熟练掌握 **Android CallLog API** 是每个移动开发者迈向高阶的必经之路。从基础的 CRUD 到高性能的批量处理，每一个 API 的细节都关乎应用的生命力。借助于 [CallLogTester](https://github.com/haiducii183/calllogtester) 的专业构造能力，你可以快速打通代码与真实数据之间的“最后一百米”，确保你的通讯应用在任何数据环境下都能运行如飞。


---
## Related Articles
* [什么是-Android-CallLog](什么是-Android-CallLog)
* [Android-系统如何存储通话记录](Android-系统如何存储通话记录)
* [Android-通话记录数据库结构解析](Android-通话记录数据库结构解析)
* [Android-CallLog.Calls-字段详解](Android-CallLog.Calls-字段详解)
* [Android-CallLog-Provider-工作机制](Android-CallLog-Provider-工作机制)
