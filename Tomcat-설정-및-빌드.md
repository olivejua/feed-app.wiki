

1. intellij에 프로젝트를 실행하고, 빌드가 잘되는지 확인한다.
    빌드가 안되어 있다면 `Project Structure`에 SDK 설정이 잘 되어 있는지 확인한다.
2. 상단에 `Run` -> `Edit Configurations...` 를 선택한다.
3. 좌측에 `+` 버튼을 클릭하여 `Tomcat Server` -> `Local`을 선택한다.

<img src = "https://github.com/olivejua/feed-app/blob/master/docs/images/setting-tomcat1.png">


4. `Application Server`에 tomcat 경로를 선택하고 `Name`에 서버 이름도 지정해준다.

<img src = "https://github.com/olivejua/feed-app/blob/master/docs/images/setting-tomcat2.png">

5. 우측 하단에 `Fix` 버튼을 클릭하여 첫번째를 선택한다.

<img src = "https://github.com/olivejua/feed-app/blob/master/docs/images/setting-tomcat3.png">
 
6. `Application Server`에 경로를 `/`로 변경해준다.

<img src = "https://github.com/olivejua/feed-app/blob/master/docs/images/setting-tomcat4.png">

7. `OK` 버튼을 누르고 tomcat 실행을 한다.