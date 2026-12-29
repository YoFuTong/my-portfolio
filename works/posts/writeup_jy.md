# 极验4滑块验证码逆向

**本项目仅作为 Web 安全、JS 逆向技术学习研究；禁止将代码用于绕过线上业务验证码，严禁用于非法爬虫，请勿用于违法用途。**

## 1 AST反混淆

目标网址：`https://gt4.geetest.com/demov4/slide-float-zh.html`

### 1) 分析混淆方式

将代码下载到本地，我们目前需要先判断混淆方式。

直接看看不出来什么混淆方式，全局搜索`"w"`也搜索不到。

直接全局搜索数组常用的`join`、`tostring`和`parse`方法都找不到，初步猜测是字面量混淆。

这里我们验证一下猜测，在页面js源码里搜索`windows[`和`document[`，找到其中几个打上断点。（为什么这样子测试：js中对象名[属性名或函数名]这种调用方式中括号里面是字符串，
所以为字面量混淆提供了操作空间)

刷新页面重新验证，断点成功命中。

像这样：

![](./asssts1/writeup_jy/writeup_jy-1798123021841.png)

```javascript
var _ᖂᖗᖆᕹ, _ᖘᖀᖄᕷ = document[_ᖚᕵᕶᖗ(208)](_ᕿᖘᖄᕸ(331)), _ᕵᖚᕺᕾ = _ᖚᕵᕶᖗ(223) + _ᖆᖙᕾᕸ;
```

这段代码里`_ᖚᕵᕶᖗ(208)`这个函数调用参数是一个数字字面量，如果是字面量混淆那么它的返回值应该是一个字符串。

控制台里运行这个函数。

![](./asssts1/writeup_jy/writeup_jy-1798123286659.png)

对这个函数进行调试（连续按F11) 最终到这里：

![](./asssts1/writeup_jy/writeup_jy-1798123482100.png)

`$_JCDCN`这个就是解密数组了，`_ᖚᖗᕺᖄ`是一个数组字面量，`$_JCDCN[_ᖚᖗᕺᖄ]`返回一个字符串。

这个就是典型的运行时解密的字面量混淆，`$_JCDCN`根据传入的索引返回对应字符串实现字面量混淆。

### 2) 模拟解密函数执行环境

通过刚才分析我们可以退出解密逻辑：解密函数调用 -> `_ᖚᖗᕺᖄ.$_CQ`函数调用 -> `_ᖚᖗᕺᖄ.$_AD.$_JCCHj`函数调用 -> `$_JCDCN[_ᖚᖗᕺᖄ]`解密数组。

`_ᖚᖗᕺᖄ.$_AD`的`$_AD`函数是挂载在`_ᖚᖗᕺᖄ`对象上的，我们需要找到这个对象

![](./asssts1/writeup_jy/writeup_jy-1798161856917.png)

点击图中`gcaptcha4.js:1`便可以跳转到`_ᖚᖗᕺᖄ`这个对象。

![](./asssts1/writeup_jy/writeup_jy-1798162131507.png)

```javascript
var _ᖂᖗᖆᕹ, _ᖘᖀᖄᕷ = document[_ᖚᕵᕶᖗ(208)](_ᕿᖘᖄᕸ(331)), _ᕵᖚᕺᕾ = _ᖚᕵᕶᖗ(223) + _ᖆᖙᕾᕸ;
```

这行（验证猜测第一次打断点的位置）代码上方可以找到下面这段代码

```javascript
var _ᖚᕵᕶᖗ = _ᖚᖗᕺᖄ.$_CQ
  , _ᕺᕸᖂᖚ = ["$_JHEU"].concat(_ᖚᕵᕶᖗ)
  , _ᕿᖘᖄᕸ = _ᕺᕸᖂᖚ[1];
```

分析一下这段代码，可以发现（这就是一个来回赋值）最终`_ᖚᕵᕶᖗ`,`_ᕿᖘᖄᕸ`都是会引用`_ᖚᖗᕺᖄ.$_CQ`，也就是有两个解密函数，`_ᖚᕵᕶᖗ`，`_ᕿᖘᖄᕸ`，给
它们传入一个数字字面量，它们返回一个解密后的字符串。

并且仔细观察一下页面源码，发现不同作用域都有相同的代码引用，如下面代码

```javascript
var _ᕿᖘᖄᕸ = _ᖚᖗᕺᖄ.$_CQ
  , _ᖚᕵᕵᕵ = ["$_JCEh"].concat(_ᕿᖘᖄᕸ)
  , _ᖂᖗᖆᕹ = _ᖚᕵᕵᕵ[1];
```

逻辑都是一样的，只不过是变量名不一样，这个是`_ᕿᖘᖄᕸ`和`_ᖂᖗᖆᕹ`引用`_ᖚᖗᕺᖄ.$_CQ`。（逻辑相同，就可以使用AST来定位这个逻辑实现定位不同的解密函数。）

现在基本上确定了整个解密流程：
解密函数（如_ᕿᖘᖄᕸ）-> `_ᖚᖗᕺᖄ.$_CQ` -> `_ᖚᖗᕺᖄ.$_AD.$_JCCHj` -> `$_JCDCN[_ᖚᖗᕺᖄ]`

验证一下，我们把上述函数和对象扣下来保存到本地，像这样：

![](./asssts1/writeup_jy/writeup_jy-1798164554020.png)

运行一下没有报错，现在我们再次测试一下本地的`_ᖚᕵᕶᖗ`解密和浏览器里的解密输出是否一致。

![](./asssts1/writeup_jy/writeup_jy-1798164761262.png)
![](./asssts1/writeup_jy/writeup_jy-1798164810242.png)

再次测试一下`_ᕿᖘᖄᕸ`的解密输出，传入相同字面量与`_ᖚᕵᕶᖗ`的输出一致，说明我们目前分析没有问题，并且成功从node环境模拟出解密函数执行环境。

### 3) AST脚本编写

这个就不在赘述了，下面是完整js代码

```javascript
const fs = require('fs');
const parse = require('@babel/parser');
const traverse = require('@babel/traverse').default;
globalThis.types = require('@babel/types');
globalThis.generator = require('@babel/generator').default;

const js_code = fs.readFileSync('01-js初体验\\极验反混淆\\2.js', 'utf-8');
let ast = parse.parse(js_code);


// _ᖚᖗᕺᖄ ->第四个
//_ᖚᖗᕺᖄ.$_AD -> 第一个
// _ᖚᖗᕺᖄ.$_CQ -> 第三个
function jy4_decrypt_str(AST) {
    let eval_code_join = '';
    let mount_func_node = AST.program.body[4];
    // 挂载节点
    let mount_func_code = generator(mount_func_node).code;
    eval_code_join += mount_func_code;
    let AD_func_node = AST.program.body[0];
    let AD_func_code = generator(AD_func_node).code;
    eval_code_join += AD_func_code;
    let CQ_func_node = AST.program.body[2];
    const assignExpr = CQ_func_node.expression;
    let CQ_func_name = generator(assignExpr.left).code;
    let CQ_func_code = generator(CQ_func_node).code;
    eval_code_join += CQ_func_code;
    // console.log(eval_code_join);
    eval(eval_code_join);
    traverse(ast,{
        VariableDeclaration:function(path){
            if(path.node.declarations.length != 3) return;
            let declarations_arr = path.node.declarations;
            if(declarations_arr[0].type !== "VariableDeclarator") return;
            if(declarations_arr[1].type !== "VariableDeclarator") return;
            if(declarations_arr[2].type !== "VariableDeclarator") return;
            // 判断CQ函数名
            if(!declarations_arr[0].init) return;
            if(declarations_arr[0].init.type !== "MemberExpression") return;
            let scope_CQ_name = generator(declarations_arr[0].init).code;
            if(scope_CQ_name !== CQ_func_name) return;
            // console.log(path+'');
            // console.log('===============================');
            eval(path + '');
            let first_decrypt_name = declarations_arr[0].id.name;
            let second_decrypt_name = declarations_arr[2].id.name;
            let first_decrypt_name_bind = path.scope.getBinding(first_decrypt_name);
            let second_decrypt_name_bind = path.scope.getBinding(second_decrypt_name);
            first_decrypt_name_bind.referencePaths.map(function(_path){
                // 判断被引用节点的父path是否存在
                if(!_path.parentPath) return;
                if(_path.parentPath.node.type !== "CallExpression") return;
                if(_path.parentPath.node.arguments.length !== 1) return;
                if(_path.parentPath.node.arguments[0].type !== "NumericLiteral") return;
                let decrypt_value = eval(_path.parentPath + '');
                _path.parentPath.replaceInline(types.valueToNode(decrypt_value));
            })
            second_decrypt_name_bind.referencePaths.map(function(_path){
                // 判断被引用节点的父path是否存在
                if(!_path.parentPath) return;
                if(_path.parentPath.node.type !== "CallExpression") return;
                if(_path.parentPath.node.arguments.length !== 1) return;
                if(_path.parentPath.node.arguments[0].type !== "NumericLiteral") return;
                let decrypt_value = eval(_path.parentPath + '');
                _path.parentPath.replaceInline(types.valueToNode(decrypt_value));
            })
            let next_path = path.getNextSibling();
            let nexts_path = next_path.getNextSibling();
            path.remove();
            next_path.remove();
            nexts_path.remove();
        }
    })
}

jy4_decrypt_str(ast);


let { code } = generator(ast, {
    jsescOption: { minimal: true }
});
fs.writeFile('01-js初体验\\极验反混淆\\3.js', code, (err) => {
    if (err) console.error(err);
});
```

运行完之后把还原后的代码与网页源代码替换，并重新刷新页面验证，成功抓到替换代码后的数据包。

![](./asssts1/writeup_jy/writeup_jy-1798172828255.png)

虽然反混淆之后代码的变量名仍然有乱码，但是核心函数名已经还原了，可读性相比原来已经大大提升了。

## 2 `w`参数逆向

全局搜索`callback`，成功在第4251行找到我们想要的代码

![](./asssts1/writeup_jy/writeup_jy-1798178358673.png)

```javascript
l = {
      callback: "",
      captcha_id: _ᕿᖘᖄᕸ["captchaId"],
      challenge: _ᕿᖘᖄᕸ["challenge"],
      client_type: _ᕿᖘᖄᕸ["clientType"],
      lot_number: _ᕿᖘᖄᕸ["lotNumber"],
      risk_type: _ᕿᖘᖄᕸ["riskType"],
      payload: _ᕿᖘᖄᕸ["payload"],
      process_token: _ᕿᖘᖄᕸ["processToken"],
      payload_protocol: _ᕿᖘᖄᕸ["payloadProtocol"],
      pt: _ᕿᖘᖄᕸ["pt"],
      w: h
    };
```

```javascript
h = (0, _ᖚᖁᖘᕶ["default"])(_ᕵᖗᕵᖉ["default"]["stringify"](_ᖆᖙᕾᕸ), _ᖘᖀᖄᕷ),
```

