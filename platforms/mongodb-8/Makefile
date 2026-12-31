# This Makefile requires GNU Make.
MAKEFLAGS += --silent

# Linux / macOS / WSL2 codes for rendering colors
C_BLU := '\033[0;34m'
C_GRN := '\033[0;32m'
C_RED := '\033[0;31m'
C_YEL := '\033[0;33m'
C_END := '\033[0m'

DIR_ROOT=$(patsubst %/,%,$(dir $(realpath $(firstword $(MAKEFILE_LIST)))))
DIR_BASENAME=$(shell basename $(DIR_ROOT))

# Root environment variables
include ../../.env

# Container environment variables
ENGINE_PLTF := "MONGODB 8+"
ENGINE_LEAD := $(SERVICE_LEAD)
ENGINE_SLUG := $(SERVICE_SLUG)
ENGINE_CNET := $(SERVICE_CNET)
ENGINE_HOST := $(SERVICE_HOST)
ENGINE_IMGK := mongo:8.2.4
ENGINE_PORT := $(MONGODB_PORT)
ENGINE_DATA := $(MONGODB_DATA)
ENGINE_LOGS := $(MONGODB_LOGS)
ENGINE_CAAS := $(MONGODB_CAAS)
ENGINE_CPUS := $(MONGODB_CPUS)
ENGINE_MEMO := $(MONGODB_MEMO)
ENGINE_SWAP := $(MONGODB_SWAP)

# -------------------------------------------------------------------------------------------------
#  Help
# -------------------------------------------------------------------------------------------------
.PHONY: help

help: ## shows this Makefile help message
	echo "Usage: $$ make "${C_GRN}"[target]"${C_END}
	echo ${C_GRN}"Targets:"${C_END}
	awk 'BEGIN {FS = ":.*?## "} /^[a-zA-Z0-9_-]+:.*?## / {printf "$$ make \033[0;33m%-30s\033[0m %s\n", $$1, $$2}' ${MAKEFILE_LIST} | column -t -c 2 -s ':#'

# -------------------------------------------------------------------------------------------------
#  System
# -------------------------------------------------------------------------------------------------
.PHONY: hostcheck

hostcheck: ## shows this project port availability on local machine
	if [ -f ./container/.env ]; then \
		echo "Checking configuration for "${C_YEL}"$(ENGINE_CAAS)"${C_END}" container:"; \
		if [ -z "$($(ENGINE_COMMAND) lsof -i :$(ENGINE_PORT))" ]; then \
			echo ${C_GRN}"$(ENGINE_CAAS)"${C_END}" can be served at 127.0.0.1:"${C_GRN}"$(ENGINE_PORT) (is free to use)."${C_END}; \
		else \
			echo ${C_RED}"$(ENGINE_CAAS)"${C_END}" can't be served at 127.0.0.1:"${C_RED}"$(ENGINE_PORT) (is busy)."${C_END}; \
			echo ${C_YEL}"Update container configuration."${C_END}; \
		fi \
	else \
		echo ${C_RED}"$(SERVICE_NAME) - Platform $(ENGINE_PLTF): Environment file does not exist!"${C_END}; \
		echo ${C_YEL}"Create it with Makefile recipe or copy the platform's container/.env.example"${C_END}; \
	fi

# -------------------------------------------------------------------------------------------------
#  Environment
# -------------------------------------------------------------------------------------------------
.PHONY: env-set

