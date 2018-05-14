### Check 함수
* Message System에서 윈도우가 바뀔때, enter, esc, back space키가 아닌 유효한(input 버퍼에 저장되는) 입력이 들어왔을 때 실행 됨.
* 처음 윈도우가 바뀌면 Application의 맴버변수 count가 -1로 초기화 되니 그걸로 처음 윈도우를 초기화 할 것.
```C
int _Application_윈도우명_Check(Application * _this)
{
    
    return 0;
}
```
* 예제
```C
int _Application_InitWindow_Check(Application * _this)
{
    if (_this->count == -1)
    {
        _this->count = 0;
        _this->ioSystem->size = 1;
    }
    return 0;
}
```
### Update함수
* Message System에서 enter키 입력 되었을 때 실행 됨.

```C
int _Application_운도우명_Update(Application* _this)
{

    return 0;
}
```
* 예제
```C
int _Application_InitWindow_Update(Application* _this)
{
    _this->messageSystem->AddMessage(_this->messageSystem, (Message) { MESSAGE_CHANGE, _this->ioSystem->input[0] });
    return 0;
}
```