`w` 的值是来自这个`h`,在`h`这一行打断点。

把`h`那段代码简化成`_ᖚᖁᖘᕶ["default"](_ᕵᖗᕵᖉ["default"]["stringify"](_ᖆᖙᕾᕸ), _ᖘᖀᖄᕷ)`，在控制台运行成功拿到`w`的值。

我们先看一下第一个参数`_ᕵᖗᕵᖉ["default"]["stringify"](_ᖆᖙᕾᕸ)`，在控制台运行可以拿到下面这个json转的字符串，`_ᖆᖙᕾᕸ`是这个json。

```json
{
  "2537": "a03725",
  "setLeft": 196,
  "passtime": 2310,
  "userresponse": 196.84375691869295,
  "device_id": "",
  "lot_number": "a30917aa550c4c51a25fcea03725ceed",
  "pow_msg": "1|0|sha256|2026-12-25 14:24:11.472478+08:00|54088bb07d2df3c46b79f80300b0abbe|a30917aa550c4c51a25fcea03725ceed||d4566bae081ebbc5",
  "pow_sign": "30d783e465d4d4023f20901f69443dc79a9b7e2c60c89e5d352546daa656e6ca",
  "geetest": "captcha",
  "lang": "zh",
  "ep": "123",
  "biht": "1426265548",
  "gee_guard": {
    "roe": {
      "aup": "3",
      "sep": "3",
      "egp": "3",
      "auh": "3",
      "rew": "3",
      "snh": "3",
      "res": "3",
      "cdc": "3"
    }
  },
  "2cHF": "TKcO",
  "em": {
    "ph": 0,
    "cp": 0,
    "ek": "11",
    "wd": 1,
    "nt": 0,
    "si": 0,
    "sc": 0
  },
  "nd": [
    0,
    0,
    0,
    0,
    0,
    0,
    0
  ],
  "tc": {
    "mtp": 0,
    "te": false,
    "ts": false
  },
  "tz": {
    "name": "Asia/Shanghai",
    "offset": 480
  },
  "ce": {
    "v": 1,
    "g1": 8,
    "g2": 16,
    "g3": null,
    "g8": null,
    "g17": null,
    "s": {
      "g1": 0,
      "g2": 0,
      "g3": 2,
      "g8": 2,
      "g17": 2
    }
  },
  "cd": [
    1,
    1,
    0
  ],
  "td_sign": "9e2410533c16904476a49dadb77d5800e8c904363f3858dce3351d152fd428c0"
}
```

分析上述参数： `lot_number`：来自验证码初始化响应，不是自己随便造
，`pow_msg`：JS 组装，里面时间、随机串、lot_number 都在里面
，`pow_sign`：由 `pow_msg` 计算，重点逆向目标
，`td_sign`：整包校验签名，重点逆向目标
，`setLeft`：验证码下发 / 打码识别
，`userresponse`、`passtime`：滑动模拟产生

这个弄完之后我们还需要看一下`_ᖚᖁᖘᕶ["default"]`这个函数是干什么的。

![](./asssts1/writeup_jy/writeup_jy-1798182405381.png)

控制台运行之后点击这个函数便跳转到了这里。

![](./asssts1/writeup_jy/writeup_jy-1798182456152.png)

```javascript
function r(_ᖆᖙᕾᕸ, _ᖚᕵᕶᖗ) {
    var _ᕿᖘᖄᕸ = _ᖚᖗᕺᖄ.$_DL()[4][16];
    for (; _ᕿᖘᖄᕸ !== _ᖚᖗᕺᖄ.$_DL()[12][14];) {
      switch (_ᕿᖘᖄᕸ) {
        case _ᖚᖗᕺᖄ.$_DL()[12][16]:
          var n = _ᖚᕵᕶᖗ["options"];
          if (!n["pt"] || "0" === n["pt"]) return _ᖘᖀᖄᕷ["default"]["urlsafe_encode"](_ᖆᖙᕾᕸ);
          _ᕿᖘᖄᕸ = _ᖚᖗᕺᖄ.$_DL()[8][15];
          break;
        case _ᖚᖗᕺᖄ.$_DL()[2][15]:
          var i = (0, _ᕶᖂᖉᕺ["guid"])(),
            _ᖂᕹᕴᖁ = new _ᕶᖂᖉᕺ["$_BHh"](["1", "2"]),
            s = {
              1: {
                symmetrical: _ᖗᕹᖃᖘ["default"],
                asymmetric: new _ᕵᖄᕶᕷ["default"]()
              },
              2: {
                symmetrical: new _ᕾᕵᖆᕴ["default"]({
                  key: i,
                  mode: "cbc",
                  iv: "0000000000000000"
                }),
                asymmetric: _ᖉᕴᖆᕹ["default"]
              }
            };
          if (_ᖂᕹᕴᖁ["$_DCB"](n["pt"])) {
            var o = "1" === n["pt"],
              a = n["pt"],
              u = s[a]["asymmetric"]["encrypt"](i);
            while (o && (!u || 256 !== u["length"])) i = (0, _ᕶᖂᖉᕺ["guid"])(), u = new _ᕵᖄᕶᕷ["default"]()["encrypt"](i);
            var c = s[a]["symmetrical"]["encrypt"](_ᖆᖙᕾᕸ, i);
            return (0, _ᕶᖂᖉᕺ["arrayToHex"])(c) + u;
          }
          _ᕿᖘᖄᕸ = _ᖚᖗᕺᖄ.$_DL()[0][14];
          break;
      }
    }
  }
```

这个函数里有这一行代码`var _ᕿᖘᖄᕸ = _ᖚᖗᕺᖄ.$_DL()[4][16];`,就是取`_ᖚᖗᕺᖄ`对象的一个属性，控制台运行看一下是什么。

运行之后发现是一个特别大的数组，我们先不管它。

简单分析一下函数逻辑：
i = guid()：生成一个 16 位十六进制字符串，它同时充当 AES 的密钥和 RSA 的明文；

构造 s 对象，里面按 pt 的值分了 1 和 2 两套配置，每套都包含一个 symmetrical（对称加密器）和一个 asymmetric（非对称加密器）

然后先用非对称加密器加密 GUID：u = s[a]["asymmetric"]["encrypt"](i)。

特别地，当 pt === "1" 时，代码里有一个重试循环：while (o && (!u || 256 !== u["length"]))，意思是如果 RSA 密文长度不是 256 个 Hex 字符，就重新生成 GUID 并重新加密，直到满足长度要求。这对应 1024 位 RSA（256 hex = 1024 bit）。

再用对称加密器加密业务数据：c = s[a]["symmetrical"]["encrypt"](_ᖆᖙᕾᕸ, i)，把 JSON 字符串用 AES 加密，密钥还是同一个 GUID i。

最后`arrayToHex(c) + u`把值拼接返回。

这里经过多次测试，pt最终走的是1分支，在pt=1时控制台运行`_ᖗᕹᖃᖘ["default"].encrypt(data, key, cfg)`

根据控制台输出可以确认是标准 CryptoJS AES-CBC， 默认 PKCS7 padding
，key 是 16 字符 ASCII（i.encode("ascii")）， iv 是 16 个 ASCII '0'，
输出字节数组长度 992（对应明文填充后 992 字节）。


在`return (0, _ᕶᖂᖉᕺ["arrayToHex"])(c) + u;`这里打断点跳转到`arrayToHex`

```javascript
_ᖆᖙᕾᕸ["arrayToHex"] = function (_ᖂᕹᕴᖁ) {
    for (var e = [], n = 0, i = 0; i < 2 * _ᖂᕹᕴᖁ["length"]; i += 2)
        e[i >>> 3] |= parseInt(_ᖂᕹᕴᖁ[n], 10) << 24 - i % 8 * 4, n++;
    for (var r = [], s = 0; s < _ᖂᕹᕴᖁ["length"]; s++) {
        var o = e[s >>> 2] >>> 24 - s % 4 * 8 & 255;
        r["push"]((o >>> 4)["toString"](16), (15 & o)["toString"](16));
    }
    return r["join"]("");
};
```

分析：
输入是十进制字节数组

大端拼 32 位 word，再逐字节拆成高低半字节

小写、无前导零丢失问题

Python 等价：bytes(c).hex()

`new _ᕵᖄᕶᕷ["default"]()`和`new _ᕾᕵᖆᕴ["default"]`断点按F11跳转到函数位置

```javascript
function _ᕹᖆᖙᖙ() {
      var _ᖆᖙᕾᕸ = _ᖚᖗᕺᖄ.$_DL()[2][16];
      for (; _ᖆᖙᕾᕸ !== _ᖚᖗᕺᖄ.$_DL()[10][14];) {
        switch (_ᖆᖙᕾᕸ) {
          case _ᖚᖗᕺᖄ.$_DL()[10][16]:
            this["n"] = null, this["e"] = 0, this["d"] = null, this["p"] = null, this["q"] = null, this["dmp1"] = null, this["dmq1"] = null, this["coeff"] = null;
            _ᖆᖙᕾᕸ = _ᖚᖗᕺᖄ.$_DL()[10][15];
            break;
          case _ᖚᖗᕺᖄ.$_DL()[2][15]:
            this["setPublic"]("00C1E3934D1614465B33053E7F48EE4EC87B14B95EF88947713D25EECBFF7E74C7977D02DC1D9451F79DD5D1C10C29ACB6A9B4D6FB7D0A0279B6719E1772565F09AF627715919221AEF91899CAE08C0D686D748B20A3603BE2318CA6BC2B59706592A9219D0BF05C9F65023A21D2330807252AE0066D59CEEFA5F2748EA80BAB81", "10001");
            _ᖆᖙᕾᕸ = _ᖚᖗᕺᖄ.$_DL()[12][14];
            break;
        }
      }
    }
    
function t(_ᖆᖙᕾᕸ) {
      var _ᕺᕸᖂᖚ = _ᖚᖗᕺᖄ.$_DL()[4][16];
      for (; _ᕺᕸᖂᖚ !== _ᖚᖗᕺᖄ.$_DL()[12][13];) {
        switch (_ᕺᕸᖂᖚ) {
          case _ᖚᖗᕺᖄ.$_DL()[8][16]:
            var e = _ᕿᖘᖄᕸ(_ᖆᖙᕾᕸ["key"]);
            if (16 !== e["length"]) throw new Error("key should be a 16 bytes string");
            _ᕺᕸᖂᖚ = _ᖚᖗᕺᖄ.$_DL()[0][15];
            break;
          case _ᖚᖗᕺᖄ.$_DL()[2][15]:
            this["key"] = e;
            var n = new Array(0);
            _ᕺᕸᖂᖚ = _ᖚᖗᕺᖄ.$_DL()[6][14];
            break;
          case _ᖚᖗᕺᖄ.$_DL()[10][14]:
            if (_ᖆᖙᕾᕸ["iv"] !== undefined && null !== _ᖆᖙᕾᕸ["iv"] && 16 !== (n = _ᕿᖘᖄᕸ(_ᖆᖙᕾᕸ["iv"]))["length"]) throw new Error("iv should be a 16 bytes string");
            this["iv"] = n, this["mode"] = "cbc", this["cipherType"] = "base64", this["encryptRoundKeys"] = new Array(32), this["spawnEncryptRoundKeys"](), this["decryptRoundKeys"] = this["encryptRoundKeys"]["slice"](), this["decryptRoundKeys"]["reverse"]();
            _ᕺᕸᖂᖚ = _ᖚᖗᕺᖄ.$_DL()[0][13];
            break;
        }
      }
    }
    
```

