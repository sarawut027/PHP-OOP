# Constants (ค่าคงที่ในคลาส)

**Class Constants** คือการกำหนดค่าคงที่ (เปลี่ยนค่าไม่ได้อีกหลังจากกำหนดแล้ว) ให้อยู่ภายในคลาส ใช้คีย์เวิร์ด **`const`**

- ชื่อ Constant นิยมเขียนด้วย **ตัวพิมพ์ใหญ่ทั้งหมด**
- ไม่ต้องมีเครื่องหมาย `$` นำหน้า
- การเรียกใช้งานจากภายนอกคลาส จะใช้เครื่องหมาย `::` (Scope Resolution Operator)
- การเรียกใช้งานจากภายในคลาสตัวเอง จะใช้คำว่า `self::` แทน `$this->`

## ตัวอย่างโค้ด (Example)

```php
<?php
class Circle {
  // ประกาศค่าคงที่
  const PI = 3.14159;

  public $radius;

  public function __construct($radius) {
    $this->radius = $radius;
  }

  public function getArea() {
    // ภายในคลาสเรียกใช้ผ่าน self::
    return self::PI * ($this->radius * $this->radius);
  }
}

// ภายนอกคลาสเรียกใช้ผ่าน ชื่อคลาส::ชื่อตัวแปร
echo "The value of PI is: " . Circle::PI . "<br>";

$myCircle = new Circle(5);
echo "Area of circle: " . $myCircle->getArea();
?>
```
