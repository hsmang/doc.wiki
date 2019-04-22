
인터넷이 안되는 환경에서 설치하기( 이지만.. 우선 인터넷 연결이 되는 linux가 필요합니다. )

​

설치방법

1. 인터넷이 연결된 Linux ( 동일한 환경 ) 에서 MariaDB 설치에 필요한 모든 rpm 다운받기

2. 모든 rpm을 USB 등 이동식 디스크에 옮긴 후 인터넷이 안되는 서버로 파일 복사

3. MariaDB 설치전 사전에 필요한 rpm을 순서대로 설치

4. MariaDB 환경설정

​

​

​

설치방법 단계 - 1 ( 인터넷이 연결된 Linux ( 동일한 환경 ) 에서 MariaDB 설치에 필요한 모든 rpm 다운받기 )​

1. 동일한 환경의 Linux에 ( 저는 CentOS7 - 64bit ) 를 설치 합니다.

2. MariaDB 설치에 필요한 rpm 다운로드

 -  CentOS7이기 때문에 yum 을 통한 MariaDB 다운로드를 진행.

 -  yum repo에 MariaDB 패키지 저장소 설정 추가 ( 이 부분을 안해주면 mariaDB 버전이 5.5가 잡힙니다.. 이 글 작성시점)

 






vi /etc/yum.repos.d/MariaDB.repo 

[mariadb] 
name = MariaDB 
baseurl = http://yum.mariadb.org/10.3/centos7-amd64 
gpgkey = https://yum.mariadb.org/RPM-GPG-KEY-MariaDB 
gpgcheck = 1

  



 - MariaDB 설치에 필요한 rpm 목록 확인 

   * 여기서 MariaDB의 버전을 꼭 확인하길 바랍니다.






yum install MariaDB-client MariaDB-server

===================================================================================================================================================================== 
Package                                       Arch         Version                  Repository               Size 
===================================================================================================================================================================== 
Installing: 
 MariaDB-client                              x86_64       10.3.12-1.el7.centos       mariadb                  53 M          
 MariaDB-compat                              x86_64       10.3.12-1.el7.centos       mariadb                  2.8 M 
     replacing mariadb-libs.x86_64 1:5.5.56-2.el7 
 MariaDB-server                              x86_64       10.3.12-1.el7.centos       mariadb                  123 M 
Installing for dependencies: 
 MariaDB-common                              x86_64       10.3.12-1.el7.centos       mariadb                  166 k 
 boost-program-options                       x86_64       1.53.0-27.el7              base                     156 k 
 galera                                      x86_64       25.3.25-1.rhel7.el7.centos mariadb                  8.1 M 
 lsof                                        x86_64       4.87-6.el7                 base                     331 k 
 perl                                        x86_64       4:5.16.3-294.el7_6         updates                  8.0 M 
 perl-Carp                                   noarch       1.26-244.el7               base                     19 k 
 perl-Compress-Raw-Bzip2                     x86_64       2.061-3.el7                base                     32 k 
 perl-Compress-Raw-Zlib                      x86_64       1:2.061-4.el7              base                     57 k 
 perl-DBI                                    x86_64       1.627-4.el7                base                     802 k 
 perl-Data-Dumper                            x86_64       2.145-3.el7                base                     47 k 
 perl-Encode                                 x86_64       2.51-7.el7                 base                     1.5 M 
 perl-Exporter                               noarch       5.68-3.el7                 base                     28 k 
 perl-File-Path                              noarch       2.09-2.el7                 base                     26 k 
 perl-File-Temp                              noarch       0.23.01-3.el7              base                     56 k 
 perl-Filter                                 x86_64       1.49-3.el7                 base                     76 k 
 perl-Getopt-Long                            noarch       2.40-3.el7                 base                     56 k 
 perl-HTTP-Tiny                              noarch       0.033-3.el7                base                     38 k 
 perl-IO-Compress                            noarch       2.061-2.el7                base                     260 k 
 perl-Net-Daemon                             noarch       0.48-5.el7                 base                     51 k 
 perl-PathTools                              x86_64       3.40-5.el7                 base                     82 k 
 perl-PlRPC                                  noarch       0.2020-14.el7              base                     36 k 
 perl-Pod-Escapes                            noarch       1:1.04-294.el7_6           updates                  51 k 
 perl-Pod-Perldoc                            noarch       3.20-4.el7                 base                     87 k 
 perl-Pod-Simple                             noarch       1:3.28-4.el7               base                     216 k 
 perl-Pod-Usage                              noarch       1.63-3.el7                 base                     27 k 
 perl-Scalar-List-Utils                      x86_64       1.27-248.el7               base                     36 k 
 perl-Socket                                 x86_64       2.010-4.el7                base                     49 k 
 perl-Storable                               x86_64       2.45-3.el7                 base                     77 k \