env-set: ## sets docker .env file
	@echo "COMPOSE_LEAD=$(ENGINE_LEAD)" > ./container/.env
	@echo "COMPOSE_SLUG=$(ENGINE_SLUG)" >> container/.env
	@echo "COMPOSE_CNET=$(ENGINE_CNET)" >> ./container/.env
	@echo "COMPOSE_IMGK=$(ENGINE_IMGK)" >> ./container/.env
	@echo "COMPOSE_CAAS=$(ENGINE_CAAS)" >> ./container/.env
	@echo "COMPOSE_HOST=$(ENGINE_HOST)" >> ./container/.env
	@echo "COMPOSE_DATA=\"$(ENGINE_DATA)\"" >> ./container/.env
	@echo "COMPOSE_LOGS=\"$(ENGINE_LOGS)\"" >> ./container/.env
	@echo "COMPOSE_CPUS=$(ENGINE_CPUS)" >> ./container/.env
	@echo "COMPOSE_MEMO=$(ENGINE_MEMO)" >> ./container/.env
	@echo "COMPOSE_SWAP=$(ENGINE_SWAP)" >> ./container/.env
	@echo "COMPOSE_PORT=$(ENGINE_PORT)" >> ./container/.env
	@echo "MONGODB_INITDB_DATABASE=$(MONGODB_NAME)" >> ./container/.env
	@echo "MONGODB_INITDB_ROOT_USERNAME=$(MONGODB_USER)" >> ./container/.env
	@echo "MONGODB_INITDB_ROOT_PASSWORD=\"$(MONGODB_PASS)\"" >> ./container/.env
	@echo "COMPOSE_CLIENT_IMGK=$(MONGODB_CLIENT_IMGK)" >> ./container/.env
	@echo "COMPOSE_CLIENT_CPUS=$(MONGODB_CLIENT_CPUS)" >> ./container/.env
	@echo "COMPOSE_CLIENT_MEMO=$(MONGODB_CLIENT_MEMO)" >> ./container/.env
	@echo "COMPOSE_CLIENT_SWAP=$(MONGODB_CLIENT_SWAP)" >> ./container/.env
	@echo "COMPOSE_CLIENT_PORT=$(MONGODB_CLIENT_PORT)" >> ./container/.env
	@echo "MONGODB_EXPRESS_USERNAME=$(MONGODB_CLIENT_USER)" >> ./container/.env
	@echo "MONGODB_EXPRESS_PASSWORD=\"$(MONGODB_CLIENT_PASS)\"" >> ./container/.env
	@echo "COMPOSE_IGNORE_ORPHANS=true" >> ./container/.env
	@echo ${C_BLU}"$(SERVICE_NAME)"${C_END}" DOCUMENT DB "${C_YEL}$(ENGINE_PLTF)${C_END}" .env file "${C_GRN}"has been set."${C_END};
	@echo "Directory..........: "${C_GRN}"platforms/$(DIR_BASENAME)"${C_END}
	@echo "Container name.....: "${C_GRN}$(ENGINE_CAAS)${C_END}
	@echo "Container image....: "${C_GRN}$(ENGINE_IMGK)${C_END}
	@echo "Max. CPUs..........: "${C_GRN}$(ENGINE_CPUS)${C_END}
	@echo "Max. memory / Swap.: "${C_GRN}$(ENGINE_MEMO)${C_END}" / "${C_GRN}$(ENGINE_SWAP)${C_END}
	@echo "Localhost..........: 127.0.0.1:"${C_GRN}"$(ENGINE_PORT)"${C_END};
	@echo "Hostname...........: $(word 1,$(shell hostname -I)):"${C_GRN}"$(ENGINE_PORT)"${C_END};
	@echo ${C_BLU}"$(SERVICE_NAME)"${C_END}" DOCUMENT DB CLIENT "${C_YEL}$(ENGINE_PLTF)${C_END}" .env file "${C_GRN}"has been set."${C_END};
	@echo "Container name.....: "${C_GRN}$(ENGINE_CAAS)-client${C_END}
	@echo "Container image....: "${C_GRN}$(ENGINE_IMGK)${C_END}
	@echo "Max. CPUs..........: "${C_GRN}$(MONGODB_CLIENT_CPUS)${C_END}
	@echo "Max. memory / Swap.: "${C_GRN}$(MONGODB_CLIENT_MEMO)${C_END}" / "${C_GRN}$(MONGODB_CLIENT_SWAP)${C_END}
	@echo "Localhost..........: 127.0.0.1:"${C_GRN}"$(MONGODB_CLIENT_PORT)"${C_END};

# -------------------------------------------------------------------------------------------------
#  Database Container
# -------------------------------------------------------------------------------------------------
.PHONY: info ssh up build network start stop restart clear destroy dev

