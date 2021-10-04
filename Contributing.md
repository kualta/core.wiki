## Contributing
**[Wiki](https://github.com/lectroMathew/Core/wiki)** is open for anyone to contribute to. You're welcome to add new pages to it, be responsible.


## C++ Naming Convention 
| Entity         | Naming Convention |
| :---                         | --- |
| Macro     | `SCREAMING_SNAKE_CASE` |
| Namespace           | `snake_case` |
| Global Function     | `PascalCase` |
| Memeber Function    | `PascalCase` |
| Struct name         | `PascalCase` |
| Class name          | `PascalCase` |
| Enumerator           | `camelCase` |
| Struct Member Field  | `camelCase` |
| Parameter            | `camelCase` |
| Local Variable       | `camelCase` |
| Global Variable            | Don't | 

Header Guard Style: `CORE_FILENAME_H`


### Tabs and Indents
God bless tab character. __Use spaces__  
| Indent Kind | Value | 
| :--- | --- |
| Regular | 4 | 
| Continuation  | 4 |
| Label | 0 | 
| Member of class | 4 |
| Member of namespcae | 0 |
| Visibility keywords | 0 |


## Files & Structure 

- C++ source files go to `src/` folder and use `.cpp` extention
- C++ header files go to `include/core/` folder and use `.h` extention
- C++ template implementations go to same folder as `.h` file they belong to and use `.tpp` extention
- Headers and source files use `PascalCase` for names
- Every source file __must__ have corresponding header file. 
- Header file might be stand-alone. In this case this has to be specified in comment before header guard.