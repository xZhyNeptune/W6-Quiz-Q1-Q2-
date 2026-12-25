# Quiz Q1 + Q2 · ส่วนปฏิบัติ · คำตอบ

ชื่อ-สกุล: นายนัฐกรณ์ ไพรพฤกษ์
รหัสนักศึกษา: 67104638
ค่าของฉัน (จาก lib/config.dart): minTitle = 5 · maxPages = 600

ทุกข้อต้องอ้างโค้ดของตัวเองเป็น `ไฟล์:บรรทัด` และใช้ภาพจากแอปของตัวเอง
คำตอบที่ไม่ตรงกับโค้ดที่ส่ง ข้อนั้นได้ 0

## A1 · validation (Q1)
- วางโค้ด validateTitle ของฉัน (lib/validators.dart:5-14):
String? validateTitle(String? v) {
  final text = (v ?? '').trim();
  if (text.isEmpty) {
    return 'กรุณากรอกชื่อหนังสือ';
  }
  if (text.length < minTitle) {
    return 'ชื่อต้องยาวอย่างน้อย $minTitle ตัวอักษร';
  }
  return null;
}
- input ที่ถูกปฏิเสธ (ยาว minTitle − 1 หลัง trim) คือ "abcd" ข้อความ error ที่ขึ้น: ชื่อต้องยาวอย่างน้อย 5 ตัวอักษร → screenshots/s2_error.png
- input ที่ผ่านพอดีขอบ (ยาว minTitle มีช่องว่างหน้า/หลัง) คือ "  abcde  "
- ทำไมช่องว่างหน้า/หลังไม่ทำให้ผลผิด: เพราะในบรรทัดที่ 6 มีการเรียก .trim() เพื่อตัดช่องว่างด้านหน้าและด้านหลังออกก่อนนำไปเช็กความยาว (text.length < minTitle) ทำให้ช่องว่างไม่ถูกนับรวมเป็นความยาวของชื่อหนังสือ

## A2 · setState (Q1)
- บรรทัดที่เรียก setState หลังกด "อ่านจบแล้ว" (lib/screens/home_screen.dart:38): setState(() => book.finished = true);
- ลองลบ setState ออกเฉพาะบรรทัดนั้น (เปลี่ยน book.finished = true ตรง ๆ) แล้วรันใหม่ เห็นอะไรบนจอ และทำไม: หน้าจอ Home ไม่เปลี่ยนทันที (ชื่อหนังสือยังไม่ถูกขีดฆ่า ไอคอนยังไม่เปลี่ยนเป็นเครื่องหมายถูก และตัวนับ อ่านจบ m/n เล่ม ยังไม่เพิ่ม) แม้ว่าค่า book.finished ในหน่วยความจำจะเปลี่ยนเป็น true แล้วก็ตาม เพราะไม่ได้เรียก setState() เพื่อแจ้ง Flutter ให้เรียก build() วาดหน้าจอใหม่ (จะเห็นเปลี่ยนก็ต่อเมื่อมีการ rebuild จากเหตุการณ์อื่น เช่น เพิ่มหนังสือเล่มใหม่)
- (ใส่ setState กลับคืนก่อนส่ง)

## A3 · รับผลลัพธ์จาก Add (Q2)
- วางโค้ดใน Home ที่รอผลจาก AddScreen (lib/screens/home_screen.dart:20-29):
  Future<void> _openAdd() async {
    final book = await Navigator.push<Book>(
      context,
      MaterialPageRoute(builder: (_) => const AddScreen()),
    );
    if (!mounted) return;
    if (book != null) {
      setState(() => _books.add(book));
    }
  }
- ในแอปของฉัน ถ้ากด Back ที่หน้าเพิ่มหนังสือ ค่าที่ได้คืออะไร และบรรทัดไหนจัดการ: ค่าที่ได้กลับมาคือ null และจัดการที่บรรทัด lib/screens/home_screen.dart:26 (if (book != null)) ซึ่งเมื่อเป็น null จะไม่เข้าไปเรียก _books.add(book) จึงไม่มีการเพิ่มหนังสือใด ๆ
- ทำไมต้องตรวจ mounted หลัง await: เพราะระหว่างที่รอ await Navigator.push ตัว HomeScreen อาจถูกปิดหรือถอดออกจาก widget tree ไปก่อนแล้ว การตรวจ if (!mounted) return; (lib/screens/home_screen.dart:25) ช่วยป้องกันไม่ให้เรียก setState() บน State ที่ถูก dispose ไปแล้ว ซึ่งจะทำให้เกิด error

## A4 · ข้อมูลระหว่างหน้า (Q2)
- Home ส่งอะไรให้ DetailScreen และส่งทางไหน (lib/screens/home_screen.dart:34 และ lib/screens/detail_screen.dart:6): ส่งอ็อบเจกต์ Book ของแถวที่ผู้ใช้แตะ ผ่านพารามิเตอร์ใน constructor DetailScreen(book: book)
- DetailScreen ส่งอะไรกลับ (lib/screens/detail_screen.dart:30): ส่งค่า bool เป็น true กลับผ่าน Navigator.pop(context, true) เมื่อกดปุ่ม "อ่านจบแล้ว" (ถ้ากด Back จะส่งกลับเป็น null)
- list ของหนังสืออยู่ที่ไหน ทำไมไม่เก็บใน AddScreen: เก็บอยู่ที่ _HomeScreenState ในตัวแปร final List<Book> _books = []; (lib/screens/home_screen.dart:16) ไม่เก็บใน AddScreen เพราะ AddScreen ถูกสร้างและทำลายทุกครั้งที่เปิด-ปิดหน้า ถ้าเก็บไว้ในนั้นข้อมูลจะหายหมดเมื่อปิดหน้า และ HomeScreen เป็นหน้าหลักที่ต้องใช้แสดงรายการและส่งต่อให้ DetailScreen
- controller ถูก dispose ที่ไหน (lib/screens/add_screen.dart:19-23): ถูก dispose ในเมธอด dispose() ของ _AddScreenState ที่บรรทัด 20 (_titleController.dispose();) และบรรทัด 21 (_pagesController.dispose();)

## การใช้ AI และแหล่งข้อมูล (ต้องกรอก ไม่หักคะแนนที่ใช้)
- ใช้อะไร (เช่น docs.flutter.dev, โค้ด Lab L4, ChatGPT, Copilot) และใช้ทำส่วนไหน: Gemini ใช้ในการเขียนคำตอบช่วยหาบรรทัดในการตอบ การเเก้ error ที่เขียนโ๕้ดผิด
- ตรวจหรือแก้อะไรเองหลังได้คำตอบ: ทดสอบรันแอปด้วยตัวเอง เช็กค่า minTitle และ maxPages ตามรหัสนักศึกษา ลองทดสอบกรณี error, กด Back, กดอ่านจบแล้ว และลองลบ setState ดูผลจริงบนหน้าจอและตรวจเลขบรรทัดให้ตรงกับโค้ดที่ส่ง
