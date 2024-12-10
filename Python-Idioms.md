### 1. Error 처리는 try..except block을 써서 해라
* 허락보다 용서가 쉽다 ㅎㅎ
### 2. 파일과 같은 리소스를 관리할 때는 context manager를 사용해라
### 3. getter, setter보다는 property를 사용해라
### 4. dynamic record에는 dictionary를 static record에는 class를 사용해라
### 5. 버려지는 변수에는 _를 사용해라
### 6. cycle index가 필요할 경우 enumerate를 사용하라
```python
# good
for i, x in enumerate(l):
    # ...
# Anti-idiom
for i in range(len(l)):
    x = l[i]  # why did you go from list to numbers back to the list?
    # ...
```
### 6. mutable sequence에는 slice를 쓰지 말고 del을 사용해라
```python
del l[j:]
del l[:i]
# Anti-idiom
l = l[:j]
l = l[i:]
```