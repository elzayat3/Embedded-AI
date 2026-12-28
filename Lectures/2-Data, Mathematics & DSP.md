
---


## 1-Why data quality matters ? 

ال generalization هيشتغل كويس في  environment مختلفه

![[Pasted image 20261227143353.png]]

لو البيانات اللي بتدرّب عليها الـ AI غلط، النتائج اللي هيطلعها ممكن تكون غلط، حتى لو الموديل نفسه ممتاز.

![[Pasted image 20261227143505.png]]

![[Pasted image 20261227143803.png]]

![[Pasted image 20261227143759.png]]

![[Pasted image 20261227143817.png]]

من الرسم نقدر نستنتج إن درجة الحرارة بتزيد بمعدل **5 درجات كل ثانية.**

وده معناه إننا حولنا الأرقام الخام لمعلومة مفيدة.

![[Pasted image 20261227143905.png]]

![[Pasted image 20261227143939.png]]

![[Pasted image 20261227144035.png]]

![[Pasted image 20261227144054.png]]

![[Pasted image 20261227144143.png]]


![[Pasted image 20261227144322.png]]

![[Pasted image 20261227144344.png]]


![[Pasted image 20261227144428.png]]

![[Pasted image 20261227144441.png]]

ال `ndim` اختصار لـ **Number of Dimensions**، يعني عدد أبعاد الـ Array.


![[Pasted image 20261227144538.png]]

![[Pasted image 20261227144644.png]]

![[Pasted image 20261227144706.png]]

![[Data Representations and Semantics Explained.png]]

![[Pasted image 20261227145021.png]]
![[Pasted image 20261227145038.png]]

![[Pasted image 20261227145054.png]]

![[Pasted image 20261227145103.png]]

![[Pasted image 20261227145127.png]]



## 2-Data

![[Pasted image 20261227145509.png]]

![[Pasted image 20261227145518.png]]

![[Pasted image 20261227145534.png]]

![[Pasted image 20261227145557.png]]

![[Pasted image 20261227145632.png]]

![[Pasted image 20261227145640.png]]

![[Pasted image 20261227145718.png]]

![[Pasted image 20261227145749.png]]

![[Pasted image 20261227145806.png]]

![[Pasted image 20261227145833.png]]


![[Pasted image 20261227150240.png]]

![[Pasted image 20261227150236.png]]


![[Pasted image 20261227150300.png]]

![[Pasted image 20261227150351.png]]

![[Pasted image 20261227150417.png]]

الصورة الأصلية اللي الكاميرا التقطتها للصندوق.

تعتبر **Unstructured Data**؛ لأنها عبارة عن Pixels، ومفيش فيها حقل محدد بيقول إن الجسم الموجود عبارة عن صندوق.

![[Pasted image 20261227150510.png]]


الـ JSON هنا يعتبر **Semi-structured Data** لو حقوله مرنة وقابلة للتغيير، وقد يعتبر Structured لو بيتبع Schema ثابتًا وصارمًا.

**الخلاصة:** الموديل حلل البيانات غير المنظمة (الصورة) واستخرج منها معلومات لها معنى واضح، وهي نوع الجسم ومكانه ودرجة الثقة في اكتشافه.

![[Pasted image 20261227150606.png]]

![[Pasted image 20261227150622.png]]

![[Pasted image 20261227150644.png]]

![[Pasted image 20261227150659.png]]

![[Pasted image 20261227150712.png]]

![[Pasted image 20261227150724.png]]

## 3-NumPy

![[Pasted image 20261227151028.png]]

![[Pasted image 20261227151112.png]]

![[Pasted image 20261227151125.png]]

![[Pasted image 20261227151233.png]]

![[Pasted image 20261227151248.png]]

![[Pasted image 20261227151315.png]]

![[Pasted image 20261227151342.png]]

![[Pasted image 20261227151424.png]]

![[Pasted image 20261227151526.png]]

![[Pasted image 20261227151553.png]]

![[Pasted image 20261227151731.png]]

![[Pasted image 20261227151751.png]]

![[Pasted image 20261227152001.png]]


![[Pasted image 20261227152157.png]]

![[Pasted image 20261227152253.png]]

![[Pasted image 20261227152302.png]]

![[Pasted image 20261227152312.png]]

![[Pasted image 20261227152325.png]]

![[Pasted image 20261227152340.png]]

![[Pasted image 20261227152404.png]]

