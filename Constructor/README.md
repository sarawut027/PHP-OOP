# Constructor (คอนสตรัคเตอร์)

**Constructor** คือ Method พิเศษที่จะ **"ถูกเรียกใช้งานโดยอัตโนมัติ ทันทีที่เราสร้าง Object"** ด้วยคำสั่ง `new`

ใน PHP เราจะตั้งชื่อ Method นี้ว่า `__construct()` (มีขีดล่าง 2 ตัวนำหน้า)

**ประโยชน์:** 
ส่วนใหญ่เราจะใช้ Constructor ในการ "ตั้งค่าเริ่มต้น" (Initialize) ให้กับ Properties ต่างๆ ของ Object ตั้งแต่ตอนที่มันถูกสร้างขึ้นมาเลย ทำให้เราไม่ต้องมานั่งกำหนดค่าทีละตัว

## ตัวอย่างโค้ด (Example)

```php
<?php
class Person {
  public $name;
  public $age;

  // Constructor จะถูกเรียกใช้อัตโนมัติตอน new Person(...)
  public function __construct($name, $age) {
    $this->name = $name;
    $this->age = $age;
    echo "Created a person named " . $this->name . "<br>";
  }

  public function introduce() {
    return "Hi, I'm " . $this->name . " and I'm " . $this->age . " years old.";
  }
}

// ไม่ต้องมากำหนด $john->name = "John" ทีหลัง ส่งค่าเข้าไปได้เลย
$john = new Person("John", 25); // พิมพ์ "Created a person named John" ออกมาทันที

echo $john->introduce(); 
?>
```