这里是s里面的两套加密算法，

全局搜索`_ᕿᖘᖄᕸ`找到这个函数

```javascript
var _ᕿᖘᖄᕸ = function _ᖂᕹᕴᖁ(_ᖆᖙᕾᕸ) {
    var _ᖂᖗᖆᕹ, _ᖘᖀᖄᕷ, _ᕵᖚᕺᕾ = new Array();
    _ᖂᖗᖆᕹ = _ᖆᖙᕾᕸ["length"];
    for (var r = 0; r < _ᖂᖗᖆᕹ; r++)
        65536 <= (_ᖘᖀᖄᕷ = _ᖆᖙᕾᕸ["charCodeAt"](r)) && _ᖘᖀᖄᕷ <= 1114111
            ? (_ᕵᖚᕺᕾ["push"](_ᖘᖀᖄᕷ >> 18 & 7 | 240), ...)
            : 2048 <= _ᖘᖀᖄᕷ && _ᖘᖀᖄᕷ <= 65535
            ? (...)
            : 128 <= _ᖘᖀᖄᕷ && _ᖘᖀᖄᕷ <= 2047
            ? (...)
            : _ᕵᖚᕺᕾ["push"](255 & _ᖘᖀᖄᕷ);
    return _ᕵᖚᕺᕾ;
};
```

分析结论：

就是标准 UTF-8 编码

guid、"0000000000000000"、JSON 字符串转字节都走它

Python 等价：s.encode("utf-8")

特别确认：iv = "0000000000000000" 转成 16 个 0x30，不是零字节

现在r函数逻辑基本上都清楚了，下面是整理后的r函数等价js逻辑。

```javascript
function r(S, ctx) {
    var n = ctx.options;
    if (!n.pt || n.pt === "0") {
        return urlsafe_encode(S);
    }
    var i = guid();
    var checker = new $_BHh(["1", "2"]);
    var s = { /* 1 和 2 两套配置 */ };

    if (checker.$_DCB(n.pt)) {
        var a = n.pt;
        var u = s[a].asymmetric.encrypt(i);
        if (a === "1") {
            while (!u || u.length !== 256) {
                i = guid();
                u = new RSA().encrypt(i);
            }
        }
        var c = s[a].symmetrical.encrypt(S, i);
        return arrayToHex(c) + u;
    }
}
```

复现后的python脚本

```python
from Cryptodome.Cipher import AES
from Cryptodome.Util.Padding import pad

# 前端扣下来的json
json_str = r'{"setLeft":221,"passtime":534,"userresponse":221.69627693383234,"device_id":"","lot_number":"f0f7950ceb0c4c86a7b2775a72cd0e9c","pow_msg":"1|0|sha256|2026-12-25 16:54:55.871854+08:00|54088bb07d2df3c46b79f80300b0abbe|f0f7950ceb0c4c86a7b2775a72cd0e9c||5519e4478732f74c","pow_sign":"f5b0c4351716ebb6ec5fb8409a8a5a78f9d6ad9c8d572ddaec0bf1995500c466","geetest":"captcha","lang":"zh","ep":"123","biht":"1426265548","gee_guard":{"roe":{"aup":"3","sep":"3","egp":"3","auh":"3","rew":"3","snh":"3","res":"3","cdc":"3"}},"2cHF":"TKcO","cd72":"5a72cd","em":{"ph":0,"cp":0,"ek":"11","wd":1,"nt":0,"si":0,"sc":0},"nd":[0,0,0,0,0,0,0],"tc":{"mtp":0,"te":false,"ts":false},"tz":{"name":"Asia/Shanghai","offset":480},"ce":{"v":1,"g1":8,"g2":16,"g3":[1549,872],"g8":"Win32","g17":{"v5":"ANGLE (Intel, Intel(R) HD Graphics 530 (0x0000191B) Direct3D11 vs_5_0 ps_5_0, D3D11)"},"s":{"g1":0,"g2":0,"g3":0,"g8":0,"g17":0}},"cd":[1,1,0],"td_sign":"932f6a02603d05c85dfebe0bb64865a23eff432f5845f6a4855861488a859337"}'

# 前端扣下来的i(随机数)
i = '357f1553bb3dab6a'

key = i.encode("ascii")                # 16 bytes
iv = b"0" * 16

# a 是前端扣下来的w值，注意这个w要与json和i是同一次测试中生成的
a = 'ff684a86158c3d8ae217932e27459ddf182f62bd67910eb26797e2f726cdcb4f275279a94545ced9da8e64169585f877d69cf97d6cf4d8e9ce254c3a714828416ca69f5367f3ede63d92dc3dc0d387f9e8d2d8ca51eccd7b3197dc8af6cd63c336a2142f156f0047357c88557f6541ca321f77d688f735f51be564c0f50f4e3b2087158e09a3067f103c213e2b0074ef0c559423c119f2c95d397610ec90e249ac570911b51a48e950eb2a3008d07de070c5279b5e484b2157d848e3e5b9189ebf44881d500a377ca1a8b3541c97c74e3ee95649773e788f4277976d8224028985ddbbe6b108bb986f51b74b99c4f07d8bf675a3850812ce2125869ee51be29e9dc7224bd6919a92859a9e5635155694e974ee1a0037beecb0098ccb8c690644102a650a0eb1a7744bdb4c2793ff1ea8c7278b13237542aa2c3d9554457719c2e19d267ce65e9ce88f4d6760a03d2df70196b2820abda3fe938b34da134a05f6609b66fa347e755e3efdce5920a779c3cee0111b4325abd695dde5aa0cb27f44c769959a8068436847211799af074aef36f6ff71f32f224421b139a52f54d778774ca20f1900fc18458c7b16e5babc3a6e1d7667488ce801cfca89ff898bce118484631c9e1451592df90dc2e2545c15bbb39205ce655e96b80dcd605598d6d880e0150c22bd42b95cb2a58fb2e89e8f5606314e58f8ebb16382cbaee256f3e3745afb3723eb47d7329801b74f024181b8137da020a6a3f2ccfd86b0c2c339c1a00a48d55fbeb41cd2436d93fb8394bd4244217a529c55caff5cd8e0a2c53d0d473c0daf27162a35305ff513140db117893905a738ab450f0f9bbb78d6a6218cc155dd33fb225b68ede86938a1a1487b4ced292058c5f9a5cd0bb28181db08071b97759b75011e547f4785462fb3787129fba012ddeaf3eca9c3f6634f998c687d74a80e46072414ce21518ac60f8f2d299568a63b5110deabd7b7f828d7376050301db41f9acb267820018e22a5de97ba113b1908e7e6979efe7aadca079d70d50c389b5b8c2638380deb6870ab2405848e2a86aa4a0c46dfc6c66fa254384991818d838f74a7f2678fdfe20b72d5f7452acee5a10300a8c09f7dcea55cc8c0f4c8e4e0c776e98cfa353d1d7fcc7cd82bdc35d30f8781fea6f44227a8bc87fe89debd3b97ce48605c856e401d251f533a11c48d9fa2953593f106d073ddc00f3c395dc2a4f3b4dd630ee1fcec40ff43f1a25850b9596a1596a2e70efc599c8ef539af31e5fc3067b61b49aa0d0eb0c025ed25fda79acdbeb4e903d1076c3422f8f08aaabb00e3d4a33288ad496ecca55b2d2f8f2dee7fece9e513d5a44af9933c0ced0570eba30c31ec0d4f0c8865e57e620dca34b0955ec9b2fc5cf0203202'

data = pad(json_str.encode("utf-8"), 16)
c = AES.new(key, AES.MODE_CBC, iv).encrypt(data)
print(c.hex())
if a == c.hex():
    print('success')
```

![](./asssts1/writeup_jy/writeup_jy-1798251737607.png)

运行之后终端生成success，说明与前端算法对上了。

现在`w`生成逻辑已经清楚了，下一步就是组装json。

## 3 组装json

### 1) 逆向pow_msg

全局搜索`pow_msg`

![](./asssts1/writeup_jy/writeup_jy-1798253056080.png)
```javascript
_ᖗᕹᖃᖘ = (0, _ᖈᖉᕹᕵ["default"])(_ᖘᖀᖄᕷ, _ᕵᖚᕺᕾ, _ᖂᖗᖆᕹ["hashfunc"], _ᖂᖗᖆᕹ["version"], _ᖂᖗᖆᕹ["bits"], _ᖂᖗᖆᕹ["datetime"], ""), 
    _ᕵᖄᕶᕷ = _ᖗᕹᖃᖘ["pow_msg"],
```

找到这两行代码给他们都打上断点，断点命中，在控制台执行这段简化后的代码
`_ᖈᖉᕹᕵ["default"](_ᖘᖀᖄᕷ, _ᕵᖚᕺᕾ, _ᖂᖗᖆᕹ["hashfunc"], _ᖂᖗᖆᕹ["version"], _ᖂᖗᖆᕹ["bits"], _ᖂᖗᖆᕹ["datetime"]`

![](./asssts1/writeup_jy/writeup_jy-1798253253779.png)

发现它返回了pow_msg和pow_sign。

在断点位置按下F11跳转到代码所在位置。

![](./asssts1/writeup_jy/writeup_jy-1798253380638.png)

