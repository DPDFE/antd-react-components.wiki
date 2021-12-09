# antd-pinyin-select

二次封装 antd 的 Select 组件，支持拼音模糊搜索

## 安装

```bash
npm install --save @dpdfe/antd-pinyin-select babel-plugin-import
```

## 使用方式

1. 正常使用，拥有完整 antd Select 定义

```jsx
import {Select} from '@dpdfe/antd-pinyin-select';


function MySelect() {
    return <Select 补充传参>
        ...
    </Select>
}

```


2. 改造已有项目

无需修改代码，在 babelrc 中更改 Select 的引入位置即可

```javascript
// file: babel.config.js
{
    "plugins":[
        [
            "import",
            {
                "libraryName": "antd",
                "style": true,
                customName: (name, file) => {

                    if (name === 'select') {
                        return '@dpdfe/antd-pinyin-select/es';
                    }

                    return `antd/es/${name}`;
                },
            }
        ]
    ]
}

```