...

  



위처럼 MariaDB 설치에 필요한 rpm 목록들을 확인

​

 - MariaDB 설치에 필요한 rpm 다운로드

  






yum install --downloadonly --downloaddir=/home/simms MariaDB-client MariaDB-server
  



설치방법 단계 - 2 (  모든 rpm을 USB 등 이동식 디스크에 옮긴 후 인터넷이 안되는 서버로 파일 복사 )

​

1. USB 인식 전 파일시스템 확인






fdisk -l


Disk /dev/sda: 8589 MB, 8589934592 bytes, 16777216 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x00071b80

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *        2048     1026047      512000   83  Linux
/dev/sda2         1026048    16777215     7875584   8e  Linux LVM

Disk /dev/mapper/centos-root: 7159 MB, 7159676928 bytes, 13983744 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/centos-swap: 859 MB, 859832320 bytes, 1679360 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


  



2. USB 인식 후 파일시스템 확인

​






fdisk -l


Disk /dev/sda: 8589 MB, 8589934592 bytes, 16777216 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x00071b80

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *        2048     1026047      512000   83  Linux
/dev/sda2         1026048    16777215     7875584   8e  Linux LVM

Disk /dev/mapper/centos-root: 7159 MB, 7159676928 bytes, 13983744 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/centos-swap: 859 MB, 859832320 bytes, 1679360 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/sdb: 15.7 GB, 15669919744 bytes, 30605312 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x00000000

   Device Boot      Start         End      Blocks   Id  System
/dev/sdb1              32    30605311    15302640    c  W95 FAT32 (LBA)

  



 * fdisk -l로 확인 결과 /dev/sdb1 이 새로 생겼는데, 이게 USB 파일시스템

​

3. USB mount 하기

 - USB를 mount 할 디렉토리 생성

   






mkdir /usb
  



 - USB mount 

   






mount /dev/sdb1 /usb
  



4. /usb 폴더 확인

 






cd /usb
ls -al
  



5. USB 사용 후 분리시

 






umount /dev/sdb1

umount: /usb : target is busy. 라는 error가 뜰경우엔 현재 누군가 usb 폴더를 사용중

  



​

​

설치방법 단계 - 3. MariaDB 설치전 사전에 필요한 rpm을 순서대로 설치

​

1. 필수 패키지 수동 설치 

 






rpm -Uvh boost-program-options-1.53.0-27.el7.x86_64.rpm 
rpm -Uvh lsof-4.87-6.el7.x86_64.rpm 
rpm -Uvh rsync-3.1.2-4.el7.x86_64.rpm 
rpm -Uvh perl*
rpm -Uvh open*


  



2. MariaDB 수동 설치

 






rpm -Uvh galera-25.3.25-1.rhel7.el7.centos.x86_64.rpm 
rpm -Uvh MariaDB*
  



​

설치방법 단계 - 4. MariaDB 환경설정

​

1. server.cnf 수정






vi /etc/my.cnf.d/server.cnf

[server]
port=3306  포트번호

[mysqld]
character-set-server = utf8 캐릭터셋 설정

  



2. my.cnf 수정 






vi /etc/my.cnf

[client]
port=3306 포트번호
  



3. 기타 보안을 위한 조치






chown -R mysql:mysql /etc/my.cnf*
chmod 600 /etc/my.cnf
chmod 700 /etc/my.cnf.d
  



4. MariaDB 시작






systemctel start mariadb
  



5. root 계정 비밀번호 설정






/usr/bin/mysqladmin -u root password 'new-password'
  



6. mysql_secure_installation 스크립트 실행






/usr/bin/mysql_secure_installion

실행 후, 체크하는 옵션은.. 구글 참고 :D
  



7. 보안 권고에 따른 불필요한 계정 삭제 ( * 이 부분은 확인 후 실행 )






DELETE FROM mysql.user WHERE User ='';

DELETE FROM mysql.user WHERE Host <> 'localhost';
  



​


