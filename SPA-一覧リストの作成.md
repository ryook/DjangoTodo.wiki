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
import 〇〇 from 'ファイル名など'：別のファイルで指定した〇〇（クラス名や変数）を使う

renderメソッドは、何をレンダリングしたいかの記述要素を返します
renderメソッドが返しているのは軽量な記述要素であるReact elementでJSXと呼ばれる特別な構文を使っています。JSXで<div />と書いた構文は、ビルド時にReact.createElement(‘div’)というReact elementに変換されます

ReactDOM.Render()でHTMLのidのある場所にコンポーネントを挿入します。今回は、public/index.html にある<div id="root"></div>にAppコンポーネントを挿入しています。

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

Reactではこのようにコンポーネントに状態をもたせることができます。
constructorでは初期値を設定します。super()はComponentを継承するため必須です。
this.stateはこのクラスのstateを示しています。今回はtodosという配列に各キーとバリューを設定しておきます。

class 〇〇 extends Component{}でコンポーネントと呼ばれるクラスを作成します。
ただここに記述もしていくのはメンテもしずらいし、機能が違うものはコンポーネントに分けたいです。
なのでtaskListを管理するコンポーネントを作成して、そのコンポーネントをここで呼びましょう。

list-component.jsを作って以下のようにしましょう。
きれいに並べて、横にボタンもつけたいのでここではテーブルレイアウトを採用しました。

```
import React from 'react';
import {TaskComponent} from "./task-component";

export class ListComponent extends React.Component {

    render() {
        const todos = this.props.todos.map( todo =>
            <TaskComponent key={todo.id} {...todo}/>
        );

        return (
            <table>
                <tbody>
                    {todos}
                </tbody>
            </table>
        );

    }

}
```

親コンポーネントから渡されたものはthis.propsを使って受け取ることができます。
子コンポーネントに同じ形式の配列を渡す時は、それらを区別するための重複しないkeyを設定する必要があるため、今回はtodo.idをkeyに指定します。
{...todo}はtodoに入っている要素を全て引き継ぐ、と言う意味です。
returnでの配列の入ったtodosを返すことで、Todoコンポーネントでpropsとして受け取ることができます。{}で変数展開ができます。

さらに、このコンポーネントはtaskが複数あるリストなのでtaskだけのコンポーネントに切り出すこともできます。
タスクコンポーネントも作成してみましょう。

```
import React from 'react';

export class TaskComponent extends React.Component {

    render() {
        return(
            <tr className="task" key={this.props.id}>
                    <td>{this.props.name}</td>
                    <td><button>完了</button></td>
            </tr>

        )
    }
}
```

コンポーネントを２つ作ったら、main.jsも更新しましょう。

さっき作ったListComponentをimportして、
```
import {ListComponent} from "./list-component";
```

<li>でやっていたところを以下のようにコンポーネントで置き換えましょう

```
<ListComponent todos={this.state.todos} />
```

うまくいっていればこういう画面になるはず
<img width="376" alt="2018-04-26 12 57 15" src="https://user-images.githubusercontent.com/2770046/39285125-b3e8df90-4951-11e8-9cd7-ea5973cc4d5a.png">

今のところただのモックデータなので、非同期で前回作成したAPIを叩いてデータを取得してみましょう。

まず、モックデータを削除してstateに空のtodosを作りましょう
```
constructor() {
        super();
        this.state = {
            todos: []
        }
    }
```

APIにリクエストを送ってレスポンスを受け取ったらstateを更新します。
今回はfetchメソッドの.then()を使うことで順に処理をしていくことができます。


```
fetchTask(){
        fetch('/api/task/')
            .then(res => res.json())
            .then(data => {
                this.state.todos = data
                this.setState({todos: this.state.todos})
            })
            .catch(error => console.log(error));
    };
```

componentDidMount()はcomponentがDOMに追加された後で自動的に呼ばれます。

```
componentDidMount() {
    this.fetchTask();
}
```
自分が登録したデータが表示されているか確認しましょう。


次　[[SPA 削除機能を作る]]