```javascript
function i(_ᖆᖙᕾᕸ, _ᖚᕵᕶᖗ, _ᕿᖘᖄᕸ, _ᖂᕹᕴᖁ, _ᖂᖗᖆᕹ, _ᖗᕹᖃᖘ, _ᕵᖄᕶᕷ) {
    var _ᕾᕵᖆᕴ = _ᖚᖗᕺᖄ.$_DL()[14][16];
    for (; _ᕾᕵᖆᕴ !== _ᖚᖗᕺᖄ.$_DL()[12][14];) {
      switch (_ᕾᕵᖆᕴ) {
        case _ᖚᖗᕺᖄ.$_DL()[14][16]:
          var a = _ᖂᖗᖆᕹ % 4,
            u = parseInt(_ᖂᖗᖆᕹ / 4, 10),
            c = function _ᖂᕹᕴᖁ(_ᖆᖙᕾᕸ, _ᖚᕵᕶᖗ) {
              return new Array(_ᖚᕵᕶᖗ + 1)["join"](_ᖆᖙᕾᕸ);
            }("0", u),
            _ = _ᖂᕹᕴᖁ + "|" + _ᖂᖗᖆᕹ + "|" + _ᕿᖘᖄᕸ + "|" + _ᖗᕹᖃᖘ + "|" + _ᖚᕵᕶᖗ + "|" + _ᖆᖙᕾᕸ + "|" + _ᕵᖄᕶᕷ + "|";
          _ᕾᕵᖆᕴ = _ᖚᖗᕺᖄ.$_DL()[14][15];
          break;
        case _ᖚᖗᕺᖄ.$_DL()[6][15]:
          while (1) {
            var h = (0, _ᕵᖚᕺᕾ["guid"])(),
              l = _ + h,
              p = void 0;
            switch (_ᕿᖘᖄᕸ) {
              case "md5":
                p = new _ᖘᖀᖄᕷ["default"]["MD5"]()["hex"](l);
                break;
              case "sha1":
                p = new _ᖘᖀᖄᕷ["default"]["SHA1"]()["hex"](l);
                break;
              case "sha256":
                p = new _ᖘᖀᖄᕷ["default"]["SHA256"]()["hex"](l);
            }
            if (0 == a) {
              if (0 === p["indexOf"](c)) return {
                pow_msg: _ + h,
                pow_sign: p
              };
            } else if (0 === p["indexOf"](c)) {
              var f = void 0,
                d = p[u];
              switch (a) {
                case 1:
                  f = 7;
                  break;
                case 2:
                  f = 3;
                  break;
                case 3:
                  f = 1;
              }
              if (d <= f) return {
                pow_msg: _ + h,
                pow_sign: p
              };
            }
          }
          _ᕾᕵᖆᕴ = _ᖚᖗᕺᖄ.$_DL()[14][14];
          break;
      }
    }
  }
```
整体逻辑是：拼一段固定前缀 + 16位随机 hex，然后对整串做哈希，根据难度位判断是否满足前导零条件，满足就返回。

![](./asssts1/writeup_jy/writeup_jy-1798253710784.png)

控制台挨个执行这些参数，基本上确认了该函数参数是

```javascript
_ᕵᖄᕶᕷ["default"](
    lot_number,          // "8b2fdc1361484a389c18a5b41c2b72e6"
    captcha_id,          // "54088bb07d2df3c46b79f80300b0abbe"
    _ᔊᕙᕶ["hashfunc"],   // "sha256"
    _ᔊᕙᕶ["version"],    // "1"
    _ᔊᕙᕶ["bits"],       // 0
    _ᔊᕙᕶ["datetime"],   // "2026-12-26 10:41:09.536818+08:00"
    ""                   // extra
)
```

分析js逻辑确定pow_msg生成规则`pow_msg = 版本|难度|算法|时间戳|captcha_id|lot_number||guid`。

python复现

```python
import hashlib

captcha_id = "54088bb07d2df3c46b79f80300b0abbe"
lot_number = "8b2fdc1361484a389c18a5b41c2b72e6"
datetime_str = "2026-12-26 10:41:09.536818+08:00"
guid = "cc85a81b5e3fe409"

pow_msg = f"1|0|sha256|{datetime_str}|{captcha_id}|{lot_number}||{guid}"
pow_sign = hashlib.sha256(pow_msg.encode("utf-8")).hexdigest()

print(pow_msg)
print(pow_sign)
# 应等于 1529d0090deb7bce28c80814c21669356bcec0ce150f3107f954b08e0e86e02
```

目前还需要确认datetime是哪里来的，是js动态生成的还是怎么说。

![](./asssts1/writeup_jy/writeup_jy-1798254832051.png)
![](./asssts1/writeup_jy/writeup_jy-1798254866721.png)

从js里的`_ᖂᖗᖆᕹ = _ᖚᕵᕵᕵ["powDetail"],`和数据包里的`pow_detail`基本上可以确认datetime是由服务端下发，在上一个数据包里。

注意了这里不仅`datetime`是服务端下发，`bits`实测也是，甚至整个`pow_detail`都是服务端下发，
建议后续请求时`pow_detail`去`load`接口拿，不建议写死。

### 2) 逆向userresponse

全局搜索`userresponse`就可以找到

```javascript
var _ᖉᕴᖆᕹ = {
        setLeft: _ᕾᕵᖆᕴ,
        passtime: _ᖗᕹᖃᖘ,
        userresponse: _ᕾᕵᖆᕴ / _ᖚᕵᕵᕵ["$_BJIB"] + 2
      };
```

控制台运行`_ᖚᕵᕵᕵ["$_BJIB"]`得到`1.0059342064615884`

所以`userresponse`=`setLeft`/`1.0059342064615884`+2

### 3) 逆向键值对

![](./asssts1/writeup_jy/writeup_jy-1798510982397.png)

经过多次测试，`"2cHF": "TKcO"`是固定的，`"f3db": "73dbf3"`动态的需要
逆向。

![](./asssts1/writeup_jy/writeup_jy-1798508696838.png)

这里这个`u`，存的就是键值对。

```javascript
var s = (0, _ᖉᕴᖆᕹ["getStringByIndexes"])(_ᕿᖘᖄᕸ["lot"], _ᕿᖘᖄᕸ["lotNumber"]),
        o = (0, _ᖉᕴᖆᕹ["getStringByIndexes"])(_ᕿᖘᖄᕸ["lotRes"], _ᕿᖘᖄᕸ["lotNumber"]),
        a = s["split"]("."),
        u = {};
```

![](./asssts1/writeup_jy/writeup_jy-1798510849655.png)

跳转进入` _ᖉᕴᖆᕹ["getStringByIndexes"]`里面

```javascript
_ᖆᖙᕾᕸ["getStringByIndexes"] = function _ᖂᕹᕴᖁ(_ᖆᖙᕾᕸ, _ᖚᕵᕶᖗ) {
        return _ᖆᖙᕾᕸ["$_BIb"](function (_ᖂᕹᕴᖁ) {
          return _ᖂᕹᕴᖁ["$_BIb"](function (_ᖂᕹᕴᖁ) {
            var _ᖂᖗᖆᕹ = _ᖂᕹᕴᖁ["$_BJi"],
              _ᖘᖀᖄᕷ = _ᖂᖗᖆᕹ[0],
              _ᕵᖚᕺᕾ = 1 < _ᖂᖗᖆᕹ["length"] ? _ᖂᖗᖆᕹ[1] + 1 : _ᖂᖗᖆᕹ[0] + 1;
            return _ᖚᕵᕶᖗ["slice"](_ᖘᖀᖄᕷ, _ᕵᖚᕺᕾ);
          })["$_CAh"]("");
        })["$_CAh"](".");
```

经过验证，发现`lot.$_BJi[0].$_BJi = [
  { $_BJi: [26, 27] },
  { $_BJi: [24, 25] }
]`这个是不变的，`lotRes.$_BJi[0].$_BJi = [
  { $_BJi: [22, 27] }
]`这个也是不变的

分析代码，根据控制台输出大致得出规则：把 $_BJi 里的数字当成闭区间下标，从 lotNumber 里切片；同一组内直接拼起来，不同组之间用 . 连接。

```python
def get_u(lot_number: str) -> dict:
    # key: 先取 [26, 27] 闭区间，再取 [24, 25] 闭区间，顺序拼接
    key = lot_number[26:28] + lot_number[24:26]

    # value: 取 [22, 27] 闭区间
    value = lot_number[22:28]

    return {key: value}
```

### 4) 逆向td_sign

全局搜索`td_sign`,找到之后打上断点。

![](./asssts1/writeup_jy/writeup_jy-1798255820813.png)

![](./asssts1/writeup_jy/writeup_jy-1798255837676.png)

控制台把代码拆分参数，确认`_ᖂᕹᕴᖁ["td_sign"] = new _ᖘᖀᖄᕷ["default"]["SHA256"]()["hex_hmac"](_ᖆᖙᕾᕸ, n)`这个就是`td_sign`，
上面分析我们已经知道`_ᕵᖄᕶᕷ = options["lotNumber"]`，第二个参数n就是td本身，我们需要看一下它是怎么来的。

这个是等价的`td_sign`js代码。
```javascript
td_sign = HMAC-SHA256(key = lot_number, message = n)
```

### 5) 逆向td

![](./asssts1/writeup_jy/writeup_jy-1798257217219.png)

回到这里:

```javascript
var _ = (0, _ᕵᕶᕵᖘ["default"])(_ᖆᖙᕾᕸ, _ᕿᖘᖄᕸ["lotNumber"]),
_ && (l["td"] = _), 
```

这些js片段可以看出，td是`_`赋值的，我们在这里打断点
跳转到这个函数。

![](./asssts1/writeup_jy/writeup_jy-1798257572589.png)

这里`var n = _ᖂᕹᕴᖁ["new_track"];`看出来`td`就是`_ᖂᕹᕴᖁ`对象的`"new_track"`属性。
我们全局搜索这个属性。

![](./asssts1/writeup_jy/writeup_jy-1798257736228.png)

在这里，这个`r`变量赋值了。

![](./asssts1/writeup_jy/writeup_jy-1798258085581.png)

`_ᖚᕵᕶᖗ && _ᖚᕵᕶᖗ["finish"](_ᕺᕸᖂᖚ)`这个是轨迹，在断点位置F11跳转到该函数。

```javascript
function _ᖗᕹᖃᖘ(_ᖂᕹᕴᖁ) {
    var _ᖆᖙᕾᕸ = _ᖚᖗᕺᖄ.$_DL()[14][16];
    for (; _ᖆᖙᕾᕸ !== _ᖚᖗᕺᖄ.$_DL()[14][14];) {
      switch (_ᖆᖙᕾᕸ) {
        case _ᖚᖗᕺᖄ.$_DL()[0][16]:
          if (!_ᖂᕹᕴᖁ) return null;
          _ᖆᖙᕾᕸ = _ᖚᖗᕺᖄ.$_DL()[4][15];
          break;
        case _ᖚᖗᕺᖄ.$_DL()[0][15]:
          try {
            var n = o();
            return n ? (0, _ᖘᖀᖄᕷ["default"])(n["gzipSync"](n["strToU8"](JSON["stringify"](_ᖂᕹᕴᖁ)))) : null;
          } catch (e) {
            return null;
          }
          _ᖆᖙᕾᕸ = _ᖚᖗᕺᖄ.$_DL()[2][14];
          break;
      }
    }
  }
```

简单解释一下：
`_ᖗᕹᖃᖘ["finish"](_ᔊᕙᕶ)` 返回完整轨迹对象

`JSON["stringify"](obj)` → 紧凑 JSON 字符串（无空格）。

`n["strToU8"](...)` → UTF-8 字节数组（fflate 的 API）。

`n["gzipSync"](...)` → gzip 压缩（fflate 实现）。

`(0, _ᖘᖀᖄᕷ["default"])(...)` → 将 gzip 字节转成 Base64URL 无填充字符串（截图里有 _、-，无 =，开头 H4sIA...）。

