열려있는 EXPLORER.EXE 윈도우의 현재 경로를 추출
## public 메소드
### OpenPaths
```
public static List<string> OpenPaths()
```
열려있는 EXPLORER.EXE 윈도우의 현재 경로를 **모두** 반환, **반드시** 이를 enumerate하여 ProcessInfo 오브젝트로 만들어야 보존이 완료된다.
## 용례
```
List<string> paths = ExplorerPathExtract.OpenPaths();
List<ProcessInfo> processList = new List<ProcessInfo>();
foreach (string path in paths)
{
    processList.add(new ProcessInfo(path));
}
```