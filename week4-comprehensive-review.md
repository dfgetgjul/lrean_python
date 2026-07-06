Make these code changes?
week4-comprehensive-review.md
md


# Python基础综合复习 - 第29-35天

> 📌 **复习目标**：深化理解第1-3周的核心概念，通过综合题目让知识点关联起来

---

## **第29天：变量、数据类型、基础操作综合**

### 题目1：类型判断和转换
```python
# 请预测以下代码的输出结果
a = "10"
b = 10
c = 10.0
d = "10.5"

print(type(a), type(b), type(c), type(d))
print(a == b)
print(b == c)
print(int(d))  # 这行会出错吗？为什么？


你需要完成的任务：


预测每行的输出
解释为什么int(d)会出错



题目2：数据类型优先级

Python

# 完成以下代码，使得结果符合注释
result1 = 10 / 3          # 结果应该是浮点数
result2 = 10 // 3         # 结果应该是整数
result3 = 10 % 3          # 结果应该是什么？
result4 = 2 ** 3          # 结果应该是什么？

# 预测输出
print(result1, result2, result3, result4)

# 这个表达式的结果是什么类型？为什么？
result5 = 10 / 2
print(type(result5))


你需要完成的任务：


填写每个result的值
解释 / 和 // 的区别
说出result5的类型和原因



题目3：字符串和数字混合操作

Python

# 问：下面代码会输出什么或报错？为什么？
price = "100"
quantity = 5

# 错误示范 - 试试这行，看看会发生什么
# total = price * quantity
# print(total)

# 正确做法：请完成以下代码
total = int(price) * quantity
print(f"总价：{total}元")

# 进阶：将结果格式化为两位小数的浮点数
total_float = float(total)
print(f"总价：{total_float:.2f}元")


你需要完成的任务：


先试试price * quantity会输出什么（会是什么结果？）
解释为什么这样不对
改正方法是什么



题目4：变量赋值和计算

Python

# 场景：学生成绩管理
name = "小明"
chinese_score = 85
math_score = 92
english_score = 78

# 1. 计算平均分
average = (chinese_score + math_score + english_score) / 3
print(f"{name}的平均分是：{average:.1f}")

# 2. 找最高分
max_score = max(chinese_score, math_score, english_score)
print(f"最高分是：{max_score}")

# 3. 找最低分
min_score = min(chinese_score, math_score, english_score)
print(f"最低分是：{min_score}")


你需要完成的任务：


运行这个程序
解释max()和min()函数的作用
尝试添加更多学科



题目5：综合小程序

Python

# 写一个程序：计算矩形的周长和面积
# 要求：
# 1. 接受用户输入的长和宽
# 2. 计算周长：(长 + 宽) * 2
# 3. 计算面积：长 * 宽
# 4. 结果保留两位小数

# 请在下面完成代码
length = float(input("请输入矩形的长："))
width = float(input("请输入矩形的宽："))

# 你需要在这里计算周长和面积
# ...

# 然后输出结果


你需要完成的任务：


补充周长和面积的计算代码
运行程序并测试（输入长=10，宽=5）



第30天：列表综合操作


题目1：列表创建和访问

Python

# 创建一个学生成绩列表
scores = [85, 92, 78, 95, 88]

# 问题：完成以下操作
# 1. 获取第一个成绩
first = scores[0]
print("第一个成绩：", first)

# 2. 获取最后一个成绩
last = scores[-1]
print("最后一个成绩：", last)

# 3. 获取中间的成绩（第2、3、4个，索引为1、2、3）
middle = scores[1:4]
print("中间成绩：", middle)

# 4. 反转列表
reversed_scores = scores[::-1]
print("反转后：", reversed_scores)

# 5. 获取奇数位置的成绩（索引1、3...）
odd_index = scores[1::2]
print("奇数位置：", odd_index)


你需要完成的任务：


运行并理解每个切片操作
试试改变起始和结束索引
解释[::-1]是什么意思



题目2：列表修改

Python

# 初始化购物清单
shopping_list = ["苹果", "香蕉", "橙子"]

# 1. 添加"葡萄"到末尾
shopping_list.append("葡萄")
print("添加后：", shopping_list)

# 2. 在索引1处插入"梨"
shopping_list.insert(1, "梨")
print("插入后：", shopping_list)

# 3. 删除"香蕉"
shopping_list.remove("香蕉")
print("删除后：", shopping_list)

# 4. 用"番茄"替换索引2的元素
shopping_list[2] = "番茄"
print("替换后：", shopping_list)


你需要完成的任务：


逐行运行代码，观察列表如何变化
解释append()、insert()、remove()的区别
试试用del删除元素



题目3：列表统计

Python

# 一个班级的成绩列表
grades = [85, 92, 78, 92, 85, 88, 92]

# 1. 列表长度
print("共有学生数：", len(grades))

# 2. 最高分
print("最高分：", max(grades))

# 3. 最低分
print("最低分：", min(grades))

# 4. 总分
print("总分：", sum(grades))

# 5. 平均分
average = sum(grades) / len(grades)
print("平均分：", average)

# 6. 92出现几次
count_92 = grades.count(92)
print("92出现次数：", count_92)

# 7. 92的第一个位置
index_92 = grades.index(92)
print("92的位置：", index_92)


你需要完成的任务：


运行程序，理解每个函数的作用
试试添加新的成绩，看统计数据如何变化
计算中位数（排序后的中间值）



题目4：列表推导式

Python

# 1. 生成1到10的平方列表
squares = [x**2 for x in range(1, 11)]
print("平方列表：", squares)

# 2. 生成1到10中的偶数列表
evens = [x for x in range(1, 11) if x % 2 == 0]
print("偶数列表：", evens)

# 3. 将字符串列表转为大写
words = ["apple", "banana", "cherry"]
uppercase = [word.upper() for word in words]
print("大写列表：", uppercase)

# 4. 生成乘法表的列表（2*1=2, 2*2=4, ...）
times_table = [2 * x for x in range(1, 10)]
print("2的乘法表：", times_table)


你需要完成的任务：


运行每个推导式，理解其工作原理
改写成for循环的形式
创建你自己的推导式（如3的倍数列表）



题目5：综合程序 - 成绩分析系统

Python

# 程序：成绩分析系统

# 输入五个学生的成绩
scores = []
for i in range(5):
    score = float(input(f"请输入第{i+1}个学生的成绩："))
    scores.append(score)

# 计算统计数据
total = sum(scores)
average = total / len(scores)
highest = max(scores)
lowest = min(scores)

# 显示结果
print("\n--- 成绩统计 ---")
print(f"所有成绩：{scores}")
print(f"总分：{total}")
print(f"平均分：{average:.2f}")
print(f"最高分：{highest}")
print(f"最低分：{lowest}")

# 计算及格人数（60分及以上）
passed = [score for score in scores if score >= 60]
print(f"及格人数：{len(passed)}")


你需要完成的任务：


运行程序并输入测试数据
试试找出最高分学生的索引
添加功能：计算不及格人数



第31天：字符串综合操作


题目1：字符串基本操作

Python

text = "  Hello, World!  "

# 1. 字符串长度
print("长度：", len(text))

# 2. 转为大写
print("大写：", text.upper())

# 3. 转为小写
print("小写：", text.lower())

# 4. 删除前后空格
print("去除空格：", text.strip())

# 5. 替换字符
print("替换：", text.replace("World", "Python"))

# 6. 查找位置
print("查找位置：", text.find("World"))

# 7. 判断是否包含
print("是否包含Hello：", "Hello" in text)


你需要完成的任务：


运行每个操作，观察结果
试试find()找不到会返回什么
尝试replace()替换多个地方



题目2：字符串分割和连接

Python

# 1. 分割
sentence = "Python is awesome and fun"
words = sentence.split(" ")
print("分割结果：", words)

# 2. 连接
new_sentence = "-".join(words)
print("连接结果：", new_sentence)

# 3. 处理CSV数据
csv_line = "Alice,25,Beijing,Engineer"
data = csv_line.split(",")
print("CSV解析：", data)

# 4. 反向连接
print("反向连接：", "/".join(data))


你需要完成的任务：


运行程序理解split()和join()
试试用不同的分割符
尝试处理有多个分割符的字符串



题目3：字符串格式化

Python

name = "Alice"
age = 25
score = 95.5
city = "Beijing"

# 方法1：% 格式化
print("我叫%s，今年%d岁，成绩是%.1f分" % (name, age, score))

# 方法2：.format() 格式化
print("我叫{}，今年{}岁，城市是{}".format(name, age, city))

# 方法3：f-string 格式化（最现代）
print(f"我叫{name}，今年{age}岁，成绩是{score:.1f}分")

# 方法4：带表达式的f-string
print(f"明年年龄：{age + 1}")
print(f"成绩是否优秀（>=90）：{score >= 90}")


你需要完成的任务：


运行三种格式化方法，对比输出
理解%.1f是什么意思
用f-string重写前两种方法



题目4：字符串检查方法

Python

# 1. 统计字符出现次数
text = "hello world"
print("e出现次数：", text.count('e'))
print("l出现次数：", text.count('l'))

# 2. 检查字符串内容
s = "12345"
print("全是数字：", s.isdigit())

s = "abc"
print("全是字母：", s.isalpha())

s = "Hello123"
print("是字母数字：", s.isalnum())

# 3. 字符串起始和结束
url = "https://www.example.com"
print("以https开头：", url.startswith("https"))
print("以.com结尾：", url.endswith(".com"))


你需要完成的任务：


运行程序理解各个检查方法
试试用这些方法验证用户输入
结合if语句进行条件判断



题目5：综合程序 - 文本分析器

Python

# 程序：文本分析器

text = "Python is great. Python is powerful. Python is easy to learn."

# 1. 转为小写
text_lower = text.lower()

# 2. 替换标点符号
text_clean = text_lower.replace(".", "").replace(",", "")

# 3. 分割成单词
words = text_clean.split()

# 4. 统计单词数
print(f"单词总数：{len(words)}")

# 5. 统计唯一单词
unique_words = set(words)
print(f"唯一单词数：{len(unique_words)}")

# 6. 统计Python出现次数
python_count = words.count("python")
print(f"'Python'出现次数：{python_count}")

# 7. 找最长单词
longest = max(words, key=len)
print(f"最长单词：{longest}（长度：{len(longest)}）")

# 8. 找最短单词
shortest = min(words, key=len)
print(f"最短单词：{shortest}（长度：{len(shortest)}）")


你需要完成的任务：


逐行运行程序
理解用set()去重的原理
试试分析其他文本



第32天：字典综合操作


题目1：字典创建和访问

Python

# 创建一个学生信息字典
student = {
    "name": "小明",
    "age": 18,
    "city": "北京",
    "score": 95
}

# 1. 访问值
print("姓名：", student["name"])
print("年龄：", student["age"])

# 2. 使用get()方法（安全的）
print("分数：", student.get("score"))
print("电话：", student.get("phone", "未提供"))  # 键不存在时返回默认值

# 3. 获取所有键
print("所有键：", list(student.keys()))

# 4. 获取所有值
print("所有值：", list(student.values()))

# 5. 获取所有键值对
print("键值对：", list(student.items()))


你需要完成的任务：


运行程序理解各个方法
解释为什么要用get()而不是直接访问
试试添加新的学生



题目2：字典修改

Python

person = {"name": "Alice", "age": 25}

# 1. 添加新键值对
person["city"] = "Beijing"
print("添加后：", person)

# 2. 修改现有键的值
person["age"] = 26
print("修改后：", person)

# 3. 使用update()批量修改
person.update({"age": 27, "job": "Engineer"})
print("批量修改后：", person)

# 4. 删除键值对
del person["city"]
print("删除后：", person)

# 5. 使用pop()删除并返回值
job = person.pop("job")
print(f"删除的值：{job}")
print("删除后：", person)


你需要完成的任务：


逐步运行程序，观察字典如何变化
理解update()、del、pop()的区别
试试用其他方法删除键值对



题目3：字典推导式

Python

# 1. 创建平方字典
squares = {x: x**2 for x in range(1, 6)}
print("平方字典：", squares)

# 2. 创建学生成绩字典
students = ["Alice", "Bob", "Carol"]
scores = [95, 87, 92]
grade_dict = {name: score for name, score in zip(students, scores)}
print("成绩字典：", grade_dict)

# 3. 过滤字典
filtered = {k: v for k, v in grade_dict.items() if v >= 90}
print("及格学生：", filtered)

# 4. 转换字典值
doubled = {k: v*2 for k, v in grade_dict.items()}
print("成绩翻倍：", doubled)


你需要完成的任务：


运行每个推导式
改写成for循环形式
创建反向字典（值作为键，键作为值）



题目4：字典遍历

Python

student_scores = {
    "Alice": 95,
    "Bob": 87,
    "Carol": 92,
    "David": 78
}

# 1. 遍历键
print("所有学生：")
for name in student_scores:
    print(f"  {name}")

# 2. 遍历值
print("\n所有成绩：")
for score in student_scores.values():
    print(f"  {score}")

# 3. 同时遍历键和值
print("\n学生成绩：")
for name, score in student_scores.items():
    print(f"  {name}: {score}")

# 4. 对成绩进行排序
print("\n成绩排序（从高到低）：")
for name, score in sorted(student_scores.items(), key=lambda x: x[1], reverse=True):
    print(f"  {name}: {score}")


你需要完成的任务：


运行各个遍历方法
理解sorted()中的key参数
尝试按学生名字排序



题目5：综合程序 - 班级成绩管理系统

Python

# 程序：班级成绩管理系统

# 创建班级成绩字典
class_grades = {
    "Alice": 95,
    "Bob": 87,
    "Carol": 92,
    "David": 78,
    "Eve": 88
}

# 1. 显示所有学生成绩
print("=== 班级成绩 ===")
for name, score in class_grades.items():
    print(f"{name}: {score}")

# 2. 计算平均分
average = sum(class_grades.values()) / len(class_grades)
print(f"\n平均分：{average:.2f}")

# 3. 找最高分
max_score = max(class_grades.values())
top_students = [name for name, score in class_grades.items() if score == max_score]
print(f"最高分：{max_score}（学生：{', '.join(top_students)}）")

# 4. 找最低分
min_score = min(class_grades.values())
print(f"最低分：{min_score}")

# 5. 统计优秀人数（>=90）
excellent = {name: score for name, score in class_grades.items() if score >= 90}
print(f"优秀人数：{len(excellent)}")

# 6. 按成绩排序显示
print("\n=== 成绩排序（从高到低） ===")
for name, score in sorted(class_grades.items(), key=lambda x: x[1], reverse=True):
    status = "优秀" if score >= 90 else "及格" if score >= 60 else "不及格"
    print(f"{name}: {score} ({status})")


你需要完成的任务：


逐行运行程序
理解列表推导式的复杂用法
尝试添加更多功能（如统计及格人数）



第33天：条件判断综合


题目1：if-elif-else嵌套

Python

# 程序：学生成绩评级

score = float(input("请输入学生成绩："))

if score < 0 or score > 100:
    print("成绩无效！")
elif score >= 90:
    print("成绩等级：A（优秀）")
elif score >= 80:
    print("成绩等级：B（良好）")
elif score >= 70:
    print("成绩等级：C（中等）")
elif score >= 60:
    print("成绩等级：D（及格）")
else:
    print("成绩等级：F（不及格）")


你需要完成的任务：


运行程序，测试不同的成绩
理解elif的执行顺序
改变评分标准，再试一次



题目2：逻辑运算综合

Python

# 程序：用户登录系统

username = input("请输入用户名：")
password = input("请输入密码：")
age = int(input("请输入年龄："))

# 条件：用户名是admin，密码是123456，年龄>=18
if username == "admin" and password == "123456" and age >= 18:
    print("✅ 登录成功")
elif username == "admin" and password == "123456":
    print("⚠️ 年龄不符")
elif username == "admin":
    print("❌ 密码错误")
else:
    print("❌ 用户名错误")


你需要完成的任务：


运行程序，测试各种情况
理解and、or、not的用法
尝试添加更多用户



题目3：多条件判断

Python

# 程序：判断是否是闰年

year = int(input("请输入年份："))

# 闰年条件：4的倍数 且 不是100的倍数，或 400的倍数
if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
    print(f"{year}是闰年")
else:
    print(f"{year}不是闰年")


你需要完成的任务：


运行程序，测试几个年份（如2000、2020、2021）
理解闰年的规则
试试用不同的逻辑写出这个判断



题目4：条件判断与数据结构

Python

# 程序：购物折扣计算

item_price = float(input("请输入商品价格："))
quantity = int(input("请输入购买数量："))

total = item_price * quantity

# 根据总价进行折扣
if total >= 1000:
    discount_rate = 0.15
elif total >= 500:
    discount_rate = 0.10
elif total >= 100:
    discount_rate = 0.05
else:
    discount_rate = 0

discount = total * discount_rate
final_price = total - discount

print(f"商品价格：{item_price}")
print(f"购买数量：{quantity}")
print(f"原总价：{total:.2f}")
print(f"折扣率：{discount_rate * 100}%")
print(f"折扣金额：{discount:.2f}")
print(f"最终价格：{final_price:.2f}")


你需要完成的任务：


运行程序，测试不同的价格和数量
理解如何根据条件改变折扣率
尝试添加会员折扣功能



题目5：综合程序 - 电影票价计算

Python

# 程序：电影票价计算

age = int(input("请输入观影人的年龄："))
movie_type = input("请输入电影类型（普通/大片）：")
is_student = input("是否是学生（是/否）：")

# 基础票价
base_price = 50

# 根据电影类型调整价格
if movie_type == "大片":
    price = base_price + 10
else:
    price = base_price

# 根据年龄和学生身份进行折扣
if age < 12:
    price *= 0.5  # 儿童票半价
elif age >= 60:
    price *= 0.7  # 老年票7折
elif is_student == "是":
    price *= 0.8  # 学生票8折

print(f"电影类型：{movie_type}")
print(f"购票人年龄：{age}")
print(f"是否学生：{is_student}")
print(f"票价：{price:.2f}元")


你需要完成的任务：


运行程序，测试各种情况
理解多层条件判断的流程
尝试改变价格和折扣规则



第34天：循环综合


题目1：for循环基础

Python

# 1. 简单循环
print("1到5的数字：")
for i in range(1, 6):
    print(i, end=" ")
print()

# 2. range()的不同用法
print("\nrange(5):", list(range(5)))           # 0-4
print("range(1, 6):", list(range(1, 6)))     # 1-5
print("range(0, 10, 2):", list(range(0, 10, 2)))  # 步长为2

# 3. 遍历列表
colors = ["红", "绿", "蓝"]
for i, color in enumerate(colors):
    print(f"第{i+1}个颜色：{color}")


你需要完成的任务：


运行程序，理解range()的三种用法
解释enumerate()的作用
试试改变步长和范围



题目2：while循环

Python

# 1. 简单计数
print("计数10到1：")
n = 10
while n > 0:
    print(n, end=" ")
    n -= 1
print()

# 2. 累加求和
print("\n求1到100的和：")
total = 0
n = 1
while n <= 100:
    total += n
    n += 1
print(f"总和：{total}")

# 3. 输入验证
print("\n输入1到5之间的数字：")
while True:
    num = int(input("请输入（1-5）："))
    if 1 <= num <= 5:
        print(f"✅ 你输入了{num}")
        break
    else:
        print("❌ 输入无效，请重试")


你需要完成的任务：


逐段运行程序
理解while True和break的用法
尝试改变条件



题目3：循环控制（break和continue）

Python

# 1. break - 退出循环
print("使用break退出循环：")
for i in range(1, 10):
    if i == 5:
        break
    print(i, end=" ")
print("\n循环已退出")

# 2. continue - 跳过当前迭代
print("\n跳过偶数（使用continue）：")
for i in range(1, 11):
    if i % 2 == 0:
        continue
    print(i, end=" ")
print()

# 3. 组合使用
print("\n查找第一个大于100的数：")
for i in range(1, 1000):
    if i > 100:
        print(f"找到：{i}")
        break


你需要完成的任务：


运行程序理解break和continue
解释什么时候用break，什么时候用continue
尝试写一个找质数的循环



题目4：嵌套循环

Python

# 1. 九九乘法表
print("=== 九九乘法表 ===")
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}×{i}={i*j}", end="\t")
    print()

# 2. 矩阵
print("\n=== 3×3矩阵 ===")
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i*3 + j}", end=" ")
    print()


你需要完成的任务：


逐行运行程序，理解嵌套循环
解释内层循环如何执行
尝试创建其他图案（如三角形）



题目5：综合程序 - 猜数字游戏

Python

# 程序：猜数字游戏

import random

print("=== 欢迎来到猜数字游戏 ===")
target = random.randint(1, 100)
attempts = 0
max_attempts = 10

while attempts < max_attempts:
    guess = int(input(f"\n请猜一个1-100的数字（剩余次数{max_attempts - attempts}）："))
    attempts += 1
    
    if guess == target:
        print(f"🎉 恭喜！你猜对了！数字是{target}")
        print(f"你用了{attempts}次猜对")
        break
    elif guess < target:
        print("❌ 太小了，再试试")
    else:
        print("❌ 太大了，再试试")
else:
    print(f"\n😢 遗憾！次数用尽，正确答案是{target}")


你需要完成的任务：


运行程序，体验完整的游戏流程
理解while-else的用法
理解为什么要用random.randint()



第35天：函数综合


题目1：函数基础

Python

# 1. 无参数函数
def greet():
    print("你好！欢迎来到Python世界")

greet()

# 2. 有参数函数
def add(a, b):
    result = a + b
    return result

print("5 + 3 =", add(5, 3))

# 3. 默认参数
def greet_with_name(name, greeting="你好"):
    print(f"{greeting}，{name}！")

greet_with_name("小明")
greet_with_name("小红", "晚安")

# 4. 多个返回值
def get_max_min(lst):
    return max(lst), min(lst)

numbers = [5, 2, 8, 1, 9]
max_num, min_num = get_max_min(numbers)
print(f"最大值：{max_num}，最小值：{min_num}")


你需要完成的任务：


逐个运行函数
理解参数和返回值的作用
尝试改变默认参数



题目2：函数与数据结构

Python

# 1. 处理列表
def sum_list(lst):
    total = 0
    for num in lst:
        total += num
    return total

numbers = [1, 2, 3, 4, 5]
print("列表和：", sum_list(numbers))

# 2. 处理字典
def get_average_score(student_dict):
    total = sum(student_dict.values())
    average = total / len(student_dict)
    return average

scores = {"Alice": 95, "Bob": 87, "Carol": 92}
print("平均分：", get_average_score(scores))

# 3. 处理字符串
def count_chars(text):
    char_count = {}
    for char in text:
        if char != ' ':
            char_count[char] = char_count.get(char, 0) + 1
    return char_count

result = count_chars("hello world")
print("字符统计：", result)


你需要完成的任务：


运行每个函数
理解函数如何处理不同的数据结构
尝试改写count_chars()函数



题目3：多个参数

Python

# 1. 位置参数
def calculate_total(price, quantity, tax_rate=0.1):
    subtotal = price * quantity
    tax = subtotal * tax_rate
    total = subtotal + tax
    return subtotal, tax, total

sub, tax, total = calculate_total(100, 5, 0.1)
print(f"小计：{sub}，税：{tax}，总计：{total}")

# 2. 可变数量参数
def sum_numbers(*args):
    return sum(args)

print("总和：", sum_numbers(1, 2, 3, 4, 5))

# 3. 关键字参数
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}：{value}")

print_info(name="小明", age=18, city="北京")


你需要完成的任务：


运行各个函数
理解*args和**kwargs的用法
尝试结合位置参数和关键字参数



题目4：函数嵌套和作用域

Python

# 1. 函数嵌套
def outer():
    x = 10
    
    def inner():
        print(f"内部函数访问外部变量：x = {x}")
    
    inner()

outer()

# 2. 全局和局部变量
total = 0  # 全局变量

def add_to_total(num):
    global total  # 声明使用全局变量
    total += num
    return total

print("添加5：", add_to_total(5))
print("添加3：", add_to_total(3))
print("最终总数：", total)


你需要完成的任务：


运行程序理解作用域
解释global关键字的作用
尝试不用global会发生什么



题目5：综合程序 - 学生成绩管理系统

Python

# 程序：学生成绩管理系统

# 数据
students = {
    "小明": {"Chinese": 85, "Math": 92, "English": 78},
    "小红": {"Chinese": 92, "Math": 88, "English": 95},
    "小王": {"Chinese": 78, "Math": 75, "English": 80}
}

# 函数1：计算单个学生的总分
def calculate_total(scores_dict):
    return sum(scores_dict.values())

# 函数2：计算单个学生的平均分
def calculate_average(scores_dict):
    total = sum(scores_dict.values())
    return total / len(scores_dict)

# 函数3：显示学生信息
def display_student(name, scores):
    total = calculate_total(scores)
    average = calculate_average(scores)
    print(f"\n学生：{name}")
    print(f"成绩：语文={scores['Chinese']}，数学={scores['Math']}，英文={scores['English']}")
    print(f"总分：{total}，平均分：{average:.2f}")

# 函数4：找最好的学科
def best_subject(scores):
    best = max(scores, key=scores.get)
    return best, scores[best]

# 主程序
print("=== 学生成绩管理系统 ===")
for name, scores in students.items():
    display_student(name, scores)
    subject, score = best_subject(scores)
    print(f"最好的学科：{subject}（{score}分）")

# 找成绩最好的学生
print("\n=== 排名 ===")
sorted_students = sorted(
    students.items(),
    key=lambda x: calculate_average(x[1]),
    reverse=True
)
for rank, (name, scores) in enumerate(sorted_students, 1):
    avg = calculate_average(scores)
    print(f"第{rank}名：{name}（平均分{avg:.2f}）")


你需要完成的任务：


逐行运行程序，理解整个系统
解释lambda函数的作用
尝试添加新功能（如新增学生）



📋 复习进度检查表

天数主题复习内容状态第29天变量和数据类型类型判断、转换、混合运算⬜第30天列表操作创建、修改、推导式、统计⬜第31天字符串操作基本操作、格式化、分析⬜第32天字典操作创建、修改、推导式、遍历⬜第33天条件判断if-elif-else、逻辑运算、嵌套⬜第34天循环操作for、while、break、continue⬜第35天函数操作定义、参数、返回值、综合⬜


🎯 复习建议


学习方法


逐题作答：不要跳过任何题目，每题都要理解
分析输出：预测输出结果，然后运行验证
代码改进：尝试用不同方法解决同一个问题
举一反三：完成题目后，想想如何扩展它


常见问题


❌ 只看不练 → ✅ 必须亲手敲代码
❌ 不理解原理 → ✅ 问为什么，而不是只记结果
❌ 跳过难题 → ✅ 难题更要多做
❌ 不做对比 → ✅ 用多种方法解决问题


时间安排


📅 每天2-3小时：完成该天的5个题目
📅 第一遍：理解题目意思（20分钟）
📅 第二遍：动手写代码（60分钟）
📅 第三遍：验证和优化（40分钟）


完成后


✅ 整理这7天的所有代码
✅ 准备一个总结笔记
✅ 找出自己最容易出错的地方
✅ 为进入新内容做准备



💪 加油！


这7天的复习会让你：


🧠 对基础概念理解更深
💻 编写代码更熟练
🎯 问题解决能力更强
🚀 为学新内容打好基础


完成每一天都要打卡✓，坚持就是胜利！




加油！开始第29天吧！🚀
