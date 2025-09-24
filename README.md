
هذا مشروع بسيط يوضح كيفية عمل **بلوكشين** بلغة بايثون، مع دوال لإضافة الكتل واستعراضها والتعدين.


1. **Block class**
   - كل كتلة فيها:
     - رقم الكتلة (index)
     - الوقت (timestamp)
     - البيانات (data)
     - هاش الكتلة السابقة (previous_hash)
     - nonce
     - هاش الكتلة الحالي (hash)
   - دالة `calculate_hash()` لحساب هاش الكتلة.
   - دالة `mine_block(difficulty)` للتعدين.

2. **Blockchain class**
   - سلسلة الكتل (chain)
   - دالة `create_genesis_block()` لإنشاء الكتلة الأولى.
   - دالة `get_last_block()` للحصول على آخر كتلة.
   - دالة `add_block(new_block)` لإضافة كتلة جديدة بعد التعدين.
   - دالة `blocks_explorer()` لاستعراض جميع الكتل.


1. ثبّت بايثون 3.
2. شغّل الكود:
```bash
python blockchain.py