info: ## shows container information
	if [ -f ./container/.env ]; then \
		echo ${C_YEL}"Project......: "${C_END}"$(SERVICE_NAME)"; \
		echo ${C_YEL}"Platform.....: "${C_END}"$(ENGINE_PLTF)"; \
		echo ${C_YEL}"Directory....: "${C_END}"platforms/$(DIR_BASENAME)"; \
		CID=$$($(ENGINE_COMMAND) ps -aqf "name=^$(ENGINE_CAAS)$$"); echo ${C_YEL}"Container ID.: "${C_END}"$${CID:-null}"; \
		echo ${C_YEL}"Name.........: "${C_END}"$(ENGINE_CAAS)"; \
		echo ${C_YEL}"Image........: "${C_END}"$(ENGINE_IMGK)"; \
		echo ${C_YEL}"CPUs.........: "${C_END}"$(ENGINE_CPUS)"; \
		echo ${C_YEL}"RAM..........: "${C_END}"$(ENGINE_MEMO)"; \
		echo ${C_YEL}"SWAP.........: "${C_END}"$(ENGINE_SWAP)"; \
		echo ${C_YEL}"Host.........: "${C_END}"$(ENGINE_HOST):$(ENGINE_PORT)"; \
		echo ${C_YEL}"Hostname.....: "${C_END}"$(word 1,$(shell hostname -I)):"$(ENGINE_PORT); \
		DIP=$$($(ENGINE_COMMAND) inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(ENGINE_CAAS) 2>/dev/null); echo ${C_YEL}"Docker.Host..: "${C_END}"$${DIP:-null}"; \
		NID=$$($(ENGINE_COMMAND) inspect -f '{{range.NetworkSettings.Networks}}{{.NetworkID}}{{end}}' $(ENGINE_CAAS) 2>/dev/null); echo ${C_YEL}"NetworkID....: "${C_END}"$${NID:-null}"; \
	else \
		echo ${C_RED}"$(SERVICE_NAME) - Platform $(ENGINE_PLTF): Environment file does not exist!"${C_END}; \
		echo ${C_YEL}"Create it with Makefile recipe or copy the platform's container/.env.example"${C_END}; \
	fi

ssh: ## enters the container shell
	$(ENGINE_COMMAND) exec -it $(ENGINE_CAAS) sh

up: ## starts and recreates containers if compose config or image changed, runnning in detached mode
	cd container && $(ENGINE_COMPOSE) -f docker-compose.yml -f docker-compose.public.yml up -d

build: ## builds and ensures changes in the Dockerfile, build steps, or copied-in files are applied. Not --no-recreate
	cd container && $(ENGINE_COMPOSE) -f docker-compose.yml -f docker-compose.public.yml up --build -d

network: ## starts up into an existing custom network for container-to-container communication, runnning in detached mode
	cd container && $(ENGINE_COMPOSE) -f docker-compose.yml -f docker-compose.network.yml up -d

host-gateway: ## starts up for container-to-host communication, runnning in detached mode
	cd container && $(ENGINE_COMPOSE) -f docker-compose.yml -f docker-compose.host-gateway.yml up -d

start: ## starts the container and put on running from latest configuration
	cd container && $(ENGINE_COMPOSE) start

stop: ## stops the running container but data will not be destroyed
	cd container && $(ENGINE_COMPOSE) stop

restart: ## restarts the running container
	cd container && $(ENGINE_COMMAND) restart $(ENGINE_CAAS)

clear: ## removes container from Docker running containers
	cd container && $(ENGINE_COMPOSE) kill || true
	cd container && $(ENGINE_COMPOSE) down --volumes --remove-orphans || true

destroy: ## delete container image from Docker cache
	cd container && $(ENGINE_COMMAND) rmi -f $(ENGINE_IMGK)
	$(SUDO) rm -rf $(ENGINE_DATA)
	$(SUDO) rm -rf $(ENGINE_LOGS)

dev: ## sets a development enviroment
	echo ${C_YEL}"\"dev\" recipe has not usage in this project"${C_END};

