Microserver 는 소스변경관리에 git 을 사용합니다.
로컬에서는 git을 사용하고, 원격리파지토리는 git허브나 AWS CodeCommit 등을 사용할 수 있습니다.   

로컬개발시 개발자는 이클립스IDE 에 포함되어 있는 git 플러그인으로 리파지토리를 관리하거나,   
다른 유용한 git UI툴을 사용하여 리파지토리를 관리할 수 있습니다.   
개발자에 익숙한 방법으로 git환경을 설정할 수 있는데, 
이번 가이드에서는 가장 기본이 되는 git 커맨드로 관리하는 방법을 살펴봅니다.


먼저 이클립스에서 git repository 탐색기를 추가합니다. 
(이클립스메뉴 > Window > Show View > Other).    
<img width="500" alt="이클립스 ShowView 오픈" src="https://github.com/Team-Qry/.github/assets/8400461/807aadf3-aab3-41a4-bfe7-e3fee2d57f9e">    

Git Repositories 선택 후 Open 버튼 을 클릭.  
<img width="500" alt="git Repositories선택창" src="https://github.com/Team-Qry/.github/assets/8400461/87dc485a-17c6-4079-bba5-bcc11a5a3113">    

이클립스에 다음과 같이 추가되었다.    
<img width="500" alt="git repositores창" src="https://github.com/Team-Qry/.github/assets/8400461/5e54b811-6526-4a37-9bcc-ff02991bd288">



# 브랜치 전략

