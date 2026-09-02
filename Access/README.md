# Access Modifiers (การกำหนดสิทธิ์การเข้าถึง)

**Access Modifiers** คือคีย์เวิร์ดที่ใช้กำหนดว่า Properties หรือ Methods นั้นๆ สามารถถูกเรียกใช้งานจากที่ไหนได้บ้าง ช่วยในเรื่องของการทำ Encapsulation (การซ่อนข้อมูล)

ใน PHP มี 3 ระดับ:
1. **`public`** (สาธารณะ) - เข้าถึงได้จากทุกที่ (ค่าเริ่มต้นถ้าไม่กำหนดคือ public)
2. **`protected`** (ป้องกัน) - เข้าถึงได้เฉพาะในคลาสตัวเอง และคลาสลูกที่สืบทอดไป (`extends`)
3. **`private`** (ส่วนตัว) - เข้าถึงได้เฉพาะในคลาสตัวเองเท่านั้น

## ตัวอย่างโค้ด (Example)

```php
<?php
class BankAccount {
  public $accountName;     // เข้าถึงได้จากทุกที่
  protected $balance;      // เข้าถึงได้จากคลาสนี้และคลาสลูก
  private $pinCode;        // เข้าถึงได้แค่ในคลาสนี้เท่านั้น

  public function __construct($name, $balance, $pin) {
    $this->accountName = $name;
    $this->balance = $balance;
    $this->pinCode = $pin;
  }

  // Method แบบ public เพื่อเปิดให้ดูยอดเงิน (แทนที่จะดึง $balance ตรงๆ)
  public function getBalance() {
    return $this->balance;
  }

  // Method ภายใน (private) ใช้เช็ค PIN ก่อนทำรายการ
  private function verifyPin($pin) {
    return $this->pinCode === $pin;
  }

  public function withdraw($amount, $pin) {
    if ($this->verifyPin($pin)) {
      $this->balance -= $amount;
      echo "Withdraw successful. New balance: {$this->balance}<br>";
    } else {
      echo "Wrong PIN!<br>";
    }
  }
}

$myAccount = new BankAccount("John Doe", 1000, "1234");

echo $myAccount->accountName; // ใช้งานได้ (public)
// echo $myAccount->balance;  // Error! (protected)
// echo $myAccount->pinCode;  // Error! (private)

echo "<br>";
echo $myAccount->getBalance(); // ดึงยอดเงินผ่าน Public Method

echo "<br>";
$myAccount->withdraw(200, "1234"); // ถอนเงินได้
?>
```
