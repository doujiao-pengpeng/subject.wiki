### 页面准备
index.js
```js
//
  import addMyAge from './a.js'
  addMyAge();
  addMyAge();
  addMyAge();
  addMyAge();
  addMyAge();
```
a.js
```js
let age = 1

export function addMyAge(){
  console.log(age++);
}

export default addMyAge
```

### 输出
```js
/******/ (function(modules) { // webpackBootstrap
/******/ 	// The module cache
/******/ 	var installedModules = {};
/******/
/******/ 	// The require function
/******/ 	function __webpack_require__(moduleId) {
/******/
/******/ 		// Check if module is in cache
/******/ 		if(installedModules[moduleId]) {
/******/ 			return installedModules[moduleId].exports;
/******/ 		}
/******/ 		// Create a new module (and put it into the cache)
/******/ 		var module = installedModules[moduleId] = {
/******/ 			i: moduleId,
/******/ 			l: false,
/******/ 			exports: {}
/******/ 		};
/******/
/******/ 		// Execute the module function
/******/ 		modules[moduleId].call(module.exports, module, module.exports, __webpack_require__);
/******/
/******/ 		// Flag the module as loaded
/******/ 		module.l = true;
/******/
/******/ 		// Return the exports of the module
/******/ 		return module.exports;
/******/ 	}
/******/
/******/
/******/ 	// expose the modules object (__webpack_modules__)
/******/ 	__webpack_require__.m = modules;
/******/
/******/ 	// expose the module cache
/******/ 	__webpack_require__.c = installedModules;
/******/
/******/ 	// define getter function for harmony exports
/******/ 	__webpack_require__.d = function(exports, name, getter) {
/******/ 		if(!__webpack_require__.o(exports, name)) {
/******/ 			Object.defineProperty(exports, name, { enumerable: true, get: getter });
/******/ 		}
/******/ 	};
/******/
/******/ 	// define __esModule on exports
/******/ 	__webpack_require__.r = function(exports) {
/******/ 		if(typeof Symbol !== 'undefined' && Symbol.toStringTag) {
/******/ 			Object.defineProperty(exports, Symbol.toStringTag, { value: 'Module' });
/******/ 		}
/******/ 		Object.defineProperty(exports, '__esModule', { value: true });
/******/ 	};
/******/
/******/ 	// create a fake namespace object
/******/ 	// mode & 1: value is a module id, require it
/******/ 	// mode & 2: merge all properties of value into the ns
/******/ 	// mode & 4: return value when already ns object
/******/ 	// mode & 8|1: behave like require
/******/ 	__webpack_require__.t = function(value, mode) {
/******/ 		if(mode & 1) value = __webpack_require__(value);
/******/ 		if(mode & 8) return value;
/******/ 		if((mode & 4) && typeof value === 'object' && value && value.__esModule) return value;
/******/ 		var ns = Object.create(null);
/******/ 		__webpack_require__.r(ns);
/******/ 		Object.defineProperty(ns, 'default', { enumerable: true, value: value });
/******/ 		if(mode & 2 && typeof value != 'string') for(var key in value) __webpack_require__.d(ns, key, function(key) { return value[key]; }.bind(null, key));
/******/ 		return ns;
/******/ 	};
/******/
/******/ 	// getDefaultExport function for compatibility with non-harmony modules
/******/ 	__webpack_require__.n = function(module) {
/******/ 		var getter = module && module.__esModule ?
/******/ 			function getDefault() { return module['default']; } :
/******/ 			function getModuleExports() { return module; };
/******/ 		__webpack_require__.d(getter, 'a', getter);
/******/ 		return getter;
/******/ 	};
/******/
/******/ 	// Object.prototype.hasOwnProperty.call
/******/ 	__webpack_require__.o = function(object, property) { return Object.prototype.hasOwnProperty.call(object, property); };
/******/
/******/ 	// __webpack_public_path__
/******/ 	__webpack_require__.p = "";
/******/
/******/
/******/ 	// Load entry module and return exports
/******/ 	return __webpack_require__(__webpack_require__.s = "./src/index.js");
/******/ })
/************************************************************************/
/******/ ({

/***/ "./src/a.js":
/*!******************!*\
  !*** ./src/a.js ***!
  \******************/
/*! exports provided: addMyAge, default */
/***/ (function(module, __webpack_exports__, __webpack_require__) {

"use strict";
eval("__webpack_require__.r(__webpack_exports__);\n/* harmony export (binding) */ __webpack_require__.d(__webpack_exports__, \"addMyAge\", function() { return addMyAge; });\n// modules, 兼容common.js规范 ES6\r\nlet age = 1\r\n\r\nfunction addMyAge(){\r\n  console.log(age++);\r\n}\r\n\r\n/* harmony default export */ __webpack_exports__[\"default\"] = (addMyAge);\r\n\n\n//# sourceURL=webpack:///./src/a.js?");

/***/ }),

/***/ "./src/index.js":
/*!**********************!*\
  !*** ./src/index.js ***!
  \**********************/
/*! no exports provided */
/***/ (function(module, __webpack_exports__, __webpack_require__) {

"use strict";
eval("__webpack_require__.r(__webpack_exports__);\n/* harmony import */ var _a_js__WEBPACK_IMPORTED_MODULE_0__ = __webpack_require__(/*! ./a.js */ \"./src/a.js\");\n\r\nObject(_a_js__WEBPACK_IMPORTED_MODULE_0__[\"default\"])();\r\nObject(_a_js__WEBPACK_IMPORTED_MODULE_0__[\"default\"])();\r\nObject(_a_js__WEBPACK_IMPORTED_MODULE_0__[\"default\"])();\r\nObject(_a_js__WEBPACK_IMPORTED_MODULE_0__[\"default\"])();\r\nObject(_a_js__WEBPACK_IMPORTED_MODULE_0__[\"default\"])();\r\n\n\n//# sourceURL=webpack:///./src/index.js?");

/***/ })

/******/ });
```

