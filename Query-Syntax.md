Query Options Via JS
`{`
  `where : {`
    `column : {">":"value"}, //greater than`
    `column : {">=":"value"}, //greater than or equal to`
    `column : {"<":"value"}, //greater than or equal to`
    `column : {"==":"value"}, //equal to`
    `column : {"!=":"value"}, //not equal to`
    `column : {"in":["value1","value2","value3"]}, //value is in array`
    `column : {"nin":["value1","value2","value3"]}, //value is not in array`
    `column : {"startWith":"For"}, //value stars with`
    `column : {"contains":"For"}, //value contains`
    `column : {"endsWith":"For"}, //value ends with`
    `or : [ //wrapper to allow for an or condition`
        `column : {">":"value"}, //greater than`
        `column : {">=":"value"}, //greater than or equal to`
     `]`
  `}`
`}`
