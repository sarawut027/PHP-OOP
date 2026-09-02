# Static Properties (สแตติกพร็อพเพอร์ตี้)

**Static Property** คือ Property (ตัวแปรในคลาส) ที่เราสามารถ **เรียกใช้งานหรือเข้าถึงได้โดยตรง จากตัว Class ได้เลย** โดยไม่จำเป็นต้องสร้าง Object ก่อน

- สร้างได้โดยการใส่คำว่า **`static`** ไว้หน้าชื่อตัวแปร
- เรียกใช้งานจากภายนอกคลาส โดยใช้ชื่อคลาส ตามด้วย `::` เช่น `ClassName::$propertyName`
- เรียกใช้งานจากภายในคลาสตัวเอง โดยใช้คำว่า **`self::$propertyName`**

## ตัวอย่างโค้ด (Example)

```php
<?php
class Counter {
  // ประกาศ Static Property เก็บค่าคงไว้ร่วมกันทุกที่
  public static $count = 0;

  public function __construct() {
    // ทุกครั้งที่สร้าง Object ใหม่ ค่า count จะเพิ่มขึ้นทีละ 1
    self::$count++;
  }
}

echo "Start count: " . Counter::$count . "<br>"; // เริ่มต้น 0

$obj1 = new Counter();
$obj2 = new Counter();
$obj3 = new Counter();

// สามารถเข้าถึงค่าได้โดยตรง และค่า count กลายเป็น 3 เพราะถูกแชร์ร่วมกันในระดับคลาส
echo "Current count: " . Counter::$count; 
?>
```
