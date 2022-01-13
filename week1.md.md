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
![](https://cdn.discordapp.com/attachments/414753930711531522/931267512337858590/unknown.png)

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
![](https://cdn.discordapp.com/attachments/414753930711531522/931267537633706065/unknown.png)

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
![](https://cdn.discordapp.com/attachments/414753930711531522/931267606328004669/unknown.png)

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
![](https://cdn.discordapp.com/attachments/414753930711531522/931267650489831444/unknown.png)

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
![](https://cdn.discordapp.com/attachments/414753930711531522/931267713471496202/unknown.png)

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
![](https://cdn.discordapp.com/attachments/414753930711531522/931267785798058046/unknown.png)