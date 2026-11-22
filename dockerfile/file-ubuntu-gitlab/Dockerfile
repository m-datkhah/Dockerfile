FROM ubuntu:latest
MAINTAINER mohammad Dadkhah <m.datkhah@gmail.com>

ENV DEBIAN-FRONTEND=noninteractive
ENV EXTERNAL_URL=http://localhost:8080




RUN apt update 
RUN apt upgrade -y  
RUN  apt install -y openssh-server ca-certificates  curl gnupg apt-transport-https tzdata 
RUN curl -fsSL https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh -o script.deb.sh | bash 
RUN apt update
RUN apt install -y --no-install-recommends gitlab-ce
RUN apt clean 
RUN rm -rf /var/lib/apt/lists/* 


COPY sshd-hardening.conf /etc/ssh/sshd_config.d/00-enable-root-password.conf




EXPOSE 80 443 22

CMD ["/bin/bash", "-c", "gitlab-ctl reconfigure && gitlab-ctl start && tail -f /dev/null"]
