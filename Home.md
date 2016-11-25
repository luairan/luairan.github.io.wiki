Welcome to the luairan.github.io wiki!

```java
public interface ShapeType {
     double computeArea();
     double computePerimeter();
}
```


```java
import java.math.BigDecimal;

/**
 * Created by luairan on 2016/11/25.
 */
public class Triangle implements ShapeType {

    /**
     * 三条边
     */
    private double a;
    private double b;
    private double c;

    public double getA() {
        return a;
    }

    public void setA(double a) {
        this.a = a;
    }

    public double getB() {
        return b;
    }

    public void setB(double b) {
        this.b = b;
    }

    public double getC() {
        return c;
    }

    public void setC(double c) {
        this.c = c;
    }

    /**
     * 海伦公式
     * 假设在平面内，有一个三角形，边长分别为a、b、c，三角形的面积S可由以下公式求得：
     * <p>
     * 而公式里的p为半周长（周长的一半）：
     * <p>
     * 注1："Metrica"《度量论》手抄本中用s作为半周长，所以
     * 和  两种写法都是可以的，但多用p作为半周长。
     * 它的特点是形式漂亮，便于记忆。
     *
     * @return
     */
    public double computeArea() {
        BigDecimal aB = new BigDecimal(String.valueOf(a));
        BigDecimal bB = new BigDecimal(String.valueOf(b));
        BigDecimal cB = new BigDecimal(String.valueOf(c));
        BigDecimal dB = aB.add(bB).add(cB);
        BigDecimal eB = aB.add(bB).subtract(cB);
        BigDecimal fB = aB.subtract(bB).add(cB);
        BigDecimal gB = bB.subtract(aB).add(cB);
        BigDecimal hB = dB.multiply(eB).multiply(fB).multiply(gB);
        return Math.sqrt(hB.doubleValue()) * 0.25;
    }

    public double computePerimeter() {
        return a + b + c;
    }

    public static void main(String[] args) {
        Triangle triangle = new Triangle();
        triangle.setA(5);
        triangle.setB(4);
        triangle.setC(3);
        System.out.println(triangle.computeArea());
        System.out.println(triangle.computePerimeter());
    }
}
```


```java
public class Rectangle implements ShapeType {
    private double a;
    private double b;

    public double getA() {
        return a;
    }

    public void setA(double a) {
        this.a = a;
    }

    public double getB() {
        return b;
    }

    public void setB(double b) {
        this.b = b;
    }

    public double computeArea() {

        return a * b;
    }

    public double computePerimeter() {
        return 2 * a + 2 * b;
    }
}
```


```java

public class Circle implements ShapeType{
    private double r;

    public double getR() {
        return r;
    }

    public void setR(double r) {
        this.r = r;
    }

    public double computeArea(){
        return  r*r*Math.PI;
    }

    public double computePerimeter(){
        return  2*Math.PI*r;
    }
}

```

```java
public class Sector extends Circle{
    private int radio;

    public int getRadio() {
        return radio;
    }

    public void setRadio(int radio) {
        this.radio = radio;
    }

    /** 海伦公式
     * 假设在平面内，有一个三角形，边长分别为a、b、c，三角形的面积S可由以下公式求得：

     而公式里的p为半周长（周长的一半）：

     注1："Metrica"《度量论》手抄本中用s作为半周长，所以
     和  两种写法都是可以的，但多用p作为半周长。
     它的特点是形式漂亮，便于记忆。
     * @return
     */
    public double computeArea(){

        return  super.computeArea()*radio/360;
    }

    public double computePerimeter(){
        return  super.computePerimeter()*radio/360+2*getR();
    }
}


```


