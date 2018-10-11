### 文件下载 本地文件创建下载
> https://developer.mozilla.org/zh-CN/docs/Web/API/Blob
```javascript
function download(filename, data) {
  var blob = new Blob([data],{type : 'application/json'});
  var a = document.createElement('a');
  var url = window.URL.createObjectURL(blob);
  a.href = url;
  a.download = filename;
  a.click();
  window.URL.revokeObjectURL(url);
}
download('data.txt', 101010)
```