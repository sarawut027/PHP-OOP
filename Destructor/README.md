# Destructor (ดีสตรัคเตอร์)

**Destructor** เป็น Method พิเศษที่ทำงานตรงข้ามกับ Constructor 
มันจะ **"ถูกเรียกใช้งานโดยอัตโนมัติ ทันทีที่ Object นั้นกำลังจะถูกทำลาย"** หรือจบการทำงานของสคริปต์ (Script ended)

ใน PHP เราจะตั้งชื่อ Method นี้ว่า `__destruct()`

**ประโยชน์:**
มักใช้ทำความสะอาดต่างๆ ก่อนจบการทำงาน เช่น ปิดการเชื่อมต่อฐานข้อมูล (Database Connection), เคลียร์หน่วยความจำ, หรือบันทึก Log สุดท้าย

## ตัวอย่างโค้ด (Example)

```php
<?php
class DatabaseConnection {
  public $connectionName;

  public function __construct($name) {
    $this->connectionName = $name;
    echo "Connecting to: {$this->connectionName}<br>";
  }

  // ทำงานเมื่อ Object ถูกทำลาย หรือ จบไฟล์
  public function __destruct() {
    echo "Closing connection: {$this->connectionName}<br>";
  }
}

// 1. สร้าง Object (__construct ทำงาน)
$db = new DatabaseConnection("MySQL_DB");

echo "Doing some query...<br>";

// 2. เมื่อมาถึงบรรทัดสุดท้ายของไฟล์ หรือเราสั่ง unset($db); 
// ตัว __destruct() จะถูกเรียกทำงานโดยอัตโนมัติ
?>
```
