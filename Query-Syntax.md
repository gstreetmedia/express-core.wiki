{\
&nbsp;&nbsp;where : {\
&nbsp;&nbsp;&nbsp;&nbsp;column : {">":"value"}, //greater than\
&nbsp;&nbsp;&nbsp;&nbsp;column : {">=":"value"}, //greater than or equal to\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"<":"value"}, //greater than or equal to\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"==":"value"}, //equal to\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"!=":"value"}, //not equal to\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"in":["value1","value2","value3"]}, //value is in array\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"nin":["value1","value2","value3"]}, //value is not in array\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"startWith":"For"}, //value stars with\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"contains":"For"}, //value contains\
&nbsp;&nbsp;&nbsp;&nbsp;column : {"endsWith":"For"}, //value ends with\
&nbsp;&nbsp;&nbsp;&nbsp;or : [ //wrapper to allow for an or condition\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;column : {">":"value"}, //greater than\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;column : {">=":"value"}, //greater than or equal to\
&nbsp;&nbsp;&nbsp;&nbsp;]\
&nbsp;&nbsp;}\
}