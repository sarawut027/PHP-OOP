# Inheritance (การสืบทอด)

**Inheritance** คือกระบวนการที่คลาสหนึ่งสามารถรับ (สืบทอด) Properties และ Methods มาจากอีกคลาสหนึ่งได้ โดยใช้คำว่า **`extends`**

- **Parent Class (คลาสแม่ / Superclass):** คลาสที่เป็นต้นแบบ
- **Child Class (คลาสลูก / Subclass):** คลาสที่ไปสืบทอดเขามา

**ประโยชน์:** ช่วยลดความซ้ำซ้อนของโค้ด โค้ดไหนที่ใช้งานเหมือนกันก็เอาไว้ที่คลาสแม่ แล้วให้คลาสลูกดึงไปใช้

## ตัวอย่างโค้ด (Example)

```php
<?php
// คลาสแม่ (Parent)
class Animal {
  public $name;
  
  public function __construct($name) {
    $this->name = $name;
  }

  public function eat() {
    echo "{$this->name} is eating.<br>";
  }
}

// คลาสลูก (Child) สืบทอดมาจาก Animal
class Dog extends Animal {
  // Dog ได้รับ property $name และ method eat() มาโดยอัตโนมัติ
  
  public function bark() {
    echo "{$this->name} says Woof!<br>";
  }
}

class Cat extends Animal {
  public function meow() {
    echo "{$this->name} says Meow!<br>";
  }
}

$dog = new Dog("Buddy");
$dog->eat();  // เรียกใช้งาน method จากคลาสแม่
$dog->bark(); // เรียกใช้งาน method ของคลาสลูกเอง

$cat = new Cat("Kitty");
$cat->eat();
$cat->meow();
?>
```
