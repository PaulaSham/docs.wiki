## 背景 
本文为了解决**ant design upload**组件不提供粘贴方式上传图片而生。该组件只支持**打开文件夹选取图片**以及**拖拽图片**的方式上传图片，这两种方式可以适应大部分上传图片的场景。但是当用户**不想保存图片到文件夹而且不方便拖拽图片**的时候，通过`复制-粘贴`上传图片的便捷性就体现出来了。

经测试，复制/拷贝方式包括：
- 截图
- 从 finder 中拷贝(finder中的复制包括拷贝+粘贴两个动作)
- 从微信聊天框中复制
- 网络图片双击后点复制图片


**局限性：** 不能双击弹出粘贴选项（因为不是输入框），只能按command+v 触发图片上传。

## 效果图  

![image](https://user-images.githubusercontent.com/29894690/63838187-77ed2200-c9af-11e9-91ca-61f21e058dc1.png)


## 步骤  

**1、监听paste事件**  

``` js
// 监听粘贴事件
window.addEventListener('paste', this.handlePaste)
```

**2、获取粘贴板内容:e.clipboardData.items**   

在chrome 控制台把该对象打印出来，如下：

![image](https://user-images.githubusercontent.com/29894690/63838229-8f2c0f80-c9af-11e9-8e5a-211fcd312f46.png)

 
**注意：**  这是一个类数组对象！不是数组。不能用 `map`和`forEach`遍历，但是可以用`for...of` 遍历，因为其内部实现了`iterator接口`。如果该对象的kind是file，则把图片读出来。

`代码如下：`   

``` js
let items = e.clipboardData.items
// 这是一个类数组对象！！！不是数组，不能用map和forEach遍历
// 可以用for...of 遍历是因为其内部实现了可迭代协议
for (let item of items) {
// 这一步很重要，因为直接把item打印出来是看不到具体内容的（如上图），需要遍历它
  if (item.kind === 'file') {
  var pasteFile = item.getAsFile()
  // 取得文件对象，一切好办
  }
}
```
**3、把文件读出来后，上传至服务器**   

`代码如下：`
``` js
// formData格式
let formData = new FormData()
// 需要token
formData.append('token',  this.dataObj.token)
formData.append('file', pasteFile)
// 上传文件
axios({
  method: 'post',
  url: 'https://upload.qbox.me/',
  data: formData,
})
```
**4、生成缩略图**   

上传成功后返回的key和hash（两者的值一样，用于图片唯一标识），图片地址格式：http://baseUrl/${key}
另外上传成功后可以生成缩略图（base64编码）显示在前端（需要借助原始file对象，不是图片url）   

`代码如下：`
```js
// 图片转换成base64编码作为缩略图
const reader = new FileReader()
// 监听图片转换完成
reader.addEventListener('load', function() {
    // ...接入antd upload 的 filelist 中
},false)   
reader.readAsDataURL(pasteFile)
```

**5、接入antd upload组件中，使之和其他方式上传图片的效果一致**   

`fileObject`是一个存储图片详细信息的对象,下面是生成图片对象的方法，传入三个参数，如下：
- file是原始图片文件对象
- key是上传成功后返回的值，用以唯一标识图片
- thumbUrl是图片的base64编码 。
为什么是这个格式？因为这是antd upload 组件fileList数组中对象的格式，fileList是上传的图片列表（数组）。可以在onchange发生后打印出来看看

`代码如下：`
``` js
createFileObject(file, key, thumbUrl) {
  const fileObject = {
      lastModified: file.lastModified,
      lastModifiedDate: file.lastModifiedDate,
      name: file.name,
      size: file.size,
      type: file.type,
      uid: key,
      originFileObj: file,
      percent: 100,
      key: key,
      response: { hash: key, key: key },
      status: 'done',
      thumbUrl: thumbUrl,
  }
  return fileObject
}
```

 将此对象push进upload组件的fileList数组后就可以接入ant design upload中

 `代码如下：`
``` js
// 伪代码 
fileList.push(fileObject)
```