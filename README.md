# C 语言练习

山东大学《C 语言程序设计》课的练习代码，按知识点顺序编号，一个文件一个主题。

| 文件 | 主题 |
| --- | --- |
| `1_basic_demo.c` | Hello World，最小编译单元 |
| `2_printf_demo.c` | printf 与转义字符 |
| `3_variable_demo.c` | 变量声明与赋值 |
| `4_datatype.c` | 整型与输出格式 |
| `5_datatype_demo.c` | 浮点型与精度 |
| `6_math_demo.c` | 算术运算符与优先级 |
| `7_const_demo.c` | const 常量，引入 math.h |
| `8_if_demo.c` | 条件分支（注释掉的练习） |
| `9_if_demo.c` | 条件分支：按用户类型定价 |
| `10_switch_demo.c` | switch：按类别定价 |
| `11_logical_demo.c` | 逻辑运算：闰年判断 |
| `12_scanf_demo.c` | scanf 读取输入 |

## 编译

```bash
gcc ccode/1_basic_demo.c -o 1_basic_demo
./1_basic_demo
```

Windows 上用 MSVC：

```bat
cl ccode\1_basic_demo.c
```

`7_const_demo.c` 用了 `math.h`，Linux / macOS 编译时要加 `-lm`。

## 说明

课堂练习，一个文件一个知识点，互相独立。没有工程结构，也不打算有。

`.exe` 是编译产物，不入库，见 `.gitignore`。