![[Pasted image 20261227152423.png]]

![[Pasted image 20261227152626.png]]

![[Pasted image 20261227152803.png]]

![[Pasted image 20261227152834.png]]

![[Pasted image 20261227152846.png]]

![[Pasted image 20261227152912.png]]

![[Pasted image 20261227152927.png]]

![[Pasted image 20261227152954.png]]

![[Pasted image 20261227153053.png]]


![[Pasted image 20261227153144.png]]

![[Pasted image 20261227153210.png]]

![[Pasted image 20261227153249.png]]

لأننا طبقنا الـ Mask على `data` بالكامل، فكل `True` بتختار صف كامل، وكل `False` بتستبعد صف كامل من الناتج.

![[Pasted image 20261227153341.png]]

![[Pasted image 20261227153355.png]]

![[Pasted image 20261227153523.png]]

![[Pasted image 20261227153915.png]]

![[Pasted image 20261227153956.png]]

![[Pasted image 20261227154003.png]]

![[Pasted image 20261227154047.png]]

![[Pasted image 20261227154056.png]]

![[Pasted image 20261227154102.png]]

![[Pasted image 20261227154141.png]]

![[Pasted image 20261227154147.png]]

![[Pasted image 20261227154155.png]]

![[Pasted image 20261227154206.png]]

![[Pasted image 20261227165953.png]]

![[Pasted image 20261227170005.png]]

![[Pasted image 20261227170010.png]]

![[Pasted image 20261227170033.png]]

![[Pasted image 20261227170103.png]]

![[Pasted image 20261227170134.png]]

![[Pasted image 20261227170157.png]]

![[Pasted image 20261227170218.png]]

![[Pasted image 20261227170230.png]]

![[Pasted image 20261227170244.png]]

![[Pasted image 20261227170419.png]]

![[Pasted image 20261227170451.png]]

![[Pasted image 20261227170504.png]]

![[Pasted image 20261227170527.png]]

## 4-Pandas

![[Pasted image 20261227170713.png]]

الـ **DataFrame** في مكتبة Pandas عبارة عن جدول بيانات، يشبه جدول Excel، لكن تقدر تتعامل معاه برمجيًا.

![[Pasted image 20261227170817.png]]

ال شلت 3 من head و tail هيديك اول 5 

![[Pasted image 20261227170911.png]]

![[Pasted image 20261227170932.png]]

**الخلاصة:** بنستخدم NumPy للعمليات الحسابية على المصفوفات، وبنستخدم Pandas لتنظيم وتحليل وتنظيف البيانات الجدولية بسهولة.

![[Pasted image 20261227171032.png]]

![[Pasted image 20261227171044.png]]

![[Pasted image 20261227171059.png]]

![[Pasted image 20261227171158.png]]

![[Pasted image 20261227171206.png]]

![[Pasted image 20261227171221.png]]

![[Pasted image 20261227171307.png]]

![[Pasted image 20261227171321.png]]

![[Pasted image 20261227171340.png]]

![[Pasted image 20261227171431.png]]

هنا بنستخدم `.loc` **في Pandas** عشان نختار صفوف معينة بناءً على شرط، ونحدد الأعمدة اللي عايزينها بالاسم.

![[Pasted image 20261227171539.png]]

![[Pasted image 20261227171633.png]]

![[Pasted image 20261227171657.png]]

![[Pasted image 20261227171755.png]]

![[Pasted image 20261227171845.png]]

![[Pasted image 20261227171909.png]]

![[Pasted image 20261227171936.png]]

![[Pasted image 20261227171957.png]]

![[Pasted image 20261227172045.png]]


![[Pasted image 20261228065518.png]]

الـ `groupby()` بتستخدم لتقسيم البيانات إلى مجموعات بناءً على عمود معين، وبعد كده نعمل عملية حسابية على كل مجموعة بشكل منفصل.

![[Pasted image 20261228065642.png]]

![[Pasted image 20261228065701.png]]

![[Pasted image 20261228065735.png]]

![[Pasted image 20261228065820.png]]

![[Pasted image 20261228065829.png]]

![[Pasted image 20261228065846.png]]

![[Pasted image 20261228065856.png]]

![[Pasted image 20261228065930.png]]

![[Pasted image 20261228070004.png]]

![[Pasted image 20261228070054.png]]

![[Pasted image 20261228070126.png]]

![[Pasted image 20261228070204.png]]

![[Pasted image 20261228070215.png]]


