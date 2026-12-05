# ======================================================================
# Ethereum on ARM — Production Packaging Makefile (Nimbus-EC)
# ----------------------------------------------------------------------
# Builds .deb and .rpm packages for ARM systems using FPM.
# - Downloads the latest upstream Nimbus binaries from GitHub
# - Stages files into ./sources/usr/bin
# - Applies EOA packaging standards and metadata
# ======================================================================

.SILENT:
SHELL := /bin/bash
.DEFAULT_GOAL := all

# ----------------------------------------------------------------------
# Docker enforcement: Auto-invoke inside eoa-builder if not already there
# ----------------------------------------------------------------------
ifndef EOA_BUILDER
# Find project root (where Dockerfile lives)
PROJECT_ROOT := $(shell d=$$(pwd); while [ "$$d" != "/" ]; do [ -f "$$d/Dockerfile" ] && echo "$$d" && break; d=$$(dirname "$$d"); done)
RELATIVE_DIR := $(shell pwd | sed "s|^$(PROJECT_ROOT)/||")
DOCKER_IMAGE := eoa-builder
DOCKER_PLATFORM := linux/arm64

.PHONY: all clean test release deb rpm prepare help
all clean test release deb rpm prepare help:
	@cd $(PROJECT_ROOT) && \
	if [ -z "$$(docker images -q $(DOCKER_IMAGE) 2>/dev/null)" ]; then \
	    echo "🐳 Building Docker image $(DOCKER_IMAGE)..."; \
	    docker build --platform $(DOCKER_PLATFORM) -t $(DOCKER_IMAGE) . ; \
	fi && \
	echo "🐳 Running build inside Docker container..." && \
	docker run --rm --platform $(DOCKER_PLATFORM) \
	    -v "$(PROJECT_ROOT)":/workspace -w /workspace \
	    $(DOCKER_IMAGE) \
	    make -C "$(RELATIVE_DIR)" $@

else
# Running inside Docker container - proceed with actual build



# ----------------------------------------------------------------------
# Package metadata
# ----------------------------------------------------------------------
PKG_NAME        ?= nimbus-ec
PKG_RELEASE     ?= 0
PKG_ARCH        ?= arm64
PKG_ARCH_RPM    ?= aarch64
PKG_VENDOR      ?= Ethereum on ARM
PKG_LICENSE     ?= MIT
PKG_DESCRIPTION ?= Ethereum 1.0 Nimbus implementation
PKG_MAINTAINER  ?= Ethereum on ARM <info@ethereumonarm.com>
CATEGORY        ?= science
WEB_URL         ?= https://nimbus.team/
SOURCESDIR      ?= sources
OUTPUTDIR       ?= ../../../packages

# ----------------------------------------------------------------------
# Upstream version and source info
# ----------------------------------------------------------------------
# "releases/latest" is the latest stable release (nightlies are published as pre-releases).
# Pin a version from CI/CLI if needed: make NIMBUS_VERSION=0.4.4
NIMBUS_REPO_API     := https://api.github.com/repos/status-im/nimbus-eth1
NIMBUS_VERSION      ?= $(shell curl -s $(NIMBUS_REPO_API)/releases/latest | jq -r '.tag_name // empty' | sed 's/^v//')
NIMBUS_RELEASE_JSON := .build/release.json
NIMBUS_DOWNLOADER_URL := https://raw.githubusercontent.com/status-im/nimbus-eth1/refs/heads/master/scripts/era_downloader.sh

# Asset name prefixes. Exact prefixes matter: "libverifproxy-linux-arm64-..." also
# contains "proxy-linux-arm64".
NIMBUS_CLIENT_PREFIX := nimbus-linux-arm64-
NIMBUS_PROXY_PREFIX  := nimbus_verified_proxy-linux-arm64-

# The release JSON (including the release notes) is only ever read by jq from a file,
# never expanded by make or the shell.
asset_field = jq -r --arg p "$(1)" '[.assets[]? | select(.name | startswith($$p))] | if length == 1 then .[0].$(2) else empty end' $(NIMBUS_RELEASE_JSON)

