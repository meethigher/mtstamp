## mtstamp

**mtstamp** 是一个使用 Go 1.20.14 开发的跨平台命令行工具，用于记录和恢复文件的修改时间。

### 功能

- **log**: 遍历指定目录下所有文件，记录每个文件的相对路径和修改时间到 `config.mtime`
- **back**: 根据 `config.mtime` 中记录的信息，恢复目录下所有文件的修改时间

### 支持的平台

- Windows
- Linux

### 编译

在项目根目录执行（需要安装 Go 1.20.14 或兼容版本）：

**Windows:**
```bash
go build -o mtstamp.exe
```

**Linux:**
```bash
go build -o mtstamp
```

编译成功后，将生成对应的可执行文件。

### 使用说明

查看使用方式

```
mtstamp
```

