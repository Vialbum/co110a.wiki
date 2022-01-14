# 第二週習題

## Not16
```
CHIP Not16 {
    IN in[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=in[0], out=out[0]);
    Not(in=in[1], out=out[1]);
    Not(in=in[2], out=out[2]);
    Not(in=in[3], out=out[3]);
    Not(in=in[4], out=out[4]);
    Not(in=in[5], out=out[5]);
    Not(in=in[6], out=out[6]);
    Not(in=in[7], out=out[7]);
    Not(in=in[8], out=out[8]);
    Not(in=in[9], out=out[9]);
    Not(in=in[10], out=out[10]);
    Not(in=in[11], out=out[11]);
    Not(in=in[12], out=out[12]);
    Not(in=in[13], out=out[13]);
    Not(in=in[14], out=out[14]);
    Not(in=in[15], out=out[15]);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277670589800468/unknown.png)
## And16
```
CHIP And16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    And(a=a[0], b=b[0], out=out[0]);
    And(a=a[1], b=b[1], out=out[1]);
    And(a=a[2], b=b[2], out=out[2]);
    And(a=a[3], b=b[3], out=out[3]);
    And(a=a[4], b=b[4], out=out[4]);
    And(a=a[5], b=b[5], out=out[5]);
    And(a=a[6], b=b[6], out=out[6]);
    And(a=a[7], b=b[7], out=out[7]);
    And(a=a[8], b=b[8], out=out[8]);
    And(a=a[9], b=b[9], out=out[9]);
    And(a=a[10], b=b[10], out=out[10]);
    And(a=a[11], b=b[11], out=out[11]);
    And(a=a[12], b=b[12], out=out[12]);
    And(a=a[13], b=b[13], out=out[13]);
    And(a=a[14], b=b[14], out=out[14]);
    And(a=a[15], b=b[15], out=out[15]);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277670937952256/unknown.png)
## Or16
```
CHIP Or16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    Or(a=a[0], b=b[0], out=out[0]);
    Or(a=a[1], b=b[1], out=out[1]);
    Or(a=a[2], b=b[2], out=out[2]);
    Or(a=a[3], b=b[3], out=out[3]);
    Or(a=a[4], b=b[4], out=out[4]);
    Or(a=a[5], b=b[5], out=out[5]);
    Or(a=a[6], b=b[6], out=out[6]);
    Or(a=a[7], b=b[7], out=out[7]);
    Or(a=a[8], b=b[8], out=out[8]);
    Or(a=a[9], b=b[9], out=out[9]);
    Or(a=a[10], b=b[10], out=out[10]);
    Or(a=a[11], b=b[11], out=out[11]);
    Or(a=a[12], b=b[12], out=out[12]);
    Or(a=a[13], b=b[13], out=out[13]);
    Or(a=a[14], b=b[14], out=out[14]);
    Or(a=a[15], b=b[15], out=out[15]);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277671281872947/unknown.png)
## Mux16
```
CHIP Mux16 {
    IN a[16], b[16], sel;
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux(a=a[0], b=b[0], sel=sel, out=out[0]);
    Mux(a=a[1], b=b[1], sel=sel, out=out[1]);
    Mux(a=a[2], b=b[2], sel=sel, out=out[2]);
    Mux(a=a[3], b=b[3], sel=sel, out=out[3]);
    Mux(a=a[4], b=b[4], sel=sel, out=out[4]);
    Mux(a=a[5], b=b[5], sel=sel, out=out[5]);
    Mux(a=a[6], b=b[6], sel=sel, out=out[6]);
    Mux(a=a[7], b=b[7], sel=sel, out=out[7]);
    Mux(a=a[8], b=b[8], sel=sel, out=out[8]);
    Mux(a=a[9], b=b[9], sel=sel, out=out[9]);
    Mux(a=a[10], b=b[10], sel=sel, out=out[10]);
    Mux(a=a[11], b=b[11], sel=sel, out=out[11]);
    Mux(a=a[12], b=b[12], sel=sel, out=out[12]);
    Mux(a=a[13], b=b[13], sel=sel, out=out[13]);
    Mux(a=a[14], b=b[14], sel=sel, out=out[14]);
    Mux(a=a[15], b=b[15], sel=sel, out=out[15]);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277671659356252/unknown.png)
## Or8Way
```
CHIP Or8Way {
    IN in[8];
    OUT out;

    PARTS:
    // Put your code here:
    Or(a=in[0], b=in[1], out=or1);
    Or(a=in[2], b=in[3], out=or2);
    Or(a=in[4], b=in[5], out=or3);
    Or(a=in[6], b=in[7], out=or4);
    Or(a=or1, b=or2, out=or5);
    Or(a=or3, b=or4, out=or6);
    Or(a=or5, b=or6, out=out);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277671999107142/unknown.png)
## Mux4Way16
```
CHIP Mux4Way16 {
    IN a[16], b[16], c[16], d[16], sel[2];
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux16(a=a, b=b, sel=sel[0], out=mux1);
    Mux16(a=c, b=d, sel=sel[0], out=mux2);
    Mux16(a=mux1, b=mux2, sel=sel[1], out=out);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277672468848681/unknown.png)
## Mux8Way16
```
CHIP Mux8Way16 {
    IN a[16], b[16], c[16], d[16],
       e[16], f[16], g[16], h[16],
       sel[3];
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux16(a=a, b=b, sel=sel[0], out=mux1);
    Mux16(a=c, b=d, sel=sel[0], out=mux2);
    Mux16(a=e, b=f, sel=sel[0], out=mux3);
    Mux16(a=g, b=h, sel=sel[0], out=mux4);
    Mux16(a=mux1, b=mux2, sel=sel[1], out=mux5);
    Mux16(a=mux3, b=mux4, sel=sel[1], out=mux6);
    Mux16(a=mux5, b=mux6, sel=sel[2], out=out);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277672854741032/unknown.png)
## DMux4Way
```
CHIP DMux4Way {
    IN in, sel[2];
    OUT a, b, c, d;

    PARTS:
    // Put your code here:
    DMux(in=in, sel=sel[1], a=dmux1, b=dmux2);
    DMux(in=dmux1, sel=sel[0], a=a, b=b);
    DMux(in=dmux2, sel=sel[0], a=c, b=d);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277673253195786/unknown.png)
## DMux8Way
```
CHIP DMux8Way{
    IN in, sel[3];
    OUT a, b, c, d, e, f, g, h;

    PARTS:
    // Put your code here:
    DMux(in=in, sel=sel[2], a=dmux1, b=dmux2);
    DMux(in=dmux1, sel=sel[1], a=dmux3, b=dmux4);
    DMux(in=dmux2, sel=sel[1], a=dmux5, b=dmux6);
    DMux(in=dmux3, sel=sel[0], a=a, b=b);
    DMux(in=dmux4, sel=sel[0], a=c, b=d);
    DMux(in=dmux5, sel=sel[0], a=e, b=f);
    DMux(in=dmux6, sel=sel[0], a=g, b=h);
}
```
![](https://cdn.discordapp.com/attachments/414753930711531522/931277673609707570/unknown.png)

## 迪摩根定二定理證明

![](https://cdn.discordapp.com/attachments/414753930711531522/931288438014099496/unknown.png)

## 七段顯示器(學號末兩碼47%7=5:f)

![](https://cdn.discordapp.com/attachments/414753930711531522/931363817340956682/unknown.png)