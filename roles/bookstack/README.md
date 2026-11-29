---
kind: application
---

# BookStack role

Deploy the BookStack container ([linuxserver/bookstack](https://docs.linuxserver.io/images/docker-bookstack/)).
The database is a separate MariaDB container (role `mariadb`) on the same docker network.

## Usage

Configure the role.

```yml
# https://github.com/linuxserver/docker-bookstack/releases
bookstack_image: lscr.io/linuxserver/bookstack:v26.09.3-ls301
bookstack_hostname: book01
bookstack_description: Wiki # default: BookStack
bookstack_data_dir: /usr/share/book01 # default: "/usr/share/{{ bookstack_hostname }}", mounted as /config
bookstack_pull: true # default: true
bookstack_app_url: "https://wiki.example.com"
bookstack_app_key: # default: "{{ vault_bookstack_app_key }}", format base64:<32 random bytes, base64>
bookstack_db_hostname: mariadb01
bookstack_db_port: "3306" # default
bookstack_db_user: bookstack
bookstack_db_password: "{{ vault_mariadb_password }}"
bookstack_db_name: bookstack
bookstack_mail_driver: smtp
bookstack_mail_hostname: mail.example.com
bookstack_mail_port: "465"
bookstack_mail_from: noreply@example.com
bookstack_mail_from_name: Wiki # default: bookstack_description
bookstack_mail_username: bot@example.com
bookstack_mail_password: "{{ vault_bookstack_mail_password }}"
# "tls" = implicit TLS (port 465); "null" = STARTTLS if offered (port 587)
bookstack_mail_encryption: tls
```

Generate the app key:

```sh
echo "base64:$(openssl rand -base64 32)"
```

And include it in your playbook, see `playbooks/bookstack.yml`.

## Notes

- Default login of a new install: `admin@admin.com` / `password` - change it right away.
- PHP runs inside the image (Alpine). Check it with `playbooks/php_patching/check.yml`.