这个返回的字符串就是 td（之前控制台里的 n，长度约 728）。

python复现：

```javascript
import json, gzip, base64

def build_td(track: dict) -> str:
    raw = json.dumps(track, ensure_ascii=False, separators=(",", ":")).encode("utf-8")
    compressed = gzip.compress(raw, mtime=0)   # fflate 也会写 gzip 头；mtime=0 保证确定性
    td = base64.urlsafe_b64encode(compressed).decode("ascii").rstrip("=")
    return td
```

ok现在整个链路完全闭环

|模块|	状态|
|---|----|
|load 响应解析（lot_number、captcha_id、pow_detail、pt=1）|	完成
|pow_msg / pow_sign	|完成。  从 pow_detail + guid16 拼装并 SHA256
|轨迹对象 {m,w,h,s,e,p} 构造与 setLeft 对齐	|完成
|td：紧凑 JSON → gzip → base64url 无填充	|完成
|td_sign：HMAC-SHA256(lot_number, td)	|完成
|w：AES-128-CBC(PKCS7, key=guid ASCII, iv=b"0"*16) + RSA-PKCS#1v1.5(guid)	|完成

接下来就是伪造轨迹了。

## 4 轨迹算法逆向

回到这里

```javascript
var r = (0, o["default"])(_ᖚᕵᕶᖗ && _ᖚᕵᕶᖗ["finish"](_ᕺᕸᖂᖚ));
```

把上述代码简化一下`_ᖚᕵᕶᖗ["finish"](_ᕺᕸᖂᖚ)`这个就是生成轨迹的代码，控制台执行
`_ᖚᕵᕶᖗ["finish"]`这个代码点击函数便跳转到代码生成的地方。

```javascript
finish: function (_ᖂᕹᕴᖁ) {
          try {
            return this["$_BHGI"]("end") || this["recordEnd"](_ᖂᕹᕴᖁ), this["getPayload"]();
          } catch (e) {
            return null;
          }
        },
        getPayload: function () {
          try {
            var t = this["$_BHHJ"](this["points"]);
            return t["length"] ? {
              m: this["source"],
              w: this["width"] || 0,
              h: this["height"] || 0,
              s: this["startTime"] || 0,
              e: this["endTime"] || this["startTime"] || 0,
              p: this["$_BHIu"](t)
            } : null;
          } catch (e) {
            return null;
          }
        },
        recordEnd: function (_ᖂᕹᕴᖁ) {
          return this["$_BHEb"](_ᖂᕹᕴᖁ, "end");
        },
        recordDown: function (_ᖂᕹᕴᖁ) {
          return this["$_BHEb"](_ᖂᕹᕴᖁ, "down");
        },
        recordMove: function (_ᖂᕹᕴᖁ) {
          return this["$_BHEb"](_ᖂᕹᕴᖁ, "move");
        },
        $_BHFP: function (_ᖂᕹᕴᖁ, _ᖆᖙᕾᕸ) {
          var _ᖂᖗᖆᕹ = this,
            _ᖘᖀᖄᕷ = _ᖂᖗᖆᕹ["element"];
          _ᖂᕹᕴᖁ["forEach"](function (_ᖂᕹᕴᖁ) {
            _ᖘᖀᖄᕷ["addEventListener"](_ᖂᕹᕴᖁ, _ᖆᖙᕾᕸ), _ᖂᖗᖆᕹ["$_BHCh"]["push"]({
              type: _ᖂᕹᕴᖁ,
              handler: _ᖆᖙᕾᕸ
            });
          });
        },
        $_BHEb: function (_ᖂᕹᕴᖁ, _ᖆᖙᕾᕸ) {
          try {
            return this["$_BHJl"](_ᖂᕹᕴᖁ, _ᖆᖙᕾᕸ);
          } catch (e) {
            return null;
          }
        },
        $_BHJl: function (_ᖂᕹᕴᖁ, _ᖆᖙᕾᕸ) {
          var _ᖂᖗᖆᕹ = this["options"]["now"](),
            _ᖘᖀᖄᕷ = this["$_BIAx"](_ᖂᕹᕴᖁ);
          if (!_ᖘᖀᖄᕷ) return null;
          if (!_ᖘᖀᖄᕷ["source"] && this["source"] || (this["source"] = _ᖘᖀᖄᕷ["source"]), this["startTime"] || (this["startTime"] = _ᖂᖗᖆᕹ, this["$_BIBH"](_ᖘᖀᖄᕷ, "start", _ᖂᖗᖆᕹ)), "down" === _ᖆᖙᕾᕸ) {
            if (this["isPressed"]) return this;
            this["isPressed"] = !0;
          }
          if ("end" === _ᖆᖙᕾᕸ) {
            if (this["$_BHGI"]("end")) return this["endTime"] = _ᖂᖗᖆᕹ, this["isPressed"] = !1, this;
            this["endTime"] = _ᖂᖗᖆᕹ, this["isPressed"] = !1;
          }
          return this["$_BIBH"](_ᖘᖀᖄᕷ, _ᖆᖙᕾᕸ, _ᖂᖗᖆᕹ), this;
        },
        $_BHGI: function (_ᖂᕹᕴᖁ) {
          var _ᖚᕵᕵᕵ = this["points"][this["points"]["length"] - 1];
          return !!_ᖚᕵᕵᕵ && _ᖚᕵᕵᕵ["type"] === _ᖂᕹᕴᖁ;
        },
        $_BIAx: function (_ᖂᕹᕴᖁ) {
          var _ᖚᕵᕵᕵ = this["$_BICj"](),
            _ᖂᖗᖆᕹ = function _ᖂᕹᕴᖁ(_ᖆᖙᕾᕸ) {
              var _ᖂᖗᖆᕹ = _(_ᖆᖙᕾᕸ);
              if (!_ᖂᖗᖆᕹ) return null;
              if ("function" == typeof _ᖆᖙᕾᕸ["$_DGF"] && "function" == typeof _ᖆᖙᕾᕸ["$_DHg"]) {
                var n = _ᖆᖙᕾᕸ["$_DGF"](),
                  i = _ᖆᖙᕾᕸ["$_DHg"]();
                return n < 0 || i < 0 ? null : {
                  clientX: n,
                  clientY: i,
                  pressure: _ᖂᖗᖆᕹ["pressure"]
                };
              }
              if ("number" == typeof _ᖂᖗᖆᕹ["clientX"] && "number" == typeof _ᖂᖗᖆᕹ["clientY"]) return {
                clientX: _ᖂᖗᖆᕹ["clientX"],
                clientY: _ᖂᖗᖆᕹ["clientY"],
                pressure: _ᖂᖗᖆᕹ["pressure"]
              };
              var _ᖘᖀᖄᕷ = _ᖂᖗᖆᕹ["changedTouches"] && _ᖂᖗᖆᕹ["changedTouches"][0] ? _ᖂᖗᖆᕹ["changedTouches"][0] : _ᖂᖗᖆᕹ["touches"] && _ᖂᖗᖆᕹ["touches"][0];
              return _ᖘᖀᖄᕷ ? {
                clientX: _ᖘᖀᖄᕷ["clientX"],
                clientY: _ᖘᖀᖄᕷ["clientY"],
                pressure: _ᖘᖀᖄᕷ["force"]
              } : null;
            }(_ᖂᕹᕴᖁ);
          if (!_ᖚᕵᕵᕵ || !_ᖚᕵᕵᕵ["getBoundingClientRect"] || !_ᖂᖗᖆᕹ) return null;
          var i = _ᖚᕵᕵᕵ["getBoundingClientRect"](),
            r = Math["round"](_ᖂᖗᖆᕹ["clientX"] - i["left"]),
            _ᖘᖀᖄᕷ = Math["round"](_ᖂᖗᖆᕹ["clientY"] - i["top"]),
            _ᕵᖚᕺᕾ = i["right"] - i["left"],
            _ᖗᕹᖃᖘ = i["bottom"] - i["top"];
          if (r < 0 || _ᖘᖀᖄᕷ < 0 || _ᕵᖚᕺᕾ < r || _ᖗᕹᖃᖘ < _ᖘᖀᖄᕷ) return null;
          var _ᕵᖄᕶᕷ = {
            x: r,
            y: _ᖘᖀᖄᕷ,
            width: _ᕵᖚᕺᕾ,
            height: _ᖗᕹᖃᖘ
          };
          return _ᕵᖄᕶᕷ["source"] = h(_ᖂᕹᕴᖁ, this["mode"]), this["width"] = _ᕵᖄᕶᕷ["width"], this["height"] = _ᕵᖄᕶᕷ["height"], "number" == typeof _ᖂᖗᖆᕹ["pressure"] && (_ᕵᖄᕶᕷ["pressure"] = _ᖂᖗᖆᕹ["pressure"]), _ᕵᖄᕶᕷ;
        },
        $_BICj: function () {
          var _ᕿᖘᖄᕸ = function _ᖂᕹᕴᖁ(_ᖆᖙᕾᕸ, _ᖚᕵᕶᖗ) {
            var _ᖘᖀᖄᕷ = _ᖆᖙᕾᕸ,
              _ᕵᖚᕺᕾ = _ᖚᕵᕶᖗ ? "geetest_subitem_" + _ᖚᕵᕶᖗ : "";
            while (_ᖘᖀᖄᕷ) {
              if (_ᕵᖚᕺᕾ && c(_ᖘᖀᖄᕷ, _ᕵᖚᕺᕾ)) return _ᖘᖀᖄᕷ;
              _ᖘᖀᖄᕷ = _ᖘᖀᖄᕷ["parentNode"];
            }
            if (_ᕵᖚᕺᕾ) return l(_ᖆᖙᕾᕸ, _ᕵᖚᕺᕾ);
            _ᖘᖀᖄᕷ = _ᖆᖙᕾᕸ;
            while (_ᖘᖀᖄᕷ) {
              if (c(_ᖘᖀᖄᕷ, "geetest_subitem")) return _ᖘᖀᖄᕷ;
              _ᖘᖀᖄᕷ = _ᖘᖀᖄᕷ["parentNode"];
            }
            return l(_ᖆᖙᕾᕸ, "geetest_subitem") || _ᖆᖙᕾᕸ;
          }(this["element"], this["options"]["hash"]);
          return this["trackArea"] = _ᕿᖘᖄᕸ;
        },
        $_BIBH: function (_ᖂᕹᕴᖁ, _ᖆᖙᕾᕸ, _ᖚᕵᕶᖗ) {
          var _ᖘᖀᖄᕷ = {
            x: _ᖂᕹᕴᖁ["x"],
            y: _ᖂᕹᕴᖁ["y"],
            width: _ᖂᕹᕴᖁ["width"],
            height: _ᖂᕹᕴᖁ["height"],
            t: _ᖚᕵᕶᖗ - this["startTime"],
            type: _ᖆᖙᕾᕸ,
            source: _ᖂᕹᕴᖁ["source"]
          };
          "number" == typeof _ᖂᕹᕴᖁ["pressure"] && (_ᖘᖀᖄᕷ["pressure"] = _ᖂᕹᕴᖁ["pressure"]), this["$_BIDz"](_ᖘᖀᖄᕷ) && this["points"]["push"](_ᖘᖀᖄᕷ);
        },
        $_BIDz: function (_ᖂᕹᕴᖁ) {
          var _ᖚᕵᕵᕵ = this["points"][this["points"]["length"] - 1];
          if (!_ᖚᕵᕵᕵ) return !0;
          if ("move" !== _ᖂᕹᕴᖁ["type"]) return !0;
          var _ᖂᖗᖆᕹ = _ᖂᕹᕴᖁ["x"] - _ᖚᕵᕵᕵ["x"],
            _ᖘᖀᖄᕷ = _ᖂᕹᕴᖁ["y"] - _ᖚᕵᕵᕵ["y"],
            _ᕵᖚᕺᕾ = _ᖂᕹᕴᖁ["t"] - _ᖚᕵᕵᕵ["t"],
            _ᖗᕹᖃᖘ = Math["sqrt"](_ᖂᖗᖆᕹ * _ᖂᖗᖆᕹ + _ᖘᖀᖄᕷ * _ᖘᖀᖄᕷ),
            _ᕵᖄᕶᕷ = this["options"]["sampleInterval"];
          return !(_ᕵᖄᕶᕷ && _ᕵᖚᕺᕾ < _ᕵᖄᕶᕷ) && !(0 === _ᖗᕹᖃᖘ && _ᕵᖚᕺᕾ < this["options"]["stillInterval"]) && (_ᖗᕹᖃᖘ >= this["options"]["minDistance"] || _ᕵᖚᕺᕾ >= this["options"]["stillInterval"]);
        },
        $_BHHJ: function (_ᖂᕹᕴᖁ) {
          var _ᖚᕵᕵᕵ = this["options"]["maxPoints"];
          if (!_ᖚᕵᕵᕵ || _ᖂᕹᕴᖁ["length"] <= _ᖚᕵᕵᕵ) return _ᖂᕹᕴᖁ["slice"]();
          for (var n = _ᖂᕹᕴᖁ[0], i = [], r = [], s = null, o = 1; o < _ᖂᕹᕴᖁ["length"]; o += 1) "move" === _ᖂᕹᕴᖁ[o]["type"] ? r["push"](_ᖂᕹᕴᖁ[o]) : (i["push"](_ᖂᕹᕴᖁ[o]), "end" === _ᖂᕹᕴᖁ[o]["type"] && (s = _ᖂᕹᕴᖁ[o]));
          if (i["length"] >= _ᖚᕵᕵᕵ) return [n]["concat"](i["slice"](-(_ᖚᕵᕵᕵ - 1)));
          var _ᖂᖗᖆᕹ = _ᖚᕵᕵᕵ - i["length"] - 1,
            _ᖘᖀᖄᕷ = [];
          if (s) for (var c = 0; c < r["length"]; c += 1) s["t"] - r[c]["t"] <= this["options"]["keepBeforeClick"] && _ᖘᖀᖄᕷ["push"](r[c]);
          for (var _ = _ᖘᖀᖄᕷ["slice"](-_ᖂᖗᖆᕹ), h = _ᖂᖗᖆᕹ - _["length"], l = r["length"] - 1; 0 < h && 0 <= l; l -= 1) -1 === _["indexOf"](r[l]) && (_["unshift"](r[l]), h -= 1);
          return [n]["concat"](_, i);
        },
        $_BIEz: function (_ᖂᕹᕴᖁ, _ᖆᖙᕾᕸ) {
          if (!_ᖆᖙᕾᕸ) return 0;
          var _ᖂᖗᖆᕹ = _ᖂᕹᕴᖁ / _ᖆᖙᕾᕸ,
            _ᖘᖀᖄᕷ = Math["pow"](10, this["options"]["percentPrecision"]);
          return Math["round"](_ᖂᖗᖆᕹ * _ᖘᖀᖄᕷ) / _ᖘᖀᖄᕷ;
        },
        $_BHIu: function (_ᖂᕹᕴᖁ) {
          for (var e = [], n = 0; n < _ᖂᕹᕴᖁ["length"]; n += 1) {
            var i = _ᖂᕹᕴᖁ[n];
            e["push"]([i["t"], this["$_BIEz"](i["x"], i["width"]), this["$_BIEz"](i["y"], i["height"]), _ᕵᖚᕺᕾ[i["type"]]]);
          }
          return e;
        }
      };
```

