# Shortcuts for the Ansible playbook. Run from this directory.
#   make status    # read-only health check of every service
PLAYBOOK ?= ansible-playbook site.yml
ARGS ?=

.PHONY: help collections status deploy backup update firewall check

help:
	@printf '%s\n' \
		'Targets (run from ansible/):' \
		'  make collections  Install required Ansible collections' \
		'  make status       Read-only health check of all services' \
		'  make deploy       git pull on the server + compose up, then status' \
		'  make backup       Back up config and copy the archive to ansible/backups/' \
		'  make update       Backup, pull newer images, recreate, then status' \
		'  make firewall     Ensure the ufw allow rules' \
		'  make check        Dry run of the default play (--check --diff)' \
		'' \
		'Extra ansible-playbook flags: make status ARGS="-v"'

collections:
	ansible-galaxy collection install -r requirements.yml

status:
	$(PLAYBOOK) --tags status $(ARGS)

deploy:
	$(PLAYBOOK) --tags deploy $(ARGS)

backup:
	$(PLAYBOOK) --tags backup $(ARGS)

update:
	$(PLAYBOOK) --tags update $(ARGS)

firewall:
	$(PLAYBOOK) --tags firewall $(ARGS)

check:
	$(PLAYBOOK) --check --diff $(ARGS)
