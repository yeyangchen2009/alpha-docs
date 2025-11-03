# 使用 Pandoc 将 Word 文档转换为 Markdown 并提取图片

## 一、简介

Pandoc 是一个功能强大的文档转换工具，支持多种格式之间的转换。本文将详细介绍如何使用 Pandoc 将 `.docx` 格式的 Word 文档转换为 Markdown 文件，并提取文档中的图片。通过这些步骤，你可以轻松地将 Word 文档中的内容迁移到 Markdown 编辑器（如 Typora）中，同时保留文档中的图片。

## 二、准备工作

1. **安装 Pandoc**
   - 软件下载网站：[https://github.com/jgm/pandoc/releases](https://github.com/jgm/pandoc/releases/)。
   - 根据操作系统选择合适的安装包进行安装。
   - 安装完成后，在命令行中运行以下命令验证 Pandoc 是否安装成功：
     ```bash
     pandoc --version
     ```
     如果安装成功，你会看到 Pandoc 的版本号。

## 三、转换 Word 文档为 Markdown

### 1. 基本命令

假设你有一个名为 `xxx.docx` 的文件，位于 `C:/Users/Desktop` 目录下，你希望将其转换为 Markdown 文件，并将图片提取到当前目录下的 `media` 文件夹中。以下是具体的命令：

```bash
pandoc -f docx -t markdown --extract-media ./ -o xxx.md "xxx.docx"
```

### 2. 参数说明

- **`pandoc`**
  - 这是 Pandoc 的命令行工具，用于执行文档转换。

- **`-f docx`**
  - `-f` 参数指定输入文件的格式。这里指定为 `docx`，表示输入文件是一个 `.docx` 格式的 Word 文档。

- **`-t markdown`**
  - `-t` 参数指定输出文件的格式。这里指定为 `markdown`，表示输出文件是一个 Markdown 文件。

- **`--extract-media ./`**
  - `--extract-media` 参数告诉 Pandoc 将输入文档中的媒体文件（如图片）提取到指定的目录中。
  - `./` 表示将媒体文件提取到当前目录下的一个名为 `media` 的子目录中。如果这个目录不存在，Pandoc 会自动创建它。

- **`-o xxx.md`**
  - `-o` 参数指定输出文件的名称。这里指定为 `xxx.md`，表示输出的 Markdown 文件名为 `xxx.md`。
  - 你可以将 `xxx.md` 替换为你想要的任何文件名，例如 `output.md`。

- **`"xxx.docx"`**
  - 这是输入文件的路径。这里指定为 `xxx.docx`，表示输入文件的名称为 `xxx.docx`。
  - 如果文件名中包含空格或特殊字符，需要用双引号将文件名包裹起来，以确保命令行工具正确解析文件名。
  - 你可以将 `xxx.docx` 替换为实际的文件路径，例如 `C:/Users/Desktop/abc.docx`。

### 3. 示例步骤

1. **打开命令行工具**
   - 打开 PowerShell 或命令提示符。

2. **导航到目标目录**
   - 使用 `cd` 命令导航到包含 `.docx` 文件的目录。例如：
     ```bash
     cd C:/Users/Desktop
     ```

3. **执行 Pandoc 命令**
   - 执行上述命令，将 `.docx` 文件转换为 Markdown 文件，并提取图片。
     ```bash
     pandoc -f docx -t markdown --extract-media ./ -o output.md "abc.docx"
     ```

4. **检查输出**
   - 转换完成后，你会在当前目录下看到一个名为 `output.md` 的 Markdown 文件。
   - 同时，你会在当前目录下看到一个名为 `media` 的文件夹，其中包含从 `.docx` 文件中提取的图片。

## 四、注意事项

1. **文件路径**
   - 确保输入文件路径正确，且文件确实存在。

2. **文件名中的空格**
   - 如果文件名中包含空格或特殊字符，需要用双引号将文件名包裹起来。

3. **输出目录**
   - `--extract-media ./` 会将图片提取到当前目录下的 `media` 文件夹中。你可以将 `./` 替换为其他路径，例如 `--extract-media ./img`，将图片提取到 `img` 文件夹中。

## 五、总结

通过上述步骤，你可以轻松地将 `.docx` 或 `.pdf` 文件转换为 Markdown 文件，并提取其中的图片。这些步骤适用于 Windows、macOS 和 Linux 系统，无需安装商业软件，完全依赖开源工具。
