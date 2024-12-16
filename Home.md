`import { useState } from "react";
import "./App.css";
import StarPrint from "./StarPrint";
import TypeSelect from "./TypeSelect";

function App() {
  const [isSubmit, setIsSubmit] = useState(false);
  const [options, setOptions] = useState({
    height: 0,
    color: "black",
    fontSize: "10px",
    type: 1,
  });
  const [pyramid, setPyramid] = useState([]);

  const buttonClickHandler = () => {
    // getTypeSelectData();
    console.log("버튼 눌림");
  };

  const handleOptionsChange = (newOptions) => {
    setOptions(newOptions);
  };

  return (
    <>
      <div className="type-select">
        <TypeSelect options={options} onOptionsChange={handleOptionsChange} />
      </div>
      <div className="button">
        <button onClick={buttonClickHandler}>생성하기</button>
      </div>
      <div className="print-body">
        <StarPrint />
      </div>
    </>
  );
}

export default App;
`



`
import React, { useState } from "react";
import StarNum from "./StarNum";
import FontSize from "./FontSize";
import ColorType from "./ColorType";
import StarType from "./StarType";
import "./TypeSelect.css";

const TypeSelect = ({ options, onOptionsChange }) => {
  return (
    <>
      <StarType />
      <ColorType />
      <FontSize />
      <StarNum options={options} onOptionsChange={onOptionsChange} />
    </>
  );
};

export default TypeSelect;

`


`
import React from "react";

const StarNum = ({ options, onOptionsChange }) => {
  const handleChange = (e) => {
    const { name, value } = e.target;
    onOptionsChange({
      ...options,
      [name]: value,
    });
  };
  return (
    <div>
      <input
        placeholder="피라미드 높이입력"
        name="height"
        value={options.height}
        onChange={handleChange}
      ></input>
    </div>
  );
};

export default StarNum;

`