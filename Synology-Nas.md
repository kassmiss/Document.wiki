# Synology Nas
시놀로지 나스의 사용법 정리

## Docker
### 톰캣 초기 설정 : 톰캣 매니저 확성화
1. SSH 톰캣 접속
2. Root 권한 획득 : > sudo - i
3. 컨테이너 접속 : > docker exec -t -i 컨테이너명 /bin/bash
4. /usr/local/tomcat/conf/tomcat-users.xml 수정
```cs
<role rolename="admin-gui"/>    
<role rolename="manager-gui"/>    
<role rolename="manager-script"/>  
<role rolename="manager-status"/>
<user username="tomcat-ad" password="passwd" roles="admin-gui,manager-gui,manager-script,manager-status"/>
```
5. /usr/local/tomcat/conf/Catalina/localhost/manager.xml 수정
```cs
<Context privileged="true" antiResourceLocking="false" docBase="${catalina.home}/webapps/manager"> 
    <Valve className="org.apache.catalina.valves.RemoteAddrValve" allow="^.*$" /> 
</Context>
```