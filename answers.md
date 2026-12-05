# Lab L2 · answers.md (TH)

ชื่อ-สกุล: กมลชนก นิลพัฒน์
รหัสนักศึกษา: 67101865
ลิงก์ repo: https://github.com/kamonchanok-code/lab02_grade.git

## Q1 · ลำดับเงื่อนไข
ทำไม if ใน `gradeFor()` ต้องเรียงจาก A ลงมา? ถ้าย้าย `if (score >= 50) return 'D';` ขึ้นเป็นบรรทัดแรก `gradeFor(85)` จะได้อะไร? และทำไมคะแนน 101 ต้อง throw แทนการคืน F?

- ในฟังก์ชัน `gradeFor()` (`lib/grade.dart`) ต้องเรียงเงื่อนไข `if` จากเกรดสูงสุด (`>= 80` ลงมาถึง `>= 50`) เพราะเมื่อเงื่อนไขแรกที่เป็นจริงถูกจับได้ คำสั่ง `return` จะจบการทำงานและส่งค่ากลับทันที
- หากย้าย `if (score >= 50) return 'D';` ขึ้นเป็นบรรทัดแรก `gradeFor(85)` จะคืนค่า `'D'` เพราะเงื่อนไข `85 >= 50` เป็นจริงตั้งแต่บรรทัดแรก ทำให้ไม่ลงไปตรวจเงื่อนไขของเกรด A
- คะแนน `101` ต้อง `throw RangeError.range(score, 0, 100, 'score')` แทนการคืน `'F'` เพราะคะแนนที่อยู่นอกช่วง `0–100` เป็นข้อมูลที่ผิดพลาด (invalid input) ไม่ใช่คะแนนสอบตก การโยน error ช่วยให้ตรวจพบความผิดพลาดของข้อมูลได้ทันทีแทนที่จะคำนวณเกรดผิดไปเงียบๆ

## Q2 · null safety
ทำไม `nickname` เป็น `String?` แต่ `name` เป็น `String`? `nickname ?? name` ให้ค่าอะไรกับนักศึกษาแต่ละคนในแอปของคุณ?

- ในคลาส `Student` (`lib/grade.dart`) กำหนดให้ `name` เป็น `String` (non-nullable) เพราะนักศึกษาทุกคนต้องมีชื่อจริงเสมอ ส่วน `nickname` เป็น `String?` (nullable) เพราะเป็นข้อมูลเสริม นักศึกษาบางคนอาจไม่มีชื่อเล่นจึงเป็น `null` ได้ ซึ่ง null safety บังคับให้เราจัดการกรณีค่าว่างตั้งแต่ตอนเขียนโค้ด
- ใน getter `displayName => nickname ?? name;` จะคืนค่า `nickname` ถ้าไม่เป็น `null` แต่ถ้าเป็น `null` จะใช้ `name` แทน ผลลัพธ์ของนักศึกษาทั้ง 3 คนใน `lib/main.dart` คือ:
  1. `Student(name: 'Nok Srisuk', score: 85)` (`nickname` เป็น `null`) → ได้ `'Nok Srisuk'`
  2. `Student(name: 'Somchai Jaidee', nickname: 'Chai', score: 79.5)` (มี `nickname`) → ได้ `'Chai'`
  3. `Student(name: 'Supitcha Wongsawat-Rattanaporn Na Ayutthaya', score: 49.5)` (`nickname` เป็น `null`) → ได้ `'Supitcha Wongsawat-Rattanaporn Na Ayutthaya'`

## Q3 · Layout
ตอนลบ `Expanded` รอบชื่อ คุณเห็นอะไร (คัดลอกข้อความ error) และเพราะอะไร? `LayoutBuilder` ใช้ค่าอะไรเลือก Row หรือ Column และทำไมดีกว่ากำหนดความกว้างตายตัว?

- ตอนลบ `Expanded` รอบ `Column` ใน `ResultCard` (`lib/main.dart`) หน้าจอแสดงแถบสีเหลืองสลับดำที่ขอบขวาของการ์ดชื่อยาว และใน Terminal แสดงข้อความ error ดังนี้:
  `A RenderFlex overflowed by 53 pixels on the right.`
  (เกิดที่ widget `Row` ใน `lib/main.dart`) สาเหตุเพราะ `Row` ไม่ได้จำกัดความกว้างสูงสุดให้กับลูก (`Column` ของชื่อ) ทำให้ข้อความชื่อยาวพยายามขยายออกด้านขวาจนล้นพื้นที่การ์ด การห่อด้วย `Expanded` จะกำหนดขอบเขตความกว้างที่เหลือให้ `Text` รู้ว่าต้องตัดขึ้นบรรทัดใหม่
- ใน `GradePage` (`lib/main.dart`) `LayoutBuilder` ใช้ค่า `box.maxWidth` (ความกว้างสูงสุดจริงของพื้นที่ที่ได้รับจาก parent) มาเทียบกับ `breakpoint` (`600`) เพื่อเลือกว่าจะใช้ `Row` (`box.maxWidth > 600`) หรือ `Column` ซึ่งดีกว่าการกำหนดความกว้างตายตัว เพราะหน้าจอสามารถปรับการจัดวางได้อัตโนมัติตามขนาดจริงของทุกอุปกรณ์ ทั้งแนวตั้ง แนวนอน มือถือ และแท็บเล็ตโดยไม่ล้นจอ

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | score ของ Nok = 85 (ค่าเดิม) | วงกลมแสดง A | วงกลมแสดง A |
| Boundary | แก้เป็น 80 แล้วกด r | A | วงกลมแสดง A |
| Boundary | แก้เป็น 79.9 แล้วกด r | B+ | วงกลมแสดง B+ |
| Boundary | แก้เป็น 49.9 แล้วกด r | F | วงกลมแสดง F |
| Failure | แก้เป็น 101 แล้วกด r | จอแดง RangeError (แล้วแก้กลับเป็น 85) | ขึ้นจอแดง RangeError (Invalid value: Not in inclusive range 0..100: 101.0) แล้วแก้กลับเป็น 85 |
| Layout | หมุนจอเป็นแนวนอน | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ | แสดงการ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ |
| Automated | `flutter test` | “All tests passed!” | All tests passed! (ผ่านครบ 12 tests) |

## การใช้ AI
ใช้ Gemini ช่วยแนะนำลำดับขั้นตอนการทำแล็บ การแก้ปัญหา Gradle build บน Windows (locale ปี พ.ศ. ใน `android/gradle.properties`) และช่วยเรียบเรียงคำอธิบายใน `answers.md` โดยทดลองรัน ทดสอบโค้ด และตรวจสอบผลลัพธ์ด้วยตนเองทั้งหมด