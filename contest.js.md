import React,{useState} from 'react';
import "./styles.css";

function App() {
  const [inputVal,setInputVal] = useState();
  const [text, setText] = useState('');
  
  const changeInput = (e) =>{
    setInputVal(e.target.value);
  }
  const buttonClick = (e) => {
    e.perventDefault();
    setText(text + inputVal);
    setInputVal(" ");
  }


  return (
    <div>
      <input id="input" value={inputVal} onChange={changeInput}></input>
      <p id="intro">concat String</p>
      <p id="text">{text}</p>
        <button id="button" onClick={buttonClick}>Click me</button>    
    </div>
  );
}

export default App;

