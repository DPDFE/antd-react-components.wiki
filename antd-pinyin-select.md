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
    // sort、separator等为在Antd Select的基础上扩充的可选参数，详情见下[扩充的配置项]
    return <Select sort="DESC" separator=",">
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

## 扩充的配置项
| 参数         | 类型                               | 说明                                                                                                                                         | 默认值 |
| ------------ | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| sort         | 'ASC' \| 'DESC' \| 'AUTO' \| 'RAW' | AUTO: 是否将匹配后的结果按照匹配相似度排序，相信度越高，在结果数组中越靠前，如果相似度相同，则按照字母升序。如果为 RAW，则按照用户传入的顺序 | AUTO   |
| multiple     | 'ALL' \| 'ANY'                     | 多词同时搜索时，搜索策略，ALL(需全部命中)、ANY(命中一个即可，默认值)                                                                         | ALL    |
| separator    | String                             | 多词同时搜索时，分隔符，默认空格                                                                                                             | ' '    |
| textProvider | (item: T) => string                | 自定义提供要匹配的字段                                                                                                                       | -      |