PKG_DEB      := $(OUTPUTDIR)/$(PKG_NAME)_$(NIMBUS_VERSION)-$(PKG_RELEASE)_$(PKG_ARCH).deb
PKG_RPM      := $(OUTPUTDIR)/$(PKG_NAME)-$(NIMBUS_VERSION)-$(PKG_RELEASE).$(PKG_ARCH_RPM).rpm

# ----------------------------------------------------------------------
# FPM common options
# ----------------------------------------------------------------------
FPM_COMMON_OPTS = \
    -s dir \
    -n $(PKG_NAME) \
    -v $(NIMBUS_VERSION) \
    --iteration $(PKG_RELEASE) \
    --vendor "$(PKG_VENDOR)" \
    --license "$(PKG_LICENSE)" \
    --description "$(PKG_DESCRIPTION)" \
    --maintainer "$(PKG_MAINTAINER)" \
    --category "$(CATEGORY)" \
    --url "$(WEB_URL)" \
    -C $(SOURCESDIR) \
    -x '*/.gitkeep'

# ----------------------------------------------------------------------
# Debian-specific options
# ----------------------------------------------------------------------
FPM_DEB_OPTS = $(FPM_COMMON_OPTS) \
    -t deb \
    --architecture $(PKG_ARCH) \
    --deb-no-default-config-files \
    $(shell test -d extras && find extras -name 'nimbus-execution*.service' -printf "--deb-systemd %p " || true) \
    $(shell test -d $(SOURCESDIR)/etc && find $(SOURCESDIR)/etc -type f -printf "--config-files /etc/%P " || true) \
    --depends merge-config \
    --depends aria2

# ----------------------------------------------------------------------
# RPM-specific options
# ----------------------------------------------------------------------
FPM_RPM_OPTS = $(FPM_COMMON_OPTS) \
    -t rpm \
    --architecture $(PKG_ARCH_RPM) \
    $(shell test -d extras && find extras -name 'nimbus-execution*.service' -printf "--rpm-systemd %p " || true) \
    --depends aria2

# ----------------------------------------------------------------------
# Targets
# ----------------------------------------------------------------------
.PHONY: all prepare deb rpm clean test release help

# ----------------------------------------------------------------------
# all — default target for local builds
# ----------------------------------------------------------------------
all: prepare deb clean test ## Default local build pipeline

# ----------------------------------------------------------------------
# prepare — download & stage Nimbus binaries
# ----------------------------------------------------------------------
prepare: ## Download latest Nimbus and stage into $(SOURCESDIR)/usr/bin
	@echo "🔎 Resolving latest Nimbus version..."
	if [[ -z "$(NIMBUS_VERSION)" || "$(NIMBUS_VERSION)" == "null" ]]; then \
	    echo "❌ Could not determine latest Nimbus version via GitHub API."; exit 1; \
	fi
	@echo "🔽 Downloading Nimbus $(NIMBUS_VERSION) binaries..."
	mkdir -p .build $(SOURCESDIR)/usr/bin
	curl -sSfL -o "$(NIMBUS_RELEASE_JSON)" "$(NIMBUS_REPO_API)/releases/tags/v$(NIMBUS_VERSION)" || { echo "❌ Could not fetch release v$(NIMBUS_VERSION) from the GitHub API."; exit 1; }

	@echo "Downloading downloader script..."
	wget -q -O "$(SOURCESDIR)/usr/bin/era_downloader.sh" "$(NIMBUS_DOWNLOADER_URL)" || { echo "❌ Downloader script download failed"; exit 1; }
	chmod 0755 $(SOURCESDIR)/usr/bin/era_downloader.sh

	# Client ("nimbus", the unified binary; the services run it as "nimbus executionClient")
	# and verified proxy ("nimbus_verified_proxy"). Each tarball holds build/<binary>.
	for spec in "$(NIMBUS_CLIENT_PREFIX):nimbus" "$(NIMBUS_PROXY_PREFIX):nimbus_verified_proxy"; do \
	    prefix="$${spec%%:*}"; bin="$${spec##*:}"; \
	    url="$$($(call asset_field,$$prefix,browser_download_url))"; \
	    sha="$$($(call asset_field,$$prefix,digest) | sed 's/^sha256://')"; \
	    if [[ -z "$$url" || -z "$$sha" ]]; then echo "❌ No single '$${prefix}*' asset with a digest in release v$(NIMBUS_VERSION)."; exit 1; fi; \
	    echo "Downloading $$bin..."; \
	    wget -q -O ".build/$$bin.tar.gz" "$$url" || { echo "❌ Download failed: $$url"; exit 1; }; \
	    echo "🔐 Verifying $$bin SHA256..."; \
	    echo "$$sha  .build/$$bin.tar.gz" | sha256sum -c - || { echo "❌ $$bin SHA256 verification FAILED!"; rm -f ".build/$$bin.tar.gz"; exit 1; }; \
	    rm -rf ".build/$$bin.x" && mkdir -p ".build/$$bin.x" && tar -xzf ".build/$$bin.tar.gz" -C ".build/$$bin.x"; \
	    found="$$(find ".build/$$bin.x" -type f -name "$$bin" -perm -u+x | head -n1)"; \
	    [[ -n "$$found" ]] || { echo "❌ '$$bin' not found in $$url"; exit 1; }; \
	    install -m 0755 "$$found" "$(SOURCESDIR)/usr/bin/$$bin"; \
	done
	@echo "✅ Binaries downloaded and verified in $(SOURCESDIR)/usr/bin"

