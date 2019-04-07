[back to installation](https://github.com/kwantu/platformconfiguration/wiki/Installation)

# Installation of letsEncrypt.
Note that this could be done using certbot, or the scripts provided below.

[See the Certbot documentation here](https://certbot.eff.org/lets-encrypt/centosrhel7-nginx)


## Steps to implement the certificate.

1. Create the directory in nginx that will host the ssl details
```bash
sudo mkdir /etc/nginx/ssl/
sudo chmod 2750 /etc/nginx/ssl/
```


- name: clone letsencrypt.sh repo
  git: repo=https://github.com/lukas2511/letsencrypt.sh.git
       dest=/root/work/letsencrypt.sh
       update=no
  when: ssl_crt is defined
  tags:
  - letsencrypt_repo
  - letsencrypt
  - nginx-ssl

- name: install letsencrypt.sh script
  shell: cp /root/work/letsencrypt.sh/dehydrated /usr/local/bin/letsencrypt.sh && chown root:root /usr/local/bin/letsencrypt.sh && chmod 0750 /usr/local/bin/letsencrypt.sh
         creates=/usr/local/bin/letsencrypt.sh
  when: ssl_crt is defined
  tags:
  - letsencrypt_install
  - letsencrypt
  - nginx-ssl

- name: install letsencrypt.sh update script
  template: src=${inventory_dir}/roles/apache2/templates/update_letsencrypt.sh.j2 dest=/usr/local/bin/update_letsencrypt.sh
            owner=root group=root mode=0750
  when: ssl_crt is defined
  tags:
  - letsencrypt_update
  - letsencrypt
  - nginx-ssl

- name: install letsencrypt.sh config
  template: src=${inventory_dir}/roles/apache2/templates/letsencrypt_config.sh.j2 dest=${a2_conf}/ssl/letsencrypt_config.sh
            owner=root group=root mode=0640
  when: ssl_crt is defined
  tags:
  - letsencrypt_conf
  - letsencrypt
  - nginx-ssl

- name: install letsencryptaintermediate CA cert
  template: src=${inventory_dir}/roles/apache2/templates/lets-encrypt-x3-cross-signed.pem dest=${a2_conf}/ssl/lets-encrypt-x3-cross-signed.pem
            owner=root group=root mode=0640
  when: ssl_crt is defined
  tags:
  - letsencrypt_ca_cert
  - letsencrypt
  - nginx-ssl

- name: create '/var/www/letsencrypt' dir
  file: dest=/var/www/letsencrypt state=directory owner=root group=root mode=0755
  when: ssl_crt is defined
  tags:
  - letsencrypt_dir
  - letsencrypt
  - nginx-ssl

- name: install letsencrypt.sh apache config
  template: src=letsencrypt_apache.conf.j2 dest=${a2_conf}/conf.d/letsencrypt.conf
            owner=root group=root mode=0644
  #when: False # no more hosts with apache < 2.4
  when: False # ssl_crt is defined
  tags:
  - letsencrypt_apache_conf
  - letsencrypt
  - nginx-ssl
  - would_reload
  notify: reload apache2

- name: install letsencrypt.sh apache config for ubuntu trusty (apache 2.4, new config)
  template: src=letsencrypt_apache.conf.8.j2 dest=${a2_conf}/conf-available/letsencrypt.conf
            owner=root group=root mode=0644
  #when: False # no more hosts with apache >= 2.4
  when: False # ssl_crt is defined # no more apache, now nginx
  tags:
  - letsencrypt_apache_conf
  - letsencrypt
  - apache2-ssl

- name: enable live apache2 'letsencrypt' config for ubuntu trusty (apache 2.4, new config)
  file: src=${a2_conf}/conf-available/letsencrypt.conf
        dest=${a2_conf}/conf-enabled/letsencrypt.conf
        state=link owner=root group=root
  when: False # no more hosts with apache >= 2.4
  #when: ssl_crt is defined
  tags:
  - letsencrypt_apache_conf
  - letsencrypt
  - apache2-ssl
  - would_reload
  notify: reload apache2

- name: check for 'secrets_dir' var, fail if not found
  fail: msg="WARNING! re-run with '--extra-vars secrets_dir=/path/to/ansible_secrets' arg..."
  when_unset: ${secrets_dir}
  tags:
  - apache2-ssl
  - apache2

- name: install ssl certs keys etc
  copy: src={{ item }} dest=${a2_conf}/ssl/
        owner=root group=root mode=0640
  with_fileglob: ${secrets_dir}/files/ssl/{{ inventory_hostname }}/*
  when: ssl_crt is defined
  tags:
  - apache2-ssl
  - apache2

# this is separate because the ssl_crt varname is not ssl_crt1
- include: ${inventory_dir}/roles/apache2/tasks/ssl.yml

# NOTE! unhash the below when a host has multiple SSL certs...
## NOTE! this is not using a dynamic var because there is no way to get it parsed...
## we are lucky enough to pass vars to the include, hopefully this will be possible with newer ansible
#- include: ssl.yml ssl_crt={{ ssl_crt${item} }} csr_script={{ csr_script${item} }}
#  with_sequence: start=2 end=4