### 开始拆解

其实就是个IIFE(立即执行表达式)
```js
(function(modules){
  // 启动逻辑，其中定义了一些函数，如require之类的
  // ...

  // 加载第一个模块，也就是entrypoint,我们在配置文件写的entry,
  // 这个函数会执行
  __webpack_require__(__webpack_require__.s = "./src/index.js");
})(

  // modules 参数是一个对象，
  {
    "./src/a.js": function(){
        "use strict";
        eval("balabala"); // 其实就是对应模块内部的代码
    },
    "./src/index.js": function(){
        "use strict";
        eval("balabala"); // 其实就是对应模块内部的代码
    },
  }
)

  // __webpack_require__在第一次加载模块时，会执行它。
```

到现在逻辑很清晰了，总结下，操作就是。
1. 执行IIFE
2. 定义一堆函数
3. 加载入口模块并执行，
4. 由此开始下面所有的逻辑了。


#### 仔细分析下__webpack_require__函数

这个函数等价于common.js规范的require()函数，所以基本功能基本一致，传入参数获取模块对象。但是同时会缓存模块，如果是第一次加载，会执行它。
```js
function __webpack_require__(moduleId) {
/******/
	// Check if module is in cache
	if(installedModules[moduleId]) {
		return installedModules[moduleId].exports;
	}
	// Create a new module (and put it into the cache)
	var module = installedModules[moduleId] = {
		i: moduleId,
		l: false,
		exports: {}
	};
/******/
	// Execute the module function
	modules[moduleId].call(module.exports, module, module.exports, __webpack_require__);
/******/
	// Flag the module as loaded
	module.l = true;
/******/
	// Return the exports of the module
	return module.exports;
}
```

