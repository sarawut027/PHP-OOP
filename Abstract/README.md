# Abstract Classes (แอ็บสแตรกต์คลาส)

**Abstract Class** คือ "คลาสต้นแบบ" ที่มีจุดประสงค์หลักเพื่อ **บังคับ** ให้คลาสลูก (ที่ extends ไป) ต้องเขียนโค้ดตามรูปแบบที่กำหนดไว้

**กฎของ Abstract Class:**
1. เรา **ไม่สามารถ** สร้าง Object จาก Abstract Class ได้โดยตรง (ห้าม `new AbstractClass()`)
2. ต้องนำไปสร้างคลาสลูก (`extends`) ก่อนเท่านั้นถึงจะใช้งานได้
3. ภายในคลาสสามารถมีได้ทั้ง Method ปกติ และ **Abstract Method** 
4. **Abstract Method** คือเมธอดที่ "มีแต่ชื่อ" ไม่มีเนื้อหาการทำงาน (ไม่มีวงเล็บปีกกา `{}`) และคลาสลูก **"บังคับ"** ว่าต้องเอาไปเขียนเนื้อหาให้ครบ

## ตัวอย่างโค้ด (Example)

```php
<?php
// ประกาศว่าเป็น Abstract Class
abstract class Shape {
  public $color;

  public function __construct($color) {
    $this->color = $color;
  }

  // Abstract Method (มีแต่ชื่อ ไม่มีเนื้อหาการทำงาน)
  abstract public function calculateArea(); 
}

// $shape = new Shape("Red"); // Error! สร้าง Object ตรงๆ ไม่ได้

// ต้องให้คลาสอื่นมาสืบทอดไป
class Rectangle extends Shape {
  public $width;
  public $height;

  public function __construct($color, $width, $height) {
    parent::__construct($color); // เรียก constructor ของคลาสแม่
    $this->width = $width;
    $this->height = $height;
  }

  // **บังคับ** ว่าต้องเขียนเมธอดนี้ ไม่งั้น Error
  public function calculateArea() {
    return $this->width * $this->height;
  }
}

$rect = new Rectangle("Blue", 10, 5);
echo "Color: " . $rect->color . "<br>";
echo "Area: " . $rect->calculateArea(); // ผลลัพธ์: 50
?>
```
