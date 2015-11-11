 
# Java
## 缩进
- 缩进统一使用tab， 长度相当于4个空格。 
- 行尾不要有多余空格。

## 命名

命名尽量有意义，循环语句中的循环变量除外。

- variableNamesLikeThis
- functionNamesLikeThis
- ClassNamesLikeThis
- methodNamesLikeThis
- STATIC_CONSTANTS_LIKE_THIS

## 语句

运算符和运算位之间添加空格。

    int a = 1;
    int b = 1;
    a = a + b;

## Blocks
所有 if, for, while, do, ... 语句之后必须添加花括号（即使只有一条语句）。 
左花括号前加空格，不另起一行，右花括号必须另起一行。


    for (...) {
      ...
    }  
     
## Imports
  - 不要使用 `import java.util.*;`, 需要使用什么库就引用什么库。 
  - 删除所有不需要引用的库。

## 注释
class comments:

    /**
     * This class do blablabla...
     */
    public class A {
    }
method comments:

    /**
     * @param input....
     * @return  the number of blabla..
     */
     public int get(int num) {
       ...
     }

inline comments:

    // this is a comment
    i++; // this is also ok.


# JavaScript
基本类似Java

## 分号

所有语句结尾添加分号。

# HTML
## 缩进
为每个块级元素或表格元素标签新起一行，并且对每个子元素进行缩进

    <table>
        <tbody>
        </tbody>
    </table>