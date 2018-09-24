Welcome to the Docker-1.12 wiki!

yum -y update \n
yum -y install yum-utils \n
yum-config-manager --add-repo https://yum.dockerproject.org/repo/main/centos/7 \n
yum -y update \n
yum search --showduplicates docker-engine \n
yum -y --nogpgcheck install docker-engine-1.12.6-1.el7.centos.x86_64 \n
service docker start \n