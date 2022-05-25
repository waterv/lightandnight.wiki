## 准备
```
git clone https://github.com/waterv/lightandnight.git
cd lightandnight
npm install
git clone -b build https://github.com/waterv/lightandnight.git
mv lightandnight build
```

### 编译、热更新（开发环境）
```
npm run serve
```

### 编译、压缩（生产环境）
```
npm run build
```

这将得到 `dist` 目录。随后您需要清空 `build` 目录，将 `dist` 目录中的文件全部移动到 `build` 目录，之后 `git push` 到远程 `build` 分支。

以上流程已绝赞打包为 npm script:
```
npm run update
```

## 注意
工具中的文本总是遵循以下风格，即使与官方不一致。

* 间隔号总是使用「・」（`\u30fb`）。
* 除了日期中的斜杠（如 `22/05/21`）之外，斜杠总是在左右添加空格（如 `与罪同行 / 归途`）。