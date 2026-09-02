# Static Methods (สแตติกเมธอด)

**Static Method** คือ Method ที่เราสามารถ **เรียกใช้งานได้โดยตรง จากตัว Class ได้เลย** ไม่จำเป็นต้องเอา Class ไปสร้าง (new Object) ก่อน

- สร้างได้โดยการใส่คำว่า **`static`** หน้าคำว่า `function`
- เรียกใช้งานโดยใช้ชื่อคลาส ตามด้วย `::` (Scope Resolution Operator) เช่น `ClassName::methodName()`

**ข้อควรระวัง:** 
ภายใน Static Method จะใช้คำว่า `$this->` ไม่ได้ (เพราะมันไม่ได้ผูกกับ Object ใดๆ) หากจะเรียก Method หรือ Property ที่เป็น static ด้วยกันในคลาสเดียวกัน จะใช้คำว่า **`self::`** แทน

## ตัวอย่างโค้ด (Example)

```php
<?php
class MathHelper {
  
  // ประกาศ Static Method
  public static function add($a, $b) {
    return $a + $b;
  }
  
  public static function multiply($a, $b) {
    return $a * $b;
  }
}

// เรียกใช้งานได้เลยทันที ไม่ต้อง new MathHelper() 
echo MathHelper::add(5, 10);      // ผลลัพธ์: 15
echo "<br>";
echo MathHelper::multiply(5, 10); // ผลลัพธ์: 50
?>
```
