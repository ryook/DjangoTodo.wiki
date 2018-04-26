# reactに必要なライブラリのインストール
myTodo/frontendで実行

```
npm install -D webpack webpack-cli babel-core babel-loader babel-preset-env babel-preset-react
npm install -S react react-dom
```

# webpackの設定
webpack.configをいかに変更
```
var path = require('path');
var BundleTracker = require('webpack-bundle-tracker');

module.exports = {
    mode: 'development',
  entry: './assets/js/main.js',
  output: {
      path: path.resolve('./assets/webpack_bundles//'),
      filename: "[name]-[hash].js"
  },
    module: {
      rules: [
          {
              test: /\.js$/,
              use: [
                  {
                      loader: 'babel-loader',
                      options: {
                          presets: [
                              // env を指定することで、ES2017 を ES5 に変換。
                // {modules: false}にしないと import 文が Babel によって CommonJS に変換され、
                // webpack の Tree Shaking 機能が使えない
                              ['env', {'modules': false}],
                              // React の JSX を解釈
                              'react'
                          ]
                      }
                  }
              ]
          }
      ]
    },
    plugins: [
        new BundleTracker({filename: './webpack-stats-js.json'})
    ]
}
```

# 確認用js追加

main.js
```
import React from 'react';
import ReactDOM from 'react-dom';

import {SubComponent} from './sub-component';

class App extends React.Component {
  render() {
    return (
      <div>
        <h1>Hello React!</h1>
        <SubComponent name="My Counter for Babel" />
      </div>
    );
  }
}
console.log('ようこそ');
ReactDOM.render(<App/>, document.querySelector('#app'));

```

sub-component.js
```
import React from 'react';

export class SubComponent extends React.Component {
  constructor() {
    super();
    this.state = {
      count: 0
    };
  }

  handleClick() {
    console.log('クリックされました');
    this.setState({
      count: this.state.count + 1
    });
  }

  render() {
    return (
      <div>
        <h2>{this.props.name}</h2>
        <div>{this.state.count}</div>
        <button onClick={this.handleClick.bind(this)}>Add +1</button>
      </div>
    );
  }
}
```

# build
準備ができたら再度buil後、runserverして確認しましょう

# 次の準備
次からはどんどんjsファイルを編集していきます。編集するたびに`npm run build`するのは手間なのでスクリプトの設定をしておきましょう。

package.jsonのscriptsに`"watch": "webpack --watch"`