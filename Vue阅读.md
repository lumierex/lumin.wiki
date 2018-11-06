# yarn run dev 

## 输出到dist/vue.js 附带compile的完整版vue

输出不同形式的模块的包比如cjs、es 和 umd？
1. umd 是使得你可以直接使用 <script> 标签引用Vue的模块形式。
2. cjs 形式的模块就是为 browserify 和 webpack 1 提供的，他们在加载模块的时候不能直接加载 ES Module。而
3. ES模块是用来让 webpack2+ 以及 Rollup 是可以直接加载 ES Module 的
 

# Vue的定义
> src/core/instance/index.js
```javascript
function Vue(options) {
  if(!this instanceof Vue) {
    console.log('Vue实例需要通过new进行调用')
  }
  this._init(options)
}

function initMixin(Vue) {
  Vue.prototype._init = function(options) {
    console.log(options)
  }
}
initMixin(Vue)
new Vue({el: '#app'})
```

# initGlobal API 
> src/core/index.js
主要为Vue添加一些全局API