MVExtractor++ 에서는 [eztrans-server](https://github.com/nanikit/eztrans-server)을 기반으로 eztrans 번역을 합니다.

만약 eztrans 번역이 되지 않을 시 다음과 같은 방법을 시도해 보세요.

1. dotnet 설치 확인
 - eztrans-server는 [32비트용 .NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.1-windows-x86-installer)을 사용합니다.
설치되어 있는 지 확인해 주세요
2. 보안 프로그램 확인
 - eztrans-server는 번역 서버를 엽니다. 기본 설치되어 있는 윈도우 디펜더 등을 포함하여 보안 프로그램은 서버를 열는 것을 검사하기 때문에, 허용해 주지 않으면 작동하지 않을 수도 있습니다.
3. 이지트랜즈 / Ehnd 확인
 - eztrans-server에서 Eztrans를 감지하지 못했을 수도 있습니다. 한번 eztrans-server를 [직접 다운로드](https://github.com/nanikit/eztrans-server/releases/download/v220202/EztransServer.Gui.exe)해서 테스트 해보세요.