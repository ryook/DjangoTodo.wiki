一覧リストを作成していきましょう。

まずは単純にタイトルだけを表示します。

```
import React from 'react';
import ReactDOM from 'react-dom';

class App extends React.Component {


  render() {
    return (
      <div>
        <h1>My Todos</h1>
      </div>
    );
  }
}

ReactDOM.render(<App/>, document.querySelector('#app'));
```

次にデータをもたせてみましょう

```
import React from 'react';
import ReactDOM from 'react-dom';


class App extends React.Component {
    constructor() {
        super();
        this.state = {
            todos: [
                {
                    id: "1",
                    name: "task1"
                },
                {
                    id: "2",
                    name: "task2"
                }
            ]
        }
    }

  render() {
    return (
      <div>
        <h1>My Todos</h1>
          <li>{this.state.todos[0].name}</li>
          <li>{this.state.todos[1].name}</li>
      </div>
    );
  }
}

ReactDOM.render(<App/>, document.querySelector('#app'));
```