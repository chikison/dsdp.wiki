# 1. Template method
* 변하는 부분을 가상함수로 관리하는 것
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

# 2. Strategy
* 변하는 부분을 class로 따로 떼어서 분리. 떼어낸 class에서 가상함수로 관리
* 실행시간에 정책 변경 가능. 다른 class를 호출하면 되므로
* 멤버 데이터 접근 안되는 단점 있음. 그래서 따로 전달해줘야 됨
* https://github.com/chikison/dsdp/blob/main/DAY2/0_strategy.cpp
```c++
// Validation 정책을 다른 클래스로 설계
struct IValidator
{
	virtual bool validate(const std::string& s, char c) = 0;
	virtual bool is_complete(const std::string& s) { return true; }
	virtual ~IValidator() {}
};

class LimitDigitValidator : public IValidator
{
	int limit;
public:
	LimitDigitValidator(int n) : limit(n) {}

	bool validate(const std::string& s, char c) override
	{
		return s.size() < limit && isdigit(c);
	}

	bool is_complete(const std::string& s) override
	{
		return s.size() == limit;
	}
};

class Edit
{
	std::string data;
	IValidator* val = nullptr;		
public:
	void set_validator(IValidator* v) { val = v; }
	std::string get_data()
	{
		data.clear();
		while (1)
		{
			char c = _getch();
			if (c == 13 && (val == nullptr || val->is_complete(data))) break;
			if (val == nullptr || val->validate(data, c)) // 유효성 여부의 확인을 다른 객체에 위임
			{
				data.push_back(c);
				std::cout << c;
			}
		}
		std::cout << '\n';
		return data;
	}
};

int main()
{
	Edit e;
	LimitDigitValidator v(5);
	e.set_validator(&v); 
	while (1)
	{
		std::cout << e.get_data() << std::endl;
	}
}
```
# 3. Policy Base Design
* Design Pattern이 아니라 C++ idioms의 하나임.
* 변하는 것을 template로 교체 가능하게 하자.
    * 이렇게 하면 가상함수를 만들지 않아도 되고, 가상함수를 안쓰면 성능이 올라감
* https://github.com/chikison/dsdp/blob/main/DAY2/1_%EB%8B%A8%EC%9C%84%EC%A0%84%EB%9E%B54.cpp
```c++
template<typename T, typename Alloc = std::allocator<T> >
class vector
{
	T* buff = nullptr;
	int size;

//	MallocAllocator<T> ax; // 이렇게 하면 강한 결합이므로 교체 안됨

	Alloc ax; // 템플릿 인자로 전달된 타입 사용

public:
	vector(int sz ) : size(sz)
	{
		buff = ax.allocate(sz);
	}
	~vector()
	{
		ax.deallocate(buff, size);
	}
};

template<typename T> class MallocAllocator 
{
public:
	inline T* allocate(int sz)
	{
		return static_cast<T*>(malloc(sizeof(T) * sz));
	}
	inline void deallocate(T* p, int sz)
	{
		free(p);
	}
};

int main()
{
	vector<int, MallocAllocator<int>> v(4); 
}
```
# 5. Composite
* A는 B를 포함하지만, A 자신도 포함할 수 있어야 하는 경우 e.g. 폴더 & 파일, MenuItem & PopupItem
* A와 B의 공통의 기반 클래스 생성
* 재귀적 포함을 사용한 복합객체 만들기
* https://github.com/chikison/dsdp/blob/main/DAY2/3_Composite.cpp

# 6. Decorator
* 기능을 추가할 때 사용 e.g. file 암호화, 압축 등 기존 파일을 가지고 어떤 동작을 추가
* python에도 있지요!!@로 있음
* https://github.com/chikison/dsdp/blob/main/DAY2/4_Decorator4.cpp
* https://github.com/chikison/dsdp/blob/main/DAY2/4_Decorator8.cpp

# 7. Adapter
* 기존 클래스의 함수이름을 변경해서 시스템에 맞도록 바꿔주는 클래스
* 인터페이스의 불일치를 해결하는 패턴
* 기존에 구현되어 있던 2개의 클래스를 연결해주는 패턴. 즉, 기존에 있던 기능을 함수이름만 변경해서 사용하는 패턴
* 클래스 어댑터와 객체 어댑터가 있다. https://github.com/chikison/dsdp/blob/main/DAY2/5_Adapter2.cpp

# 8. Proxy
* 대행자
* 기존 요소를 대신할 요소를 만드는 것
* 다른 객체에 접근하기 위해 중간 대리 역할을 하는 객체를 둔다.

# 9. Facade