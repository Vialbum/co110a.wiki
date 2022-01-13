# 第一週習題

## Not
```
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a = in, b = in, out = out);
}
```
## And
```
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a = a, b = b, out = nab);
    Not(in = nab, out = out);
}
```
## Or
```
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in = a, out = nota);
    Not(in = b, out = notb);
    Nand(a = nota, b = notb, out = out);
}
```
## Xor
```
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in = a, out = na);
    Not(in = b, out = nb);
    And(a = na, b = b, out = outa);
    And(a = a, b = nb, out = outb);
    Or(a = outa, b = outb, out = out);
```
## Mux
```
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in = sel, out = nsel);
    And(a = a, b = nsel, out = aandnsel);
    And(a = b, b = sel, out = bandsel);
    Or(a = aandnsel, b = bandsel, out = out);
```
## DMux
```
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in = sel, out = nsel);
    And(a = in, b = nsel, out = a);
    And(a = in, b = sel, out = b);
}
```