# -------------------------------------------------------------------------------------------------
#  Database Client Container
# -------------------------------------------------------------------------------------------------
.PHONY: ssh-client build-client up-client dev-client start-client stop-client restart-client clear-client destroy-client

info-client: ## shows client container information
	if [ -f ./container/.env ]; then \
		echo ${C_YEL}"Project......: "${C_END}"$(SERVICE_NAME) CLIENT"; \
		echo ${C_YEL}"Platform.....: "${C_END}"$(ENGINE_PLTF)"; \
		CID=$$($(ENGINE_COMMAND) ps -aqf "name=^$(ENGINE_CAAS)-client$$"); echo ${C_YEL}"Container ID.: "${C_END}"$${CID:-null}"; \
		echo ${C_YEL}"Name.........: "${C_END}"$(ENGINE_CAAS)-client"; \
		echo ${C_YEL}"Image........: "${C_END}"$(ENGINE_IMGK)"; \
		echo ${C_YEL}"CPUs.........: "${C_END}"$(MONGODB_CLIENT_CPUS)"; \
		echo ${C_YEL}"RAM..........: "${C_END}"$(MONGODB_CLIENT_MEMO)"; \
		echo ${C_YEL}"SWAP.........: "${C_END}"$(MONGODB_CLIENT_SWAP)"; \
		echo ${C_YEL}"Host.........: "${C_END}"127.0.0.1:$(MONGODB_CLIENT_PORT)"; \
		DIP=$$($(ENGINE_COMMAND) inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(ENGINE_CAAS)-client 2>/dev/null); echo ${C_YEL}"Docker.Host..: "${C_END}"$${DIP:-null}"; \
		NID=$$($(ENGINE_COMMAND) inspect -f '{{range.NetworkSettings.Networks}}{{.NetworkID}}{{end}}' $(ENGINE_CAAS)-client 2>/dev/null); echo ${C_YEL}"NetworkID....: "${C_END}"$${NID:-null}"; \
	else \
		echo ${C_RED}"$(SERVICE_NAME) - Platform $(ENGINE_PLTF): Environment file does not exist!"${C_END}; \
		echo ${C_YEL}"Create it with Makefile recipe or copy the platform's container/.env.example"${C_END}; \
	fi

ssh-client: ## enters the client container shell
	$(ENGINE_COMMAND) exec -it $(ENGINE_CAAS)-client sh

up-client: ## starts and recreates client containers if compose config or image changed, runnning in detached mode
	cd container && $(ENGINE_COMPOSE) -f docker-compose.client.yml -f docker-compose.client.public.yml up -d

build-client: ## builds and ensures changes in the Dockerfile, build steps, or copied-in files are applied. Not --no-recreate
	cd container && $(ENGINE_COMPOSE) -f docker-compose.client.yml -f docker-compose.client.public.yml up --build -d

network-client: ## starts up into an existing custom network for container-to-container communication, runnning in detached mode
	cd container && $(ENGINE_COMPOSE) -f docker-compose.client.yml -f docker-compose.client.network.yml up -d

start-client: ## starts the client container and put on running
	cd container && $(ENGINE_COMPOSE) -f docker-compose.client.yml -f docker-compose.client.public.yml start

stop-client: ## stops the running client container but data will not be destroyed
	cd container && $(ENGINE_COMPOSE) -f docker-compose.client.yml -f docker-compose.client.public.yml stop

restart-client: ## restarts the running client container
	cd container && $(ENGINE) restart $(ENGINE_CONTAINER)-client

clear-client: ## removes client container from Docker running containers
	cd container && $(ENGINE_COMPOSE) -f docker-compose.client.yml -f docker-compose.client.public.yml kill || true
	cd container && $(ENGINE_COMPOSE) -f docker-compose.client.yml -f docker-compose.client.public.yml down --volumes --remove-orphans || true

destroy-client: ## delete client container image from Docker images cache
	cd container && $(ENGINE_COMMAND) rmi -f $(MONGODB_CLIENT_IMGK)

dev-client: ## sets a development enviroment
	echo ${C_YEL}"\"dev\" recipe has not usage in this project"${C_END};