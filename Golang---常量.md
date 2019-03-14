在go中，使用`const`定义常量，与`es6`差不多，语法如下:
```go
const identifier [type] = value
```
可以省略常量类型[type]
- 显式定义： const a string = "watasi"
- 隐式定义： const b = "watasi"

多个相同类型，可以简写
```go
const a, b = "watasi", "sama"
```

演示
```go
package main

import "fmt"

func main() {
  const WIDTH int = 10
  const HEIGHT int = 5
  var area init
  const a, b, c = false, 1, "str"

  area = WIDTH * HEIGHT

  fmt.Println(area, WIDTH, HEIGHT, a, b, c)
}
```
输出
```bash
50 10 5 false 1 str
```