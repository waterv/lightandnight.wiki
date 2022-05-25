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