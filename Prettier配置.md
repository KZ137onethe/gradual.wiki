> 如果是简单的JavaScript的代码，可以直接配置Prettier

### .prettierrc 文件配置

```json5
{
  // 参考网址：https://prettier.nodejs.cn/
  /*单行长度*/
  "printWidth": 100,
  /*缩进长度*/
  "tabWidth": 2,
  /*使用空格代替tab缩进*/
  "useTabs": false, 
  /*句末使用分号*/
  "semi": false, 
  /*使用单引号*/
  "singleQuote": false, 
  /*仅在必需时为对象的key添加引号*/
  "quoteProps": "as-needed", 
  /*jsx中使用单引号*/
  "jsxSingleQuote": true, 
  /*多行时尽可能打印尾随逗号*/
  "trailingComma": "all", 
  /*在对象前后添加空格-eg*/
  "bracketSpacing": true, 
  /*多属性html标签的‘>’折行放置*/
  "jsxBracketSameLine": true, 
  /*单参数箭头函数参数周围使用圆括号-eg (x) => x*/
  "arrowParens": "always", 
  /*如果超过打印宽度，则换行*/
  "proseWrap": "always", 
  /*无需顶部注释即可格式化*/
  "requirePragma": false, 
  /*在已被preitter格式化的文件顶部加上标注*/
  "insertPragma": false, 
  /*对HTML全局空白不敏感*/
  "htmlWhitespaceSensitivity": "ignore", 
  /*不对vue中的script及style标签缩进*/
  "vueIndentScriptAndStyle": false, 
  /*结束行形式*/
  "endOfLine": "auto", 
  /*对引用代码进行格式化*/
  "embeddedLanguageFormatting": "auto"
}
```
### vscode保存自动格式化配置

步骤：

1. 在vscode设置中搜索`emmet.include`
<img alt="image" src="https://github.com/user-attachments/assets/fdead492-98cb-4d04-b84e-2316296b9acb" />

2. 在`Emmet: Include Languages`配置中添加项`editor.formatOnType`:`true`和`editor.formatOnSave`:`true`
<img alt="image" src="https://github.com/user-attachments/assets/773b73c3-cf21-4b1e-8fb8-38750c8a46d6" />

3. 在设置中搜索格式化，在`Editor: Format On Save`开启在保存时格式化文件
<img alt="image" src="https://github.com/user-attachments/assets/a00777d7-15c5-4f77-94c6-0284e2dde937" />