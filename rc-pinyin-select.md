# rc-pinyin-select

改造 antd Select 依赖的 rc-select，使 Select 支持拼音搜索

## 安装

```shell
npm install --save @dpdfe/rc-pinyin-select
```

## 使用方式

配置webpack的alias    

```js
    // file: webpack.config.js
    {
        resolve: {
            alias: {
                'rc-select': '@dpdfe/rc-pinyin-select',
            }
        }
    }
```

