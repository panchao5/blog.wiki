# ['1', '2', '3'].map(parseInt) what & why?

`array.map`的函数签名如下：
```
var new_array = arr.map(function callback(currentValue[, index[, array]]) {
    // Return element for new_array
}[, thisArg])
```

`map`接收的第一个参数是callback函数，该函数将接收3个参数`currentValue`、`index`、`array`。`currentValue`是数组中当前元素，`index`是当前元素的index，`array`是调用`map`函数的数组。

而`parseInt`的函数签名如下：
```
parseInt(string, radix);
```

其中，`string`是被解析的字符串，如果传入的不是字符串，则会先被`ToString`（abstract operation）转换成为字符串。字符串中的空白符前缀会被忽略。`radix`是一个2～36之间的一个整数，用于指定解析时采用的基数。

因此，调用`parseInt`时，它实际接收到了`array.map`传来的三个参数，但是只使用到了前两个，也就是`currentValue`和`index`。

当执行`['1', '2', '3'].map(parseInt)`时，`parseInt`被调用了三次，即`parseInt('1',0)`、`parseInt('2',1)`、`parseInt('3',2)`。

第一次调用时，传入的`radix`是0。JavaScript对于`radix`是`undefined`或者`0`的处理：
- 如果`string`以"0x"或者"0X"开头，则认为`radix`为16
- 如果`string`以"0"开头，则认为`radix`为8或者10（implementation-dependent）
- 其他情况，则认为`radix`为10
因此，第一次调用的返回值是1。

第二次调用，传入的`radix`是1，这不是一个合法的`radix`取值，返回`NaN`。

第三次调用，传入的`string`是"3"，这不是合法的二进制数。如果`string`的第一个字符不能被正确地解析，`parseInt`返回`NaN`。因此第三次调用的返回值依旧是`NaN`。

> 实际上，`parseInt('-', 2)`也是返回`NaN`。