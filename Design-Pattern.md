# 1. 변하지 않는 코드에서 변하는 것 분리
## 1. Template method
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

## 2. Strategy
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
## 3. Policy Base Design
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
# 2. 재귀적 포함을 많이 사용한다. (Composite, Decorator)
## 4. Composite
* A는 B를 포함하지만, A 자신도 포함할 수 있어야 하는 경우 e.g. 폴더 & 파일, MenuItem & PopupItem
* A와 B의 공통의 기반 클래스 생성
* 재귀적 포함을 사용한 복합객체 만들기
* https://github.com/chikison/dsdp/blob/main/DAY2/3_Composite.cpp

## 5. Decorator
* 기능을 추가할 때 사용 e.g. file 암호화, 압축 등 기존 파일을 가지고 어떤 동작을 추가
* python에도 있지요!!@로 있음
* https://github.com/chikison/dsdp/blob/main/DAY2/4_Decorator4.cpp
* https://github.com/chikison/dsdp/blob/main/DAY2/4_Decorator8.cpp
# 3. 어떤 문제를 해결하기 위해 중간층(간접층)을 도입한다. (Adapter, Proxy, Facade, Bridge)
## 6. Adapter
* 기존 클래스의 함수이름을 변경해서 시스템에 맞도록 바꿔주는 클래스
* 인터페이스의 불일치를 해결하는 패턴
* 기존에 구현되어 있던 2개의 클래스를 연결해주는 패턴. 즉, 기존에 있던 기능을 함수이름만 변경해서 사용하는 패턴
* 클래스 어댑터와 객체 어댑터가 있다. https://github.com/chikison/dsdp/blob/main/DAY2/5_Adapter2.cpp

## 7. Proxy
* 대행자
* 기존 요소를 대신할 요소를 만드는 것
* 다른 객체에 접근하기 위해 중간 대리 역할을 하는 객체를 둔다.
* e.g. Server -> Client 통신 간에 중간에 Proxy를 두어서 Client 개발자가 Server를 몰라도 구현할 수 있도록 Proxy를 만든다.

## 8. Facade
* 복잡한 과정을 한번에 할수 있는 사용하기 쉽게 하기 위한 중간층을 만든다.
* 여러 class를 하나의 class를 묶어 사용한다.
* 하위 클래스의 복잡함을 단순화 하는 상위 클래스를 제공하는 패턴
* https://github.com/chikison/dsdp/blob/main/DAY3/3_facade3.cpp
```c++
// TCP Server 를 만들려면
// => 라이브러리내의  몇개의 클래스를 사용해서
// => 몇가지의 전형적인 절차를 거쳐야 합니다

// => 이런 절차도 한가지의 책임으로 볼수 있습니다.
// => 이책임을 담당하는 클래스를 제공합니다.
class TCPServer
{
	NetworkInit init;
//	Socket sock(SOCK_STREAM); // 멤버 데이타 안에서 생성자 인자를 전달할때는 () 하지말고
	Socket sock{ SOCK_STREAM };// {} 로 만 가능합니다.
public:
	void Start(const char* ip, short port)
	{
		IPAddress addr(ip, port);
		sock.Bind(&addr);
		sock.Listen();
		sock.Accept();
	}
};

int main()
{
	// 이제 최종 사용자는 아래 처럼 사용하면 됩니다
	TCPServer server;
	server.Start("127.0.0.1", 4000);
}
```
## 9. Bridge
* 구현층과 추상층을 따로 분리하여 각각을 독립적으로 변형 할 수 있게 한다.
* 추상층을 user가 사용
* 코드 은닉 가능
* 아래 예제에서 "MP3"라는 Bridge를 만든 것임
* https://github.com/chikison/dsdp/blob/main/DAY3/4_Bridge2.cpp

## 10. Command
* 어떤 일을 할 때, 그 일을 하는 객체를 만들라는 것
* 주어진 일, 취소하는 방법, 취소할 때 필요한 데이터 보관, 명령을 차례대로 보관 등
* 어떤 명령을 할 경우 그 명령에 대한 class를 만들어라
* https://github.com/chikison/dsdp/blob/main/DAY3/5_command5.cpp

## 11. Singletone
* 오직 한개의 객체만 존재하고 프로그램 어디서도 동일한 방법으로 접근가능하게 한다.
* 전역변수라는 말
* 싱글톤 패턴에 대한 비판이 많지만 필요할 경우 사용하면 됨
* https://github.com/chikison/dsdp/blob/main/DAY3/6_%EC%8B%B1%EA%B8%80%ED%86%A47.cpp

## 12. Flyweight
* 속성이 동일한 객체는 공유할 수 있게 하자

## Factory
* 객체를 선택하는 방법을 제공
* 새로운 클래스를 만들때 static 변수(singleton)에 해당 class를 등록해 놓음
* static 변수(singleton)를 호출해서 상황에 맞게(id에 맞게) class 호출
* Design Pattern에는 들어있지 않음

