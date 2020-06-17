## CentOS 8에서의 설치

### 주의: 이 문서는 작성중이며 아직 잘 작동하지 않습니다! 

OpenCue 서버를 돌리기 위해서는 최소 6GB의 램이 필요하니 참고해주세요.

현재 유저는 root라고 가정합니다. 여기서는 docker를 **이용하지 않은 직접 설치**를 다룹니다.

### Cuebot

```
dnf install -y postgresql-server postgresql-contrib
postgresql-setup --initdb
systemctl start postgresql
systemctl enable postgresql
su -l -c 'createuser -s cuebot' postgres
createdb cuedb
createuser cuebot --pwprompt
psql -c "ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO cuebot" cuedb
wget https://github.com/AcademySoftwareFoundation/OpenCue/releases/download/0.4.14/schema-0.4.14.sql
psql -f schema-0.4.14.sql cuedb
wget https://github.com/AcademySoftwareFoundation/OpenCue/releases/download/0.4.14/demo_data-0.4.14.sql
psql -f demo_data-0.4.14.sql cuedb
```