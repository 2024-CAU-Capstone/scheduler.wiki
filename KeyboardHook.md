키보드 단축키를 구현
## public 메소드/멤버 변수
### RegisterHotKey
`RegisterHotKey(HOT_KEY_MODIFIERS modifier, uint Key)`
user32.dll에 존재하는 RegisterHotKey 함수의 Wrapper. user32.dll의 HOT_KEY_MODIFIERS enum으로 특수키를, uint로 일반 키의 아스키 코드를 활용. WinForms의 Keys 클래스를 uint로 캐스팅해서 사용할 것을 추천.
#### HOT_KEY_MODIFIERS
```
public enum HOT_KEY_MODIFIERS : uint
{
	MOD_ALT = 0x00000001,
	MOD_CONTROL = 0x00000002,
	MOD_NOREPEAT = 0x00004000,
	MOD_SHIFT = 0x00000004,
	MOD_WIN = 0x00000008,
}
```
#### 용례
`hook.RegisterHotKey(HOT_KEY_MODIFIERS.MOD_CONTROL | HOT_KEY_MODIFIERS.MOD_ALT, (uint)Keys.F11);`
### KeyPressed
단축키 감지 후에 실행할 callback 함수를 지정하는 장소.
#### 용례
`hook.KeyPressed += new EventHandler<KeyPressedEventArgs>(hook_KeyPressed);`


**용례 모두 hook을 이름으로 가진 KeyboardHook 오브젝트가 있다는 가정하에서 서술하였다.**