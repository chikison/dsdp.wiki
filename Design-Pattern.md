# 1. template method
* 가상함수로 관리하는 것
* 전체적인 flow에서 특정 부부만 다를 경우, 가상함수로 만들어서 해당 부분만 구현
* https://github.com/chikison/dsdp/blob/main/DAY2/0_template_method.cpp
```c++
class Shape
{
	// template method 패턴
	void draw()
	{
		std::cout << "lock mutex\n";
		draw_imp();
		std::cout << "unlock mutex\n";
	}
protected:
	virtual void draw_imp() = 0;
};

class Rect : public Shape
{
public:
	void draw_imp() override { std::cout << "draw rect\n"; }
};

class Circle : public Shape
{
public:
	void draw_imp() override { std::cout << "draw circle\n"; }
};
```
# 2. strategy method 