## 13. Abstract Factory
* 인터페이스로 팩토리를 만들자.
* https://github.com/chikison/dsdp/blob/main/DAY4/3_abstract_factory2.cpp

## 14. Factory Method
* 객체를 만들기 위한 인터페이스를 제공하고 사용하지만 어떤 종류인지는 파생클래스가 결정
* https://github.com/chikison/dsdp/blob/main/DAY4/4_factory_method3.cpp

## 15. Observer
* 객체 사이의 1:N 의 종속성을 정의하고 한 객체의 상태가 변하면 종속된 다른 객체에 통보가 가고 자동으로 수정이 일어나게 한다.
* e.g. 엑셀의 table에 여러개의 chart가 연동되어 있을 때. table(1) 하나에 여러 개(N)가 종속되어 있다.
* https://github.com/chikison/dsdp/blob/main/DAY4/5_observer3.cpp

## 16. Iterator
* 복합 객체 요소들의 내부 표현 방식을 공개하지 않고도 순차적으로 접근할 수 있는 방법을 제공한다.
* 복합객체의 모든 요소를 동일한 방식으로 열거(순차적 접근)

## 17. Visitor
* 복합객체의 모든 요소를 동일한 방식으로 연산수행
* 객체에 접근해서 필요한 동작 수행

## 18. Memento
* 복구가 필요할 때 해당 내용을 저장해놓았다가 나중에 복구 가능하게 한다.
* Undo 를 할때 사용할수 있는 패턴
    * Memento : 상태 저장 방식의 undo, 메모리 사용량 커질수 있다.
    * Command : 동작의 취소에 의한 undo, 사용자가 어떻게 undo 할지를 코드로 작성

## 19. Chain Of Responsibility(책임의 전가)
* 발생된 문제(이벤트)를 고리에 따라 옆으로 전달
* 해결하면 중단될수도 있고, 해결되도 계속 옆으로 보낼 수 있다. 
* 다음 것을 계속 호출하면서 어떤 동작 수행
* https://github.com/chikison/dsdp/blob/main/DAY5/4_GUI6.cpp

## 20. State
* 객체의 "상태"에 따라 모든(거의 대부분의) 동작이 변경
* e.g. 게임 아이템 먹었을 때 캐릭터가 변경될 때 
* https://github.com/chikison/dsdp/blob/main/DAY5/5_State3.cpp

## 21. Builder
* 축구게임에서 국가별 옷, 유니폼 등이 다르다. 이런 경우 나라별 class를 만들고 멤버함수를 다르게 구현
* https://github.com/chikison/dsdp/blob/main/DAY5/6_Builder2.cpp

## 강사님 정리 내용
* 결국 위 코드는 변하는 것을 다른 클래스로 만들어서 인터페이스 기반으로 교체하는 코드 입니다.
* 아래 3개의 패턴은 class Diagram 이 동일 합니다.
* strategy(전략패턴) : 객체가 사용하는 "알고리즘" 을 교체 하는것
    * ex) 바둑게임에서 "다음수 예측" 하는 방법. 객체의 동작 전체가 변경되는 것은 아니다.
* state : 객체의 "상태"에 따라 모든(거의 대부분의) 동작이 변경.
    * ex) 자판기는 "동전 투입 유무" 에 따라 모든 동작이 변경됩니다. "NoCoin", "HasCoin" 으로 2개의 동작 클래스를 만들어서 "동전 투입시 상태를 교체"
* builder : 복잡한 객체를 만들때 만드는 방법은 동일하게 하고 각 공정의 결과를 다르게 할때.

## 22. Mediator(중재자 패턴)
* 자신이 변경되었을 때 중재자에게도 알림
* 중재자는 모든 협력자를 알고 있어야 함
* https://github.com/chikison/dsdp/blob/main/DAY5/7_Mediator3.cpp

# SOLID
* https://github.com/chikison/dsdp/blob/main/DAY5/SOLID.cpp
* SRP : Single Responsibility Principle
    * 하나의 클래스는 하나의 책임(기능)만!!
* OCP : Open Close Principle            
    * 기능확장에 열려 있고, 코드 수정에는 닫혀 있어야!!
* LSP : Liskov Substitution Principle 
    * 기반 클래스가 필요한 곳은 파생 클래스로 치환할수 있어야 한다.
* ISP : Interface Segregation Principle
    * 인터페이스의 격리(분리)의 원칙
    * 각 클라이언트가 필요로 하는 인터페이스들을 분리함으로써, 클라이언트가 사용하지 않는 인터페이스에 변경이 발생하더라도 영향을 받지 않도록 만들어야 하는 것이 핵심이다.
* DIP : Dependency Inversion Principle    
    * 의존 관계 역전의 법칙 
    * 상위 모듈은 하위 모듈의 세부 구현에 의존하면 안된다.
    * 상위 모듈은 하위 모듈의 추상에 의존해야 한다.
    * 세부 사항에 의존하지 말고, 추상에 의존하라는 것