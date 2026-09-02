# Namespace (เนมสเปซ)

**Namespace** คือวิธีการจัดกลุ่มไฟล์ คลาส หรือ ฟังก์ชันต่างๆ ให้เป็นหมวดหมู่ 

**ประโยชน์หลักๆ เลยคือ:**
ป้องกันปัญหา "ชื่อคลาสซ้ำกัน" (Name Collision) สมมติว่าโปรเจกต์เรามีคลาสชื่อ `User` และเราไปโหลดไลบรารีของคนอื่นมาใช้ ซึ่งเขาก็ดันมีคลาส `User` เหมือนกัน ระบบจะพังเพราะซ้ำกัน Namespace จะช่วยแก้ปัญหานี้ (เหมือนการมี "นามสกุล" ให้คลาสนั่นเอง)

- ประกาศ Namespace ที่ **บรรทัดแรกสุด** ของไฟล์ด้วยคำว่า `namespace`
- การเรียกใช้คลาสจาก Namespace อื่น จะใช้คำว่า `use`

## ตัวอย่างโค้ด (Example)

```php
<?php
// ประกาศ Namespace (ต้องอยู่บรรทัดบนสุด)
namespace HtmlTools;

class Table {
  public $title = "";
  public $numRows = 0;
  
  public function message() {
    echo "Table '{$this->title}' has {$this->numRows} rows.<br>";
  }
}
?>
```

**วิธีนำไปใช้งานในอีกไฟล์หนึ่ง:**

```php
<?php
// นำเข้า (Import) คลาส Table จาก namespace HtmlTools
use HtmlTools\Table;

// สร้าง Object ได้เลย
$table = new Table();
$table->title = "User Data";
$table->numRows = 5;
$table->message();
?>
```
