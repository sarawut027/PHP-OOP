# Class & Object (คลาสและออบเจกต์)

ใน PHP OOP สองคำนี้เป็นรากฐานสำคัญที่คุณต้องเข้าใจ:
- **Class (คลาส):** คือ **"แม่พิมพ์"** หรือ "แบบแปลน" ที่กำหนดว่าสิ่งของสิ่งหนึ่งควรจะมีคุณสมบัติ (Properties) และพฤติกรรม (Methods) อะไรบ้าง 
- **Object (ออบเจกต์):** คือ **"สิ่งของจริงๆ"** ที่ถูกสร้างขึ้นมาจาก Class นั้นๆ

เปรียบเทียบง่ายๆ: 
- **Class** คือแบบแปลนสร้างบ้าน (มีบอกว่ามีกี่ห้อง สีอะไร)
- **Object** คือบ้านที่สร้างเสร็จแล้ว (เราสามารถสร้างบ้านหลายหลัง จากแบบแปลนเดียวกันได้)

## ตัวอย่างโค้ด (Example)

```php
<?php
// สร้างแม่พิมพ์ (Class) ชื่อ Car
class Car {
  // Properties (ตัวแปรที่อยู่ในคลาส)
  public $brand;
  public $color;

  // Methods (ฟังก์ชันที่อยู่ในคลาส)
  public function startEngine() {
    return "The " . $this->brand . " engine is starting!";
  }
}

// สร้าง Object (บ้านหลังที่ 1)
$myCar = new Car();
$myCar->brand = "Toyota";
$myCar->color = "Red";

echo $myCar->startEngine(); // ผลลัพธ์: The Toyota engine is starting!

echo "<br>";

// สร้าง Object อีกอัน (บ้านหลังที่ 2)
$anotherCar = new Car();
$anotherCar->brand = "Honda";
echo $anotherCar->startEngine(); // ผลลัพธ์: The Honda engine is starting!
?>
```

**ข้อสังเกต:** คำว่า `$this` ใช้สำหรับอ้างอิงถึงตัว Object ปัจจุบันที่เรากำลังใช้งานอยู่