轨迹生成代码大概就这些，这些不逐个详细解释了。

主要分为下面4个部分

1.事件绑定与入口

`$_BHFP(types, handler)`：将事件类型批量绑定到 this.element，并把 {type, handler} 存入解绑列表。

`recordDown(event) / recordMove(event) / recordEnd(event)`：对外事件入口，统一转调 $_BHEb(event, "down" | "move" | "end")。

`$_BHEb(event, type)：try/catch` 包装层，实际调用 $_BHJl。

`finish(event)`：轨迹结束入口。若最后一个点已是 end 则跳过记录，否则调用 recordEnd(event)，最后返回 getPayload()。

2.状态机与记录

`$_BHJl(event, type)`：核心记录状态机。

调 `options.now()` 取当前毫秒时间戳；

调 `$_BIAx(event)` 提取坐标信息；

首次记录时设置 `startTime` 并追加 start 点；

管理 `isPressed（down 防重复）、endTime`（end 去重更新）；

调用 `$_BIBH` 构造并尝试写入点。

`$_BHGI(type)`：检查当前 points 最后一个点的 type 是否等于指定值（用于 end 去重）。

`$_BIBH(info, type, now)`：构造原始点 {x, y, width, height, t: now - startTime, type, source, pressure?}，先过 $_BIDz 过滤，通过后 push 进 points。

3.容器与坐标提取

`$_BICj()`：查找轨迹采集容器，优先找带 `geetest_subitem_{hash}` 或 `geetest_subitem class` 的父节点，找不到回退到 this.element，并存到 this.trackArea。

`$_BIAx(event)`：坐标提取与校验。

从事件中读取 clientX/clientY（兼容自定义取坐标方法 $_DGF/$_DHg 以及 touch 的 changedTouches/touches）；

以 `trackArea.getBoundingClientRect()`为基准：

x = round(clientX - rect.left)

y = round(clientY - rect.top)

width = rect.right - rect.left

height = rect.bottom - rect.top

越界返回 null；

写入 this.width/height，并附带 source（PC 鼠标为 1）和 pressure（若有）。

4.过滤、降采样与格式化

`$_BIDz(point)`：移动点过滤/节流。

`$_BHHJ(points)`：点数超过 `maxPoints（150）`时的降采样。

`$_BIEz(value, total)`：归一化公式：
round((value / total) * 10^percentPrecision) / 10^percentPrecision（4 位小数，JS 四舍五入）。

`$_BHIu(points)`：最终格式化 p 数组：
`[t, norm_x, norm_y, typeCode]`，其中状态映射为：
start: 0, move: 1, end: 2, down: 3。

这个是完整的轨迹生成流程：

```text
DOM PointerEvent (down / move / up)
  │
  ├─ 事件入口
  │    recordDown / recordMove / recordEnd
  │      -> $_BHEb -> $_BHJl
  │
  ├─ 取时间与坐标
  │    now = options.now()
  │    info = $_BIAx(event)
  │      -> trackArea = $_BICj()
  │      -> rect = trackArea.getBoundingClientRect()
  │      -> x = round(clientX - rect.left)
  │         y = round(clientY - rect.top)
  │         width/height = rect 宽高
  │         source = 1 (鼠标)
  │
  ├─ 状态机处理
  │    首次: startTime = now, 写入 start(0) 点
  │    down: 防重复 isPressed，写入 down(3) 点
  │    move: 写入 move(1) 点
  │    end: 更新 endTime，写入 end(2) 点（去重）
  │
  ├─ 单点构造与节流
  │    $_BIBH -> point = {x, y, width, height, t, type, source}
  │    $_BIDz(point) 过滤 move：
  │      dt >= 16.67ms
  │      静止时 dt >= 80ms
  │      且 dist >= 2px 或 dt >= 80ms
  │    -> push 到 points
  │
  ├─ 结束与取数据
  │    finish(event)
  │      -> 若末点非 end，则 recordEnd(event)
  │      -> getPayload()
  │
  ├─ 后处理
  │    $_BHHJ(points)  降采样至 maxPoints=150
  │    $_BHIu(filtered)
  │      -> 每点归一化 4 位小数
  │      -> 状态码映射 start:0 / move:1 / end:2 / down:3
  │
  └─ 输出
       { m, w, h, s, e, p }
         │
         ├─ JSON.stringify（紧凑）
         ├─ strToU8 + gzipSync
         ├─ Base64URL（去 '='） -> td
         └─ HMAC-SHA256(lot_number, td) -> td_sign
```

## 5 python请求构造

下面是完整python脚本（Python 版本 ≥3.8)

