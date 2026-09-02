# Interfaces (อินเทอร์เฟซ)

**Interface** คล้ายกับสัญญา หรือข้อตกลง (Contract) ที่คลาสใดก็ตามที่เอาไปใช้ จะต้องปฏิบัติตามอย่างเคร่งครัด 

ความแตกต่างระหว่าง Interface และ Abstract Class:
1. Interface จะมี **เฉพาะ** Method ที่ไม่มีการเขียนเนื้อหา (ห้ามมี Method ปกติเลย)
2. ใน Interface ทุก Method บังคับต้องเป็น `public`
3. คลาสหนึ่งคลาสสามารถนำ Interface ไปใช้พร้อมกันได้ **หลายตัว** (Multiple Inheritance ชนิดหนึ่ง) โดยใช้คำว่า **`implements`** 

## ตัวอย่างโค้ด (Example)

```php
<?php
// สร้างข้อตกลงที่ 1
interface AnimalInterface {
  public function makeSound();
}

// สร้างข้อตกลงที่ 2
interface PetInterface {
  public function play();
}

// นำข้อตกลงไปใช้ ต้องทำตามทั้งคู่!
class Dog implements AnimalInterface, PetInterface {
  
  // ต้องมีเมธอดนี้ (จาก AnimalInterface)
  public function makeSound() {
    echo "Bark<br>";
  }

  // ต้องมีเมธอดนี้ (จาก PetInterface)
  public function play() {
    echo "Playing fetch!<br>";
  }
}

$dog = new Dog();
$dog->makeSound();
$dog->play();
?>
```
