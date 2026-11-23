```
Author: yanniszioulis
Branch: hw4
Commit: 9c5d327275fe3408dfff0b8565c64204e92686f6
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
CMake Error at CMakeLists.txt:25:
  Parse error.  Expected a newline, got identifier with text
  "add_subdirectory".


gmake: *** [Makefile:716: cmake_check_build_system] Error 1

```

**`stdout`**
```
-- Configuring incomplete, errors occurred!

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Trim string</b></summary>


**`Status code`** 127

**`stderr`**
```css
/bin/sh: 1: ./build/examples/trim_strings: not found

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
