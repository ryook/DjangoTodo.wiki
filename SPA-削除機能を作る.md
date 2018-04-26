一覧リストの完了ボタンを押したら該当の課題を削除する機能を実装しましょう。

削除する際は、apiに`DELETE api/task/<id>/`でリクエストを送って成功した場合のみ,コンポーネントが持っている状態を更新しましょう。

まずは、idを受け取ってAPIにリクエスト、成功時にステート変更するメソッドを作成します。
```
deleteTask(id) {
        const todos = this.state.todos.slice();

        fetch('/api/task/' + id + '/', {
            method: 'delete'
        }).then(res => {
            if(res.ok){
               todos.some((v, i) => {
                if(v.id==id){
                            todos.splice(i, 1);
                        }
                    });
                this.setState({ todos });
            };
        });
    };
```

実際にこの関数を実行してほしいのはTaskComponentのボタンをクリックした時なので、この関数を子のコンポーネントに渡していきます。
まずはListComponentにdeleteTaskという名前で渡します。`deleteTask={this.deleteTask.bind(this)`とすることで子コンポーネントで
deleteTaskが使えるようになります。`this.handleSubmit(this)`とすると、このthisは呼び出された先(この場合はFormコンポーネント)にになる。`.bind(this)`をつけることで、thisをこのコンポーネントに束縛できます。

```
<ListComponent todos={this.state.todos} deleteTask={this.deleteTask.bind(this)}/>
```

同様にListComponentで子のTaskComponentにdeleteTaskを渡します。

```
<TaskComponent key={todo.id} {...todo} deleteTask={this.props.deleteTask}/>
```

最後にTaskComponentでボタンクリックのイベント発火時にdeleteTaskを呼びましょう。

```
<button onClick={(e) => this.props.deleteTask(this.props.id)}>完了</button>
```

　[[SPA タスク作成のフォームを追加する]]