# ----------------------------------------------------------------------
# deb — build Debian package
# ----------------------------------------------------------------------
deb: prepare ## Build .deb package
	mkdir -p $(OUTPUTDIR)
	@echo "📦 Building DEB package..."
	fpm $(FPM_DEB_OPTS) -p "$(PKG_DEB)" .
	if [[ -f "$(PKG_DEB)" ]]; then \
	    echo "✅ DEB package created at $(PKG_DEB)"; \
	else \
	    echo "❌ DEB package creation failed."; exit 1; \
	fi

# ----------------------------------------------------------------------
# rpm — build RPM package
# ----------------------------------------------------------------------
rpm: prepare ## Build .rpm package
	mkdir -p $(OUTPUTDIR)
	@echo "📦 Building RPM package..."
	fpm $(FPM_RPM_OPTS) -p "$(PKG_RPM)" .
	if [[ -f "$(PKG_RPM)" ]]; then \
	    echo "✅ RPM package created at $(PKG_RPM)"; \
	else \
	    echo "❌ RPM package creation failed."; exit 1; \
	fi

# ----------------------------------------------------------------------
# clean — remove build artifacts
# ----------------------------------------------------------------------
clean: ## Remove staged binaries and temp files
	rm -rf $(SOURCESDIR)/usr/bin/nimbus* $(SOURCESDIR)/usr/bin/era_downloader.sh .build
	@echo "🧹 Clean complete (staged files and .build removed)."

# ----------------------------------------------------------------------
# test — verify build success
# ----------------------------------------------------------------------
test: ## Check that .deb exists
	if [[ -f "$(PKG_DEB)" ]]; then \
	    echo "🧪 Test: .deb exists — OK ✅"; \
	else \
	    echo "🧪 Test: .deb missing — ❌"; exit 1; \
	fi

# ----------------------------------------------------------------------
# release — full CI build (includes RPM)
# ----------------------------------------------------------------------
release: clean prepare deb rpm test ## Clean + Prepare + Build + Test (all)
	@echo "🎉 All packages built successfully for $(PKG_ARCH)"

# ----------------------------------------------------------------------
# help — show all available targets
# ----------------------------------------------------------------------
help: ## Show available targets
	echo ""
	echo "EOA Packaging — $(PKG_NAME)"
	echo ""
	awk 'BEGIN {FS = ":.*##"} /^[a-zA-Z0-9_%-]+:.*?##/ { printf "  \033[36m%-12s\033[0m %s\n", $$1, $$2 }' $(MAKEFILE_LIST)
	echo ""
	echo "Version resolved: $(NIMBUS_VERSION)"
	echo "Sources dir     : $(SOURCESDIR)"
	echo "Output dir      : $(OUTPUTDIR)"
	echo ""
# ======================================================================
# End of file
# ======================================================================
endif
