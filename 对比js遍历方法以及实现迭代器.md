
## 背景
在写代码时，我们经常需要遍历数组、对象以及字符串，js提供了一系列遍历方法，他们有什么异同呢？下面对比了一些常用的遍历方法，以便我们在写代码时参考使用。

## 对比遍历方法

遍历方法 | 备注 | 跳出整个循环 | 数组 | 类数组对象 | 对象 | 字符串
------ | ---- | --- | --- | --- | --- | --- 
for循环 | * for(let i=0;i<lenght;i++)，本质是遍历length，对象不一定有length属性 <br>* break 跳出`整个`循环，continue 跳出`本次`循环 | ✅ | ✅ | ✅ | ❌ | ✅
for...in | * 遍历的是数组的索引、对象的`可枚举`属性<br> * 不建议遍历数组，因为`for (var i in Array)`中的`i`不是数字，而是字符串，容易出错；可能会随机顺序遍历数组元素 <br> * 跳出循环同`for循环` | ✅ |  ✅ | ✅ | ✅ | ✅
for...of | * 遍历的是数组的值 <br> * 实现迭代器方法的`对象`也可以用for...of遍历<br> * 跳出循环同`for循环`  | ✅ |  ✅ | ❌ | ❌ | ✅
forEach | * 该循环里不能有break/continue语句， 可以有return，结束`本次`循环，进入下一次循环，不能跳出`整个`循环 <br> * 改变原数组 | ❌ |  ✅ | ❌ | ❌ |  ❌
map | * 跳出循环情况同`forEach` <br>* 不改变原素组 | ❌ |  ✅ | ❌ | ❌ |  ❌
some,every | * 循环内不能用break/continue，可以用 return 跳出`整个`循环 | ✅ |  ✅ | ❌ | ❌ |  ❌
 
**注：类数组对象**：拥有一个length属性和若干个索引属性的对象，例如arguments、nodelist。        
参考 👉: [https://github.com/mqyqingfeng/Blog/issues/14](https://github.com/mqyqingfeng/Blog/issues/14)

## 对象实现迭代器方法 
> 上面说到：实现迭代器方法的`对象`也可以用for...of遍历。迭代器方法该怎么实现？我们知道，数组可以用for...of遍历，因为所有的Array原生实现了`Iterator 接口`。对于对象，我们也可以自己实现`Iterator 接口`。
 **参考：** [https://blog.csdn.net/hsl0530hsl/article/details/78263097](https://blog.csdn.net/hsl0530hsl/article/details/78263097)

**解释[Symbol.iterator]：** ES6 规定，默认的`Iterator 接口`部署在数据结构的`Symbol.iterator属性`，或者说，一个数据结构只要具有Symbol.iterator属性，就可以认为是“可遍历的”（iterable）。Symbol.iterator属性本身是一个`函数`，就是当前数据结构默认的遍历器生成函数。执行这个函数，就会返回一个`遍历器`。至于属性名Symbol.iterator，它是一个表达式，返回Symbol对象的iterator属性，这是一个预定义好的、类型为 Symbol 的特殊值，所以要放在方括号内。（摘自👉🏻[http://es6.ruanyifeng.com/#docs/iterator](http://es6.ruanyifeng.com/#docs/iterator)）。




### 1、数组类对象：利用数组的[Symbol.iterator]  
数组类对象是特殊的对象，其数据结构跟数组类似，因此可以直接利用数组的迭代器方法。 

```js
arrayLikeObject[Symbol.iterator] = Array.prototype[Symbol.iterator]
```



### 2、自定义方法实现[Symbol.iterator]   
**next()**:一个对象只有实现next()方法才会被认为是迭代器，next()方法返回一个对象的无参函数，被返回对象拥有两个属性：done和value，迭代器对象一旦被创建，就可以反复调用next()   
```javascript
obj[Symbol.iterator] = function() {
    let index = 0
    return {
        // 不能用箭头函数，箭头函数的this不是指向obj，而是指向obj的外层
        next: function() {
            keys = Object.keys(this)
            return index >= keys.length
                ? { done: true }
                : { value: this[keys[index++]] }
        },
    }
}

```   

### 3、最简单的实现：利用generator函数
调用 Generator 函数，返回一个遍历器对象，代表 Generator 函数的内部指针。yield 是暂停执行的标记。（参考：[http://es6.ruanyifeng.com/#docs/generator](http://es6.ruanyifeng.com/#docs/generator)）

```js
function* iteratorObject(obj){
    let keys=Object.keys(obj)
    for(let key of keys){
        yield [key,obj[key]]
    }
}
let obj={a:1,b:2}

for(let key of iteratorObject(obj)){
    console.log(key)
}
// result
// VM5887:2 (2) ["a", 1]
// VM5887:2 (2) ["b", 2]

for(let [key,value] of iteratorObject(obj)){
    console.log(key)
}
// result
// VM6038:2 a
// VM6038:2 b
```

















