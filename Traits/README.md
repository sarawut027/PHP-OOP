# Traits (เทรตส์)

ใน PHP คลาสลูกสามารถ `extends` คลาสแม่ได้แค่คลาสเดียวเท่านั้น (Single Inheritance) 
แต่ถ้าเรามีโค้ดบางส่วนที่อยากดึงไปใช้ซ้ำในหลายๆ คลาส ที่ไม่ได้เกี่ยวข้องกันเลยล่ะ? เราจะใช้ **Traits**!

**Trait** คือชุดโค้ดที่เราเขียนเตรียมไว้ แล้วสามารถนำไป "แปะ" (ใช้คำว่า `use`) ในคลาสไหนก็ได้ตามต้องการ

## ตัวอย่างโค้ด (Example)

```php
<?php
// สร้าง Trait
trait Logger {
  public function log($message) {
    echo "[LOG]: {$message}<br>";
  }
}

trait DatabaseHelper {
  public function connect() {
    echo "Database Connected!<br>";
  }
}

// คลาสที่ 1 นำ Trait ไปใช้
class User {
  use Logger; // เอาฟังก์ชัน log เข้ามาแปะ
}

// คลาสที่ 2 นำ Trait ไปใช้ (ใช้กี่อันก็ได้)
class Post {
  use Logger, DatabaseHelper; 
}

$user = new User();
$user->log("User logged in."); // เรียกใช้ฟังก์ชันจาก Trait ได้เลย

$post = new Post();
$post->connect();
$post->log("Post created.");
?>
```
