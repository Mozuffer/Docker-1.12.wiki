Welcome to the Docker-1.12 wiki! <br/>
yum -y update <br/>
yum -y install yum-utils <br/>
yum-config-manager --add-repo https://yum.dockerproject.org/repo/main/centos/7 <br/>
yum -y update <br/>
yum search --showduplicates docker-engine<br/>
yum -y --nogpgcheck install docker-engine-1.12.6-1.el7.centos.x86_64 <br/>
service docker start <br/>