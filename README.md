# BankBranch-System-by-java
B🏦 Just finished our Data Structures final project: a Bank Branch System in Java!

i built a full bank branch simulation where every feature runs on a data structure we implemented ourselves, with no built-in lists, stacks or queues.

How it works:
🔹 Accounts: stored in a doubly linked list
🔹 Teller line: a circular queue (first come, first served)
🔹 Undo history: a stack that reverses the latest transaction
🔹 Transaction log: a sorted array searched with binary search, which shows the number of comparisons

What you can do:
👨‍💼 Admin: open and close accounts, serve the next customer, undo a transaction, and view a live dashboard
🙋 Customer: join the line to deposit or withdraw, check the balance, and find transactions

am also designed a clean Swing GUI instead of a plain console, and wrote a short report comparing the Big-O complexity of every operation.

The biggest lesson: seeing why each structure fits its job. A queue for fairness, a stack for undo, and binary search only works because the log is sorted and an array gives direct access.



🏦 خلّصت مشروع الـ Data Structures النهائي: نظام Bank Branch بالجافا!

عملت محاكاة كاملة لفرع بنك، وكل ميزة فيه شغالة على data structure بنيناها بإيدينا من غير أي list أو stack أو queue جاهزة.

إزاي بيشتغل:
🔹 الحسابات: متخزنة في Double Linked List
🔹 طابور الكاشير: Circular Queue (اللي جه الأول يتخدم الأول)
🔹 سجل الـ Undo: Stack بيرجّع آخر عملية
🔹 سجل المعاملات: Array مرتب بنبحث فيه بالـ Binary Search، وبيعرض عدد المقارنات

اللي تقدر تعمله:
👨‍💼 الأدمن: يفتح ويقفل الحسابات، يخدم العميل اللي بعده، يعمل Undo، ويشوف الداشبورد
🙋 العميل: ينضم للطابور للإيداع أو السحب، يشوف رصيده، ويدوّر على معاملاته

وعملت واجهة رسومية بـ Swing بدل الـ console العادي، وكتبنا تقرير قصير بيقارن الـ Big-O لكل عملية.


