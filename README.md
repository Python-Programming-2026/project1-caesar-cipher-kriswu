[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/fPQK30A4)
```python
#凯撒密码
#本项目实现凯撒密码加密功能，将输入的文本按固定偏移量进行字母替换加密
def mima(text,shift):#定义加密函数
    result = ""
    for char in text:#把字母一个一个拿出来遍历
        if char.islower():#这个islower可以找出小写字母
            result+=chr((ord(char)-ord('a') + shift) % 26 +ord('a'))
        elif char.isupper():#isupper可以找出大写字母
            result+=chr((ord(char)-ord('A')+shift) %26 + ord('A'))
        else:
            result += char
    return result

#主程序
text = input("请输入：")
shift = 4#改变四位
mima_text = mima(text,shift)
print("加密结果：",mima_text)
#本项目写的过程中部分问了ai大概一些语法之类的问题，其他都由自己全部编写
```
