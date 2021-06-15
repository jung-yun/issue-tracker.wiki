```js
function handleCursorFocus(e) {
  const input = document.querySelector("#input");
  console.log(e.target.selectionStart);
  if (input.createTextRange) {
    const part = input.createTextRange();
    part.move("character", 1);
  } else input.setSelectionRange(3, 3);
}

document.querySelector("#input").addEventListener("click", handleCursorFocus);
```

마우스의 위치를 변경해준다.