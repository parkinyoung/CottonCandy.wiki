### 1. [npm 설치](https://nodejs.org/en/download/)

### 2. node 서버 구성
```
  1. npm install -g babel webpack webpack-dev-server (babel, webpack, webpack-dev-server global로 설치)
  2. npm init (노드 프로젝트 생성) -> package.json 파일 생성. 나중에는 init이 아니라 npm install 만 하면 됨
  3. npm install --save react react-dom babel-preset-stage-0 react-addons-update
  4. npm install --save-dev babel-core babel-loader babel-preset-react babel-preset-es2015 react-hot-loader webpack webpack-dev-server 
```

### 3. pakage.json
```
{
  "name": "demo",
  "version": "1.0.0",
  "description": "demo react project",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start-dev": "webpack-dev-server --hot --host 0.0.0.0",
    "start" : "webpack"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "babel-preset-stage-0": "^6.24.1",
    "react": "^16.2.0",
    "react-addons-update": "^15.6.2",
    "react-dom": "^16.2.0"
  },
  "devDependencies": {
    "babel-core": "^6.26.0",
    "babel-loader": "^7.1.2",
    "babel-preset-es2015": "^6.24.1",
    "babel-preset-react": "^6.24.1",
    "react-hot-loader": "^3.1.3",
    "webpack": "^3.10.0",
    "webpack-dev-server": "^2.11.1"
  }
}
```

### 4. intellij JSX 문법 설정
```
 1. File > Settings > Lanuages & Frameworks > JavaScript 
 2. javaScript language Version : React JSX로 변경
``` 