```python
import json
import random
import time
import gzip
import base64
import hmac
import hashlib
import secrets
import uuid
import io
import math

import requests
from PIL import Image

# 这个不是pip官方库，自行去超级鹰官网下载
from chaojiying import Chaojiying_Client
# CAPTCHA_SLIDE_GAP_COLOR：超级鹰识别代码，9900
from chaojiying import CAPTCHA_SLIDE_GAP_COLOR

from Cryptodome.Cipher import AES
from Cryptodome.Util.Padding import pad

# ===================== 基础配置 =====================

CAPTCHA_ID = "54088bb07d2df3c46b79f80300b0abbe"
CANVAS_W = 300.36553955078125
CANVAS_H = 261.8193054199219

# 极验 pt=1 的 RSA 公钥（1024-bit）
RSA_N = int(
    "C1E3934D1614465B33053E7F48EE4EC87B14B95EF88947713D25EECBFF7E74C"
    "7977D02DC1D9451F79DD5D1C10C29ACB6A9B4D6FB7D0A0279B6719E1772565F0"
    "9AF627715919221AEF91899CAE08C0D686D748B20A3603BE2318CA6BC2B59706"
    "592A9219D0BF05C9F65023A21D2330807252AE0066D59CEEFA5F2748EA80BAB81",
    16
)
RSA_E = 0x10001

HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
        "AppleWebKit/537.36 (KHTML, like Gecko) "
        "Chrome/159.0.0.0 Safari/537.36"
    ),
    "Referer": "https://gt4.geetest.com/",
    "Cookie": (
        "captcha_v4_user=88b33bfab4474a728b9da66d1eb6b0e5; "
        "sensorsdata2015jssdkcross=%7B%22distinct_id%22%3A%221a2abf5e9465e7-"
        "0dbcc96dc644b-26071051-1350728-1a2abf5e9471206%22%2C%22first_id%22"
        "%3A%22%22%2C%22props%22%3A%7B%7D%2C%22%24device_id%22%3A%221a2abf5e"
        "9465e7-0dbcc96dc644b-26071051-1350728-1a2abf5e9471206%22%7D; "
        "Hm_lvt_25b04a5e7a64668b9b88e2711fb5f0c4=1798181350"
    ),
}

session = requests.Session()


# ===================== JSONP 解析 =====================

def parse_jsonp_or_json(text: str):
    text = text.strip()
    if text.startswith("{") or text.startswith("["):
        return json.loads(text)
    left = text.find("(")
    right = text.rfind(")")
    if left == -1 or right == -1 or right <= left:
        raise ValueError(f"无法解析响应: {text[:200]}")
    return json.loads(text[left + 1:right])


# ===================== RSA 加密 =====================

def rsa_encrypt(guid: str) -> str:
    msg = guid.encode("ascii")
    rand_len = 128 - 2 - 1 - len(msg)  # 109
    rand = bytes(secrets.randbelow(255) + 1 for _ in range(rand_len))
    block = b"\x00\x02" + rand + b"\x00" + msg
    c = pow(int.from_bytes(block, "big"), RSA_E, RSA_N)
    u = format(c, "x")
    if len(u) % 2:
        u = "0" + u
    return u


# ===================== load 接口 =====================

def get_gt4_info():
    callback_name = f"geetest_{int(time.time() * 1000)}"
    url = "https://gcaptcha4.geetest.com/load"
    params = {
        "captcha_id": CAPTCHA_ID,
        "challenge": str(uuid.uuid4()),
        "client_type": "web",
        "risk_type": "slide",
        "lang": "zho",
        "callback": callback_name,
    }
    resp = session.get(url, params=params, headers=HEADERS, timeout=15).text
    body = parse_jsonp_or_json(resp)
    data = body["data"]

    print(f"✅ GT4 下发 ypos = {data.get('ypos')}, lot_number = {data.get('lot_number')}")
    return data


def download_img(path: str) -> bytes:
    full_url = f"https://static.geetest.com/{path}"
    r = session.get(full_url, headers=HEADERS, timeout=12)
    print(f"图片请求 status={r.status_code}, len={len(r.content)}")
    if r.status_code != 200 or len(r.content) < 100:
        raise Exception("图片下载异常，不是有效图片")
    return r.content


def get_image_size(img_bytes: bytes):
    im = Image.open(io.BytesIO(img_bytes))
    return im.width, im.height


# ===================== 超级鹰识别 =====================

def parse_cjy_result(res_str: str):
    candidates = []
    for seg in res_str.split("|"):
        nums = list(map(int, seg.split(",")))
        if len(nums) == 4:
            x1, y1, x2, y2 = nums
            candidates.append({
                "cx": (x1 + x2) / 2,
                "cy": (y1 + y2) / 2,
                "x1": x1, "y1": y1, "x2": x2, "y2": y2,
                "w": x2 - x1,
                "h": y2 - y1,
                "raw": seg,
            })
    return candidates


def get_setLeft(gt_data: dict) -> int:
    try:
        print("\nload 返回信息：")
        print(json.dumps(gt_data, indent=2, ensure_ascii=False))

        bg_path = gt_data["bg"]
        slice_path = gt_data["slice"]
        server_ypos = gt_data["ypos"]
        print(f"🎯 服务端基准 ypos = {server_ypos}")

        bg_bytes = download_img(bg_path)
        slice_bytes = download_img(slice_path)

        bg_w, bg_h = get_image_size(bg_bytes)
        slice_w, slice_h = get_image_size(slice_bytes)
        print(f"\n背景尺寸：w={bg_w}, h={bg_h}")
        print(f"滑块 slice 尺寸：w={slice_w}, h={slice_h}")

        cjy = Chaojiying_Client()
        res_str = cjy.identify(bg_bytes, CAPTCHA_SLIDE_GAP_COLOR)
        if not res_str:
            raise RuntimeError("超级鹰识别结果为空")

        print(f"\n超级鹰原始返回：{res_str}")
        candidates = parse_cjy_result(res_str)
        if not candidates:
            raise RuntimeError("解析识别结果失败")

        # 给每个候选增加：与服务端 y 的距离 + 尺寸差
        for item in candidates:
            item["y_diff"] = abs(item["cy"] - server_ypos)
            item["size_diff"] = abs(item["w"] - slice_w) + abs(item["h"] - slice_h)

        print("\n所有候选列表：")
        for idx, p in enumerate(candidates):
            print(
                f"[{idx}] x1={p['x1']}, cx={p['cx']:.2f}, cy={p['cy']:.2f}, "
                f"y_diff={p['y_diff']:.2f}, size_diff={p['size_diff']:.2f}"
            )

        # ========== 这里改成手动输入序号，不再自动筛选 ==========
        while True:
            inp = input("\n👉 请输入要选择的候选序号：")
            try:
                sel_idx = int(inp)
                if 0 <= sel_idx < len(candidates):
                    best = candidates[sel_idx]
                    break
                else:
                    print(f"序号超出范围，范围：0 ~ {len(candidates)-1}")
            except ValueError:
                print("输入无效，请输入数字序号")

        gap_left = best["x1"]
        gap_y = best["cy"]

        print("\n✅ 手动选中缺口：")
        print(f"    框 raw: {best['raw']}")
        print(
            f"    框 x1={gap_left}, w={best['w']}, h={best['h']}，"
            f"y_diff={best['y_diff']:.2f}, size_diff={best['size_diff']:.2f}"
        )
        print(f"    左边缘 x1={gap_left}, 中心 y={gap_y}")

        # 背景图坐标 -> 画布坐标缩放
        scale = CANVAS_W / bg_w if bg_w else 1.0
        gap_left_canvas = gap_left * scale

        # 前端 setLeft = 拖动结束时指针的画布像素 X
        # 指针按下在滑块按钮中心（约 0.153w），拼图块初始左边缘约 0.053w
        # 两者固有偏移约 0.1 * CANVAS_W ≈ 30px，再叠加少量自然落点误差
        pointer_offset = CANVAS_W * 0.1 + random.uniform(0.0, 2.5)
        setLeft = int(round(gap_left_canvas + pointer_offset))

        # 安全范围限制
        setLeft = max(60, min(int(CANVAS_W) - 10, setLeft))

        print(
            f"\nscale={scale:.4f}, gap_left_canvas={gap_left_canvas:.2f}, "
            f"pointer_offset={pointer_offset:.2f}, 预估 setLeft = {setLeft}"
        )
        return setLeft
    except Exception as e:
        print(f"\n❌ get_setLeft 运行异常：{e}")
        raise



# ===================== 轨迹记录器（1:1 还原前端） =====================

# 参数来源前端js

TRACK_OPTIONS = {
    "minDistance": 2,
    "stillInterval": 80,
    "sampleInterval": 16.666666666666668,
    "percentPrecision": 4,
    "maxPoints": 150,
    "keepBeforeClick": 150,
}

TYPE_MAP = {
    "start": 0,
    "move": 1,
    "end": 2,
    "down": 3,
}


def js_round(v: float) -> int:
    """JS Math.round 等价（正数向 +∞ 舍入）"""
    return int(math.floor(v + 0.5))


class TrackRecorder:
    def __init__(self, options=None):
        self.options = options or TRACK_OPTIONS
        self.points = []
        self.source = None
        self.width = 0
        self.height = 0
        self.startTime = 0
        self.endTime = 0
        self.isPressed = False

    def _last_is(self, typ: str) -> bool:
        return bool(self.points) and self.points[-1]["type"] == typ

    def _pass_filter(self, point: dict) -> bool:
        """对应 $_BIDz"""
        if not self.points:
            return True
        if point["type"] != "move":
            return True

        prev = self.points[-1]
        dx = point["x"] - prev["x"]
        dy = point["y"] - prev["y"]
        dt = point["t"] - prev["t"]
        dist = math.sqrt(dx * dx + dy * dy)

        sample_interval = self.options["sampleInterval"]
        still_interval = self.options["stillInterval"]
        min_distance = self.options["minDistance"]

        if sample_interval and dt < sample_interval:
            return False
        if dist == 0 and dt < still_interval:
            return False
        return dist >= min_distance or dt >= still_interval

    def _add_point(self, info: dict, typ: str, now: int):
        """对应 $_BIBH"""
        point = {
            "x": info["x"],
            "y": info["y"],
            "width": info["width"],
            "height": info["height"],
            "t": now - self.startTime,
            "type": typ,
            "source": info["source"],
        }
        if isinstance(info.get("pressure"), (int, float)):
            point["pressure"] = info["pressure"]

        if self._pass_filter(point):
            self.points.append(point)

    def _record(self, info: dict, typ: str, now: int):
        """对应 $_BHJl"""
        if not info:
            return

        if not info.get("source") and self.source:
            pass
        else:
            self.source = info.get("source")

        self.width = info.get("width", self.width)
        self.height = info.get("height", self.height)

        if not self.startTime:
            self.startTime = now
            self._add_point(info, "start", now)

        if typ == "down":
            if self.isPressed:
                return
            self.isPressed = True

        if typ == "end":
            if self._last_is("end"):
                self.endTime = now
                self.isPressed = False
                return
            self.endTime = now
            self.isPressed = False

        self._add_point(info, typ, now)

    def record_down(self, info: dict, now: int):
        self._record(info, "down", now)

    def record_move(self, info: dict, now: int):
        self._record(info, "move", now)

    def record_end(self, info: dict, now: int):
        self._record(info, "end", now)

    def _downsample(self):
        """对应 $_BHHJ"""
        max_points = self.options["maxPoints"]
        keep_before_click = self.options["keepBeforeClick"]
        pts = self.points

        if not max_points or len(pts) <= max_points:
            return pts[:]

        first = pts[0]
        moves = []
        others = []
        end_pt = None

        for p in pts[1:]:
            if p["type"] == "move":
                moves.append(p)
            else:
                others.append(p)
                if p["type"] == "end":
                    end_pt = p

        if len(others) >= max_points:
            return [first] + others[-(max_points - 1):]

        remain = max_points - len(others) - 1
        before_click = []
        if end_pt:
            for p in moves:
                if end_pt["t"] - p["t"] <= keep_before_click:
                    before_click.append(p)

        selected = before_click[-remain:] if remain > 0 else []
        need = remain - len(selected)
        selected_ids = {id(x) for x in selected}

        i = len(moves) - 1
        while need > 0 and i >= 0:
            if id(moves[i]) not in selected_ids:
                selected.insert(0, moves[i])
                selected_ids.add(id(moves[i]))
                need -= 1
            i -= 1

        return [first] + selected + others

    def _normalize(self, value: float, total: float) -> float:
        """对应 $_BIEz"""
        if not total:
            return 0
        precision = self.options["percentPrecision"]
        p = 10 ** precision
        return js_round((value / total) * p) / p

    def _format_points(self, pts):
        """对应 $_BHIu"""
        out = []
        for pt in pts:
            out.append([
                pt["t"],
                self._normalize(pt["x"], pt["width"]),
                self._normalize(pt["y"], pt["height"]),
                TYPE_MAP[pt["type"]],
            ])
        return out

    def get_payload(self):
        """对应 getPayload"""
        filtered = self._downsample()
        if not filtered:
            return None
        return {
            "m": self.source,
            "w": self.width or 0,
            "h": self.height or 0,
            "s": self.startTime or 0,
            "e": self.endTime or self.startTime or 0,
            "p": self._format_points(filtered),
        }


# ===================== 轨迹生成（喂事件给 TrackRecorder） =====================

def generate_track(
    set_left: int,
    w: float = CANVAS_W,
    h: float = CANVAS_H,
):
    """
    模拟真实 pointer 事件喂给 TrackRecorder：
      1. 首次 move 自动生成 start(state=0)
      2. 悬停若干点
      3. 移动到滑块按钮中心并 down(state=3)
      4. 平滑拖动到 set_left，y 同步缓动
      5. 松手 end(state=2)
    """
    rec = TrackRecorder()
    s = int(time.time() * 1000)
    t = 0

    def make_info(x_px: int, y_px: int):
        return {
            "x": int(x_px),
            "y": int(y_px),
            "width": w,
            "height": h,
            "source": 1,
        }

    # 1. 初始悬停（首次 move 会触发 start 点）
    x0 = js_round(random.uniform(0.45, 0.65) * w)
    y0 = js_round(random.uniform(0.02, 0.15) * h)
    rec.record_move(make_info(x0, y0), s + t)

    for dt in (24, 24, 25):
        t += dt
        x0 = max(0, min(int(w), x0 + random.randint(-6, 6)))
        y0 = max(0, min(int(h), y0 + random.randint(-6, 6)))
        rec.record_move(make_info(x0, y0), s + t)

    # 2. 移动到滑块按钮中心（约 0.153w, 0.85h）
    x_down = js_round(random.uniform(0.150, 0.156) * w)
    y_down = js_round(random.uniform(0.840, 0.860) * h)
    t += random.choice([279, 280])
    rec.record_move(make_info(x_down, y_down), s + t)

    # 3. pointerdown -> state=3
    t += random.choice([17, 24, 25])
    rec.record_down(make_info(x_down, y_down), s + t)

    # 4. 主拖动阶段
    end_x = int(set_left)
    if end_x <= x_down + 2:
        raise ValueError(f"异常 setLeft={set_left} <= x_down+2 ({x_down + 2})，请检查识别结果")
    end_x = min(int(w) - 1, end_x)

    end_y = js_round(random.uniform(0.930, 0.990) * h)
    cur_x = x_down
    cur_y = y_down
    steps = random.randint(26, 36)

    for k in range(1, steps + 1):
        if random.random() < 0.18:
            dt = random.choice([32, 40, 48, 50, 65, 88])
        else:
            dt = random.choice([17, 23, 24, 25])
        t += dt

        progress = k / steps
        eased = progress * progress * (3 - 2 * progress)

        target_x = x_down + (end_x - x_down) * eased
        cur_x = js_round(target_x + random.uniform(-4, 4))
        if 0.3 < progress < 0.8 and random.random() < 0.18:
            cur_x -= random.randint(3, 8)
        cur_x = max(x_down - 2, min(end_x + 2, cur_x))

        # y 也同步缓动，避免最后一点垂直瞬移
        target_y = y_down + (end_y - y_down) * eased
        cur_y = js_round(target_y + random.uniform(-2, 2))
        cur_y = max(0, min(int(h) - 1, cur_y))

        if k == steps:
            cur_x = end_x
            cur_y = end_y

        rec.record_move(make_info(cur_x, cur_y), s + t)

        # 模拟一次短停顿：坐标不变但 dt >= stillInterval(80) 会被保留
        if k == steps // 2:
            t += random.choice([88, 96, 112])
            rec.record_move(make_info(cur_x, cur_y), s + t)

    # 5. pointerup -> state=2，与最后移动点同坐标，避免跳变
    t += random.randint(320, 450)
    rec.record_end(make_info(end_x, end_y), s + t)

    payload = rec.get_payload()
    return payload


# ===================== td / td_sign =====================

def build_td_and_sign(track: dict, lot_number: str):
    raw = json.dumps(
        track,
        ensure_ascii=False,
        separators=(",", ":")
    ).encode("utf-8")
    compressed = gzip.compress(raw, mtime=0)
    td = base64.urlsafe_b64encode(compressed).decode("ascii").rstrip("=")

    td_sign = hmac.new(
        lot_number.encode("utf-8"),
        td.encode("utf-8"),
        hashlib.sha256
    ).hexdigest()

    return td, td_sign


# ===================== PoW =====================

def build_pow(captcha_id: str, lot_number: str, pow_detail: dict):
    version = str(pow_detail["version"])
    bits = int(pow_detail["bits"])
    alg = pow_detail["hashfunc"]
    dt_str = pow_detail["datetime"]

    hash_funcs = {
        "md5": hashlib.md5,
        "sha1": hashlib.sha1,
        "sha256": hashlib.sha256,
    }
    hash_fn = hash_funcs[alg]

    a = bits % 4
    u = bits // 4
    zero_prefix = "0" * u
    limit_map = {1: 7, 2: 3, 3: 1}

    while True:
        g = secrets.token_hex(8)
        pow_msg = (
            f"{version}|{bits}|{alg}|{dt_str}|"
            f"{captcha_id}|{lot_number}||{g}"
        )
        sign = hash_fn(pow_msg.encode("utf-8")).hexdigest()

        if not sign.startswith(zero_prefix):
            continue
        if a == 0:
            return pow_msg, sign

        ch = sign[u]
        if ch.isdigit() and int(ch) <= limit_map[a]:
            return pow_msg, sign


# ===================== 生成 w =====================

def get_w(
    captcha_id: str,
    lot_number: str,
    pow_detail: dict,
    td_sign: str,
    set_left: int,
    track: dict,
    passtime: int = None,
    extra_fields: dict = None,
) -> str:
    pow_msg, pow_sign = build_pow(captcha_id, lot_number, pow_detail)

    # 与轨迹总时长对齐，避免 td 解压后 e-s 与 passtime 矛盾
    if passtime is None:
        passtime = track["e"] - track["s"]
    # 来自前端 js 逆向提取的换算系数
    userresponse = set_left / 1.0059342064615884 + 2

    dyn_key = lot_number[26:28] + lot_number[24:26]
    dyn_val = lot_number[22:28]

    payload = {
        "setLeft": int(set_left),
        "passtime": int(passtime),
        "userresponse": userresponse,
        "device_id": "",
        "lot_number": lot_number,
        "pow_msg": pow_msg,
        "pow_sign": pow_sign,
        "geetest": "captcha",
        "lang": "zh",
        "ep": "123",
        "biht": "1426265548",
        "gee_guard": {
            "roe": {
                "aup": "3",
                "sep": "3",
                "egp": "3",
                "auh": "3",
                "rew": "3",
                "snh": "3",
                "res": "3",
                "cdc": "3",
            }
        },
        "2cHF": "TKcO",
        dyn_key: dyn_val,
        "em": {"ph": 0, "cp": 0, "ek": "11", "wd": 1, "nt": 0, "si": 0, "sc": 0},
        "nd": [0, 0, 0, 0, 0, 0, 0],
        "tc": {"mtp": 0, "te": False, "ts": False},
        "tz": {"name": "Asia/Shanghai", "offset": 480},
        "ce": {
            "v": 1,
            "g1": 8,
            "g2": 16,
            "g3": [1549, 872],
            "g8": "Win32",
            "g17": {
                "v5": (
                    "ANGLE (Intel, Intel(R) HD Graphics 530 "
                    "(0x0000191B) Direct3D11 vs_5_0 ps_5_0, D3D11)"
                )
            },
            "s": {"g1": 0, "g2": 0, "g3": 0, "g8": 0, "g17": 0},
        },
        "cd": [1, 1, 0],
        "td_sign": td_sign,
    }

    if extra_fields:
        payload.update(extra_fields)

    json_str = json.dumps(payload, ensure_ascii=False, separators=(",", ":"))

    while True:
        guid = secrets.token_hex(8)
        u = rsa_encrypt(guid)
        if len(u) == 256:
            break

    key = guid.encode("ascii")
    iv = b"0" * 16
    c = AES.new(key, AES.MODE_CBC, iv).encrypt(
        pad(json_str.encode("utf-8"), 16)
    )

    return c.hex() + u


# ===================== 提交验证 =====================

def submit(session):
    data = get_gt4_info()

    pow_detail = data["pow_detail"]
    payload_token = data["payload"]
    process_token = data["process_token"]
    lot_number = data["lot_number"]

    set_left = get_setLeft(data)
    track = generate_track(set_left)

    print("\n生成轨迹预览:")
    print(json.dumps(track, ensure_ascii=False, indent=2)[:1200])

    td, td_sign = build_td_and_sign(track, lot_number)

    w = get_w(
        captcha_id=CAPTCHA_ID,
        lot_number=lot_number,
        pow_detail=pow_detail,
        td_sign=td_sign,
        set_left=set_left,
        track=track,
    )

    print(f"\n生成 w 长度: {len(w)}")
    print(f"td 长度: {len(td)}, td_sign: {td_sign}")
    if track and track["p"]:
        print(
            f"track 终点归一化 x: {track['p'][-1][1]}, "
            f"反算像素: {track['p'][-1][1] * CANVAS_W:.2f}, "
            f"passtime(e-s): {track['e'] - track['s']}"
        )

    callback_name = f"geetest_{int(time.time() * 1000)}"
    url = "https://gcaptcha4.geetest.com/verify"

    params = {
        "callback": callback_name,
        "captcha_id": CAPTCHA_ID,
        "client_type": "web",
        "lot_number": lot_number,
        "risk_type": "slide",
        "payload": payload_token,
        "process_token": process_token,
        "payload_protocol": "1",
        "pt": "1",
        "w": w,
        "td": td,
    }

    resp = session.get(url, params=params, headers=HEADERS, timeout=15)

    try:
        res_json = parse_jsonp_or_json(resp.text)
    except Exception:
        res_json = {"raw": resp.text}

    print("\nverify parsed:")
    print(json.dumps(res_json, indent=2, ensure_ascii=False))


if __name__ == "__main__":
    submit(session)
```

这里识别平台笔者选择的是超级鹰：`https://www.chaojiying.com/`

超级鹰9900会识别到三个缺口，怎么自动匹配正确的缺口笔者还没有很好的方案，目前采用的是手动输入正确的缺口。

![](./asssts1/writeup_jy/writeup_jy-1798338935569.png)

运行结果成功拿到`result`:`success`

