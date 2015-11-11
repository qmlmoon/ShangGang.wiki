 
# Java
## General Provisions
- Indentation should be tabs. 
- No extra spaces at the end of lines.

## Naming

Naming should be as descriptive as possible. The only exception is the indexing variable in a loop. That can be shortened to a single letter starting from i.

- variableNamesLikeThis
- functionNamesLikeThis
- ClassNamesLikeThis
- methodNamesLikeThis
- STATIC_CONSTANTS_LIKE_THIS

## Statement

Add one space after each operand and operator.

    int a = 1;
    int b = 1;
    a = a + b;

## Blocks
All statements after if, for, while, do, … must always be encapsulated in a block with curly braces, even if the block contains one statement.


    for (...) {
      ...
    }  
     
## Imports
  - Do not use wildcard("*") imports. 
  - Remove unused imports.

## Comments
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
## Semicolon

Semicolon should be always placed.

