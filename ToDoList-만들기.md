
![sma](https://user-images.githubusercontent.com/76721795/124924827-cdc49380-e036-11eb-8ccc-8663a3168427.png)
1. 정적 디자인 생성하기
2. 기능 추가하기
> 디자인은 스마트폰처럼하자!
## 기능부분

### input에 onChange시 state변환되기

    ```jsx
    const [text, setText] = useState("");
    const onChangeValue = (e) => {
        setText(e.target.value);
      };

    <InputBox
    	onChange={onChangeValue}
    	value={text}
    	placeholder="할일을 작성하세요"
    />
    ```

### AddBtn onClick시 ListItem 생성되기
    - 아무 글자도 안쳤을 때는 그냥 나오기
    - 포커싱되게하기
    - 치고나서 input비워주기

    ```jsx
    const addTodo = (text) => {
        if (text.length === 0) {
          return;
        }
        const newTodo = {
          // state의 값이랑 중복인지 아닌지 확인하기 바꿔야하는지
          text: text,
          id: id,
        };
        setTodos(todos.concat(newTodo));
        setId(id + 1);
        setText("");
        focusing.current.focus();
      };
    ```

### pressKeyDown일때 ListItem 생성되기

    `onKeyPress={(e) => pressEnter(e)}`

    ```jsx
    const pressEnter = (e) => {
        if (e.key === "Enter") {
          addTodo(text);
        }
      };
    ```

### DeleteBtn onClick시 해당 ListItem 삭제되기
    - e가 listitem의 id이다.
    - 지정을 안해줬는데 되서 이상했음

    ```jsx
    const clickDeleteBtn = (e) => {
        const newTodos = todos.filter((todo) => todo.id !== e);
        setTodos(newTodos);
      };
    ```

    - `todos.filter((todo) => todo.id !== e)` 는 클릭된것이 아닌 것들로 다시 만드는 것이다.
    - 즉, 클릭된것은 없애겠다는 것이다.
    - 만약 === 이었다면 그것만 남았을 것이다.
### item 추가시 자동으로 내려가기
```jsx
const item = useRef();
  useEffect(() => {
    item.current.scrollIntoView({
      behavior: "smooth",
      block: "nearest",
      inline: "start",
    });
  });

<Item ref={item}>
```
### cursor 변경
    - 변수로 사용해라

    ```jsx
    import cursorImg from "../img/target.png";

    `cursor: url(${cursorImg}), auto; `
    ```

referenc : https://velog.io/@dosilv/ReactWeb-API-useRef-scrollIntoView