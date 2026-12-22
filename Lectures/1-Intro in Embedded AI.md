
---

## 1-Roadmap

![[Pasted image 20261222130738.png]]

![[Pasted image 20261222130926.png]]


هنا مش هينفع تاخد  factor واحد ويكون هو المعيار بتاعك 


![[Pasted image 20261222131055.png]]

![[Pasted image 20261222131346.png]]


![[Pasted image 20261222131906.png]]

![[Pasted image 20261222131943.png]]

![[Pasted image 20261222132038.png]]

![[Pasted image 20261222132121.png]]


![[Pasted image 20261222132146.png]]

![[Pasted image 20261222132203.png]]

## 2-Introduction to Embedded AI

![[Pasted image 20261222132407.png]]

![[Pasted image 20261222132447.png]]


![[Pasted image 20261222132556.png]]

![[Pasted image 20261222132623.png]]

![[Pasted image 20261222132653.png]]

![[Pasted image 20261222132818.png]]

![[Pasted image 20261222132852.png]]

اللي فوق الخط البرتقالي دي اللي هتقول عليها fault اللي تحت الخط هتقول عليه normal 

![[Pasted image 20261222133154.png]]

![[Pasted image 20261222133216.png]]

اكيد مش هتغير ال rule مع كل condition 

![[Pasted image 20261222133519.png]]

![[Pasted image 20261222133811.png]]

![[Pasted image 20261222133940.png]]

![[Pasted image 20261222134003.png]]

![[Pasted image 20261222134034.png]]

![[Pasted image 20261222134052.png]]


![[Pasted image 20261222134124.png]]

![[Pasted image 20261222134212.png]]


![[Pasted image 20261222134235.png]]


**MSE = Mean Squared Error**

![[Pasted image 20261222134340.png]]


![[Pasted image 20261222134418.png]]

![[Pasted image 20261222134444.png]]

![[Pasted image 20261222134520.png]]

![[Pasted image 20261222134555.png]]


![[Pasted image 20261222134634.png]]

![[Pasted image 20261222134653.png]]

![[Pasted image 20261222134707.png]]

![[Pasted image 20261222134744.png]]

![[Pasted image 20261222134827.png]]

![[Pasted image 20261222134856.png]]

![[Pasted image 20261222134907.png]]

![[Pasted image 20261222134933.png]]

![[Pasted image 20261222134944.png]]

![[Pasted image 20261222135011.png]]

![[Pasted image 20261222135036.png]]

![[Pasted image 20261222135152.png]]

![[Pasted image 20261222135223.png]]

![[Pasted image 20261222135241.png]]

![[Pasted image 20261222135307.png]]

![[Pasted image 20261222135442.png]]

![[Pasted image 20261222135458.png]]

![[Pasted image 20261222135505.png]]

![[Pasted image 20261222135543.png]]


![[Pasted image 20261222135727.png]]

![[Pasted image 20261222135806.png]]


ال  TP : اكتشف FAULT 

ال TN : اكتشف Normal 

ال FP : لم اكتشف ال  Normal

ال FN : لم اكتشف ال FAULT

![[Pasted image 20261222140658.png]]

![[Pasted image 20261222140726.png]]

![[Pasted image 20261222140815.png]]

![[Pasted image 20261222140906.png]]

P for precision

R for Recall

![[Pasted image 20261222141131.png]]

![[Pasted image 20261222141152.png]]

![[Pasted image 20261222141239.png]]

![[Pasted image 20261222141300.png]]

![[Pasted image 20261222141330.png]]


## 3-High Bias

![[Pasted image 20261222141354.png]]

السلايد دي بتشرح مفهوم **High Bias**، وهو أحد الأسباب الأساسية للـ Under-fitting اللي شرحناه قبل كده.


![[Pasted image 20261222141645.png]]


![[Pasted image 20261222141730.png]]

![[Pasted image 20261222141751.png]]

![[Pasted image 20261222141829.png]]

![[Pasted image 20261222141852.png]]

![[Pasted image 20261222141910.png]]


## 4-Variance

![[Pasted image 20261222162559.png]]

![[Pasted image 20261222162738.png]]

![[Pasted image 20261222162843.png]]

النتائج قريبة جدًا من بعضها، لأن الموديلات اتعلمت العلاقة العامة بدل ما تعتمد على تفاصيل خاصة بكل Training Dataset.

![[Pasted image 20261222162938.png]]

![[Pasted image 20261222163428.png]]

![[Pasted image 20261222163455.png]]

![[Pasted image 20261222163539.png]]

![[Pasted image 20261222163914.png]]

خد بالك القيمة اللي عايز اوصل ليها في ال  average هيا 4 

![[Pasted image 20261222164013.png]]

![[Pasted image 20261222164146.png]]

![[Pasted image 20261222164236.png]]

![[Pasted image 20261222164311.png]]

**Training Time → How long does it take to learn?**

**Inference Time → How long does it take to predict?**

![[Pasted image 20261222164545.png]]

![[Pasted image 20261222164647.png]]

![[Pasted image 20261222164658.png]]

![[Pasted image 20261222164713.png]]

![[Pasted image 20261222164724.png]]

![[Pasted image 20261222164910.png]]

![[Pasted image 20261222164919.png]]

![[Pasted image 20261222164944.png]]

## 5-Supervised & Unsupervised& Reinforcement Learning

![[Pasted image 20261222165051.png]]

![[Pasted image 20261222165104.png]]

![[Pasted image 20261222165159.png]]

خلي بالك إن الموديل اكتشف ثلاث مجموعات، لكنه ميعرفش إن المجموعة الأولى Normal والتانية Faulty مثلاً. المهندس هو اللي بيفسر معنى كل مجموعة.

**مصدر التعلم:** الأنماط والتشابهات الموجودة داخل البيانات نفسها.

![[Pasted image 20261222165446.png]]

![[Pasted image 20261222165559.png]]

![[Pasted image 20261222165612.png]]

![[Pasted image 20261222165710.png]]

![[Pasted image 20261222165758.png]]

![[Pasted image 20261222165814.png]]

![[Pasted image 20261222165825.png]]

![[Pasted image 20261222165834.png]]

![[Pasted image 20261222165854.png]]

![[Pasted image 20261222165948.png]]

![[Pasted image 20261222170255.png]]

![[Pasted image 20261222170403.png]]

![[Pasted image 20261222170449.png]]

![[Pasted image 20261222170517.png]]

![[Pasted image 20261222170534.png]]

![[Pasted image 20261222170545.png]]


![[Pasted image 20261222170726.png]]

![[Pasted image 20261222170747.png]]

![[Pasted image 20261222170811.png]]

