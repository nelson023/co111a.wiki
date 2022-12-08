## [回主頁]()
---
## 第一周筆記
---
### Not
```
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
```
![NOT]()
---
### And
```
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    Nand(a=a,b=b,out=iphone);
    Not(in=iphone,out=out);
}
```
![AND]()
---
### Or
```
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    Not(in=a, out=oa);
    Not(in=b, out=ob);
    Nand(a=oa, b=ob, out=out);
}
```
![OR]()
---
### Xor
```
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Or(a=a, b=b, out=oab);
    Nand(a=a, b=b, out=nab);
    And(a=oab, b=nab, out=out);
}
```
![XOR]()
---
### Mux
```
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel, out=osel);
    And(a=a, b=osel, out=sel1);
    And(a=b, b=sel, out=sel2);
    Or(a=sel1, b=sel2, out=out);
}
```
![Mux]()
---
### DMux
```
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel, out=osel);
    And(a=in, b=osel, out=a);
    And(a=in, b=sel, out=b);
}
```
![Dmux]()
---