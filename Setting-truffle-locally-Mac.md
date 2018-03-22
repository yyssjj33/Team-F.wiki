1. 安装nodejs(最新版就好 or > 6.9)
2. 在terminal中确定 python --version == 2.7 (https://github.com/truffle-box/react-box/issues/38#issuecomment-375188273)
3. 安装truffle(npm install -g truffle)
4. 安装ganache-cli(npm install -g ganache-cli, testrpc已经deprecate https://www.npmjs.com/package/ethereumjs-testrpc)
5. mkdir test && cd test
6. truffle unbox react
7. 在truffle.js里加入
```
  networks: {
    development: {
    host: "localhost",
    port: 8545,
    network_id: "*" // Match any network id
   }
  }
```
8. 修改 `test/src/utils/getWeb3.js` 里24行port为8545
9. truffle compile
10. truffle migrate
11. 打开新窗口运行ganache-cli
12. 回原窗口运行npm run start
