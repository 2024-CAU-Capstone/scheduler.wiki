프로세스 상태 저장을 위한 전용 클래스
## Constructor
### ProcessInfo(System.Diagnostics.Process p)
가장 일반적을 쓸 생성자 GetWindowedProcess에서 취득한 Process 오브젝트를 알맞게 가공한다.
### ProcessInfo(string path)
EXPLORER.EXE인 프로세스는 경로도 있기 때문에 이를 위해 사용하는 생성자. 경로 이외의 string를 사용하는 것은 UB이다.