#### 仔细分析下入口模块的函数
```js
// 为了便于分析，手动将eval转化为可执行代码
function(module, __webpack_exports__, __webpack_require__) {
    "use strict";
    __webpack_require__.r(__webpack_exports__);
    /* harmony import */
    var _a_js__WEBPACK_IMPORTED_MODULE_0__ = __webpack_require__("./src/a.js");
    Object(_a_js__WEBPACK_IMPORTED_MODULE_0__["default"])();
    Object(_a_js__WEBPACK_IMPORTED_MODULE_0__["default"])();
    Object(_a_js__WEBPACK_IMPORTED_MODULE_0__["default"])();
    Object(_a_js__WEBPACK_IMPORTED_MODULE_0__["default"])();
    Object(_a_js__WEBPACK_IMPORTED_MODULE_0__["default"])();
    //# sourceURL=webpack:///./src/index.js?");
}

// index.js
  import addMyAge from './a.js'
  addMyAge();
  addMyAge();
  addMyAge();
  addMyAge();
  addMyAge();
```
代码很清晰，参数代表已经加载的模块，__webpack_exports__表示本模块对象，等价于common.js规范的exports, __webpack_require__等价于require函数

执行过程是：
1. 先执行__webpack_require__.r()方法，
2. 获取a.js模块返回的模块对象，调用该模块的方法，

可以看到和index.js的逻辑基本一致。这里有两个要注意的点：
1. __webpack_require__.r(),这个方法就是表示这个模块属于ES模块，
```js
// define __esModule on exports
__webpack_require__.r = function(exports) {
	if(typeof Symbol !== 'undefined' && Symbol.toStringTag) {
		Object.defineProperty(exports, Symbol.toStringTag, { value: 'Module' });
	}
	Object.defineProperty(exports, '__esModule', { value: true });
};
```
2. Object()所有的对象，为了保证是可调用的，全部都用Object()转了一下。
3. default,模块export default挂载在了default属性上


### 仔细分析下a.js对应的函数
前面说到，模块第一次被加载会被执行一次，之后被缓存。
```js
// a.js 对应函数
function(module, __webpack_exports__, __webpack_require__) {
    "use strict";
    __webpack_require__.r(__webpack_exports__);
    /* harmony export (binding) */
    // .d函数就是将导出对象上的"addMyAge"属性定义本来就属于它的getter函数
    __webpack_require__.d(__webpack_exports__, "addMyAge", function() {
      return addMyAge;
    });
    let age = 1
    function addMyAge()
      console.log(age++);
    }
    /* harmony default export */
    //如果是default还要再挂载一次
    __webpack_exports__["default"] = (addMyAge);

    //# sourceURL=webpack:///./src/a.js?");
}

// define getter function for harmony exports
__webpack_require__.d = function(exports, name, getter) {
	if(!__webpack_require__.o(exports, name)) {
		Object.defineProperty(exports, name, { enumerable: true, get: getter });
	}
};

// Object.prototype.hasOwnProperty.call
__webpack_require__.o = function(object, property) {
  return Object.prototype.hasOwnProperty.call(object, property);
};
```

#### 闭包的应用
整到这里整个分析过程就差不多了，经过webpack处理后的代码也很清晰了。这里要回顾下之前在你不知道的js里看到的闭包应用。

看一个常见的闭包的例子：
```js
function module1(){
  let age = 0;
  function addAge(){
    age++;
    console.log(age);
  }

  return {
    addAge: addAge,
    default: addAge
  }
}

let mouduleA = module1();
moduleA.addAge(); // 1
moduleA.default(); // 2
```

再扩展一下
```js
var allModules = {}

function require(moduleId){
  if(allModules[moduleId]){
    return allModules[moduleId];
  } else {
    allModules[moduleId] = moduleId(); // 缓存
    return allModules[moduleId];
  }
}

// module1
function module1(allModules, require){
  let age = 0;
  function addAge(){
    age++;
    console.log(age);
  }

  return {
    addAge: addAge,
    default: addAge
  }
}

// module2
function module2(allModules, require){
  let moudle1 = require('moudle1');
  moudle1.default(); // 1
}

require('module2');

// 最后再用IIFE包括一下
(function(){
  // 上面的代码
})()
```


谈到闭包的时候，总绕不开作用域，通过闭包我们可以访问函数外部的变量。其实这个也是如此，但是牵扯到一个问题，就是闭包的使用会导致变量无法回收，这里还要研究下，内存的问题是如何处理的。
