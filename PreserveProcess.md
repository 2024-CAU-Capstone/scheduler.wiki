프로세스를 보존 및 불러오는 기능을 수행

**TODO: 현재 애플리케이션이 열려 있어야만 작동 Serialize로 종료 후 작동도 구현할 것**

## public 메소드
### GetWindowedProcesses
```
public static List<ProcessInfo> GetWindowedProcesses()
```
현 순간 창이 있는 프로세스들을 enumerate하여 ProcessInfo 리스트를 반환.
### RetrieveProcessNames
```
public static List<String> RetrieveProcessNames()
```
현 순간의 프로세스 이름들을 반환. FreezeProcesses와 같은 스코프에서 이용할 것을 추천.
### FreezeProcesses
```
public static void FreezeProcesses() : __DEPRECATED__
```
현 순간의 프로세스들을 호출한 파일명을 보존. RecallProcesses 호출전에 항상 먼저 호출 할 것.
### RecallProcesses
```
public static void RecallProcesses() : __DEPRECATED, MAY REPURPOSE__
```
FreezeProcesses가 보존 해 두었던 프로세스를 다시 호출.
### 통합 용례
```
List<String> names = RetrieveProcessNames();
FreezeProcesses();
foreach (String name in names)
{
    ...
}
...
RecallProcesses();
```