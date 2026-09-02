# Iterables (อิเทอเรเบิลส์)

**Iterable** เป็นประเภทข้อมูล (Type Hint) ชนิดหนึ่งที่บ่งบอกว่า ตัวแปรตัวนี้ "สามารถนำไปวนลูปด้วย `foreach` ได้"

ใน PHP สิ่งที่เป็น Iterable ได้มีอยู่ 2 อย่าง:
1. **Array** (อาร์เรย์ทั่วไป)
2. **Object ที่นำเอา Interface ชื่อ `Traversable` มาใช้** (เช่น `Iterator` หรือ `IteratorAggregate`)

**ประโยชน์:** เราใช้กำหนดตอนเขียนฟังก์ชัน (Type Declaration) เพื่อความชัวร์ว่า ข้อมูลที่ส่งเข้ามาต้องสามารถใช้ใน `foreach` ได้เท่านั้น ป้องกัน Error

## ตัวอย่างโค้ด (Example)

```php
<?php
// ฟังก์ชันนี้บังคับว่า สิ่งที่รับมา (Parameter) ต้องวนลูปได้เท่านั้น
function printIterable(iterable $myIterable) {
  foreach($myIterable as $item) {
    echo $item . "<br>";
  }
}

$arr = ["Apple", "Banana", "Cherry"];

// อาร์เรย์ เป็น Iterable อยู่แล้ว สามารถโยนเข้าไปได้เลย
printIterable($arr);

echo "<br>";

// ----------------------------------------------------
// ตัวอย่างขั้นสูง: สร้าง Object ที่สามารถนำไปวนลูปได้
// (ต้อง implement Iterator interface ของ PHP)
class MyIterator implements Iterator {
  private $items = [];
  private $pointer = 0;

  public function __construct($items) {
    $this->items = array_values($items);
  }

  public function current(): mixed { return $this->items[$this->pointer]; }
  public function key(): mixed { return $this->pointer; }
  public function next(): void { $this->pointer++; }
  public function rewind(): void { $this->pointer = 0; }
  public function valid(): bool { return isset($this->items[$this->pointer]); }
}

$iterator = new MyIterator(["A", "B", "C"]);

// โยน Object ที่เป็น Iterator เข้าไป ก็ทำงานได้เหมือนกัน!
printIterable($iterator);
?>
```
