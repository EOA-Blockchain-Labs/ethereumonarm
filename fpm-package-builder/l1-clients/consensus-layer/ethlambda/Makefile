# ======================================================================
# Ethereum on ARM — Production Packaging Makefile (Ethlambda)
# ----------------------------------------------------------------------
# Builds .deb and .rpm packages for ARM systems using FPM.
# - Downloads the upstream Ethlambda binary from GitHub (latest, or pinned
#   with ETHLAMBDA_VERSION=x.y.z)
# - Verifies it against the GitHub API asset digest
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
	    -e ETHLAMBDA_VERSION="$(ETHLAMBDA_VERSION)" \
	    $(DOCKER_IMAGE) \
	    make -C "$(RELATIVE_DIR)" $@

else
# Running inside Docker container - proceed with actual build

# ----------------------------------------------------------------------
# Package metadata
# ----------------------------------------------------------------------
PKG_NAME        ?= ethlambda
PKG_RELEASE     ?= 0
PKG_ARCH        ?= arm64
PKG_ARCH_RPM    ?= aarch64
PKG_VENDOR      ?= Ethereum on ARM
PKG_LICENSE     ?= Apache License 2.0
PKG_DESCRIPTION ?= Ethereum Consensus Layer LambdaClass Ethlambda implementation
PKG_MAINTAINER  ?= Ethereum on ARM <info@ethereumonarm.com>
CATEGORY        ?= science
WEB_URL         ?= https://ethlambda.xyz
SOURCESDIR      ?= sources
OUTPUTDIR       ?= ../../../packages
BUILDDIR        ?= .build

# ----------------------------------------------------------------------
# Upstream version and source info
# ----------------------------------------------------------------------
# Upstream tags carry a leading "v" (v2.0.1); the package version does not.
# Pin a version with: make ethlambda ETHLAMBDA_VERSION=2.0.1
ETHLAMBDA_REPO_API := https://api.github.com/repos/lambdaclass/ethlambda
ifeq ($(strip $(ETHLAMBDA_VERSION)),)
override ETHLAMBDA_VERSION := $(shell curl -sL $(ETHLAMBDA_REPO_API)/releases/latest | jq -r '.tag_name // empty' | sed 's/^v//')
endif
ETHLAMBDA_TAG := v$(ETHLAMBDA_VERSION)

# Exact asset name (not the "-minimal-" build, which is for the minimal preset)
ETHLAMBDA_BINARY := ethlambda-linux-$(PKG_ARCH_RPM)
ETHLAMBDA_URL    := https://github.com/lambdaclass/ethlambda/releases/download/$(ETHLAMBDA_TAG)/$(ETHLAMBDA_BINARY)
RELEASE_JSON     := $(BUILDDIR)/release.json

PKG_DEB      := $(OUTPUTDIR)/$(PKG_NAME)_$(ETHLAMBDA_VERSION)-$(PKG_RELEASE)_$(PKG_ARCH).deb
PKG_RPM      := $(OUTPUTDIR)/$(PKG_NAME)-$(ETHLAMBDA_VERSION)-$(PKG_RELEASE).$(PKG_ARCH_RPM).rpm

# ----------------------------------------------------------------------
# FPM common options
# ----------------------------------------------------------------------
FPM_COMMON_OPTS = \
    -s dir \
    -n $(PKG_NAME) \
    -v $(ETHLAMBDA_VERSION) \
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
# curl is needed by the beacon services to detect the public IP at start.
FPM_DEB_OPTS = $(FPM_COMMON_OPTS) \
    -t deb \
    --architecture $(PKG_ARCH) \
    --deb-no-default-config-files \
    $(shell test -d extras && find extras -name 'ethlambda-*.service' -printf "--deb-systemd %p ") \
    $(shell test -d $(SOURCESDIR)/etc && find $(SOURCESDIR)/etc -type f -printf "--config-files /etc/%P " || true) \
    --depends merge-config \
    --depends curl

# ----------------------------------------------------------------------
# RPM-specific options
# ----------------------------------------------------------------------
FPM_RPM_OPTS = $(FPM_COMMON_OPTS) \
    -t rpm \
    --architecture $(PKG_ARCH_RPM) \
    $(shell test -d extras && find extras -name 'ethlambda-*.service' -printf "--rpm-systemd %p ") \
    --depends merge-config \
    --depends curl

# ----------------------------------------------------------------------
# Targets
# ----------------------------------------------------------------------
.PHONY: all prepare deb rpm clean test release help

# ----------------------------------------------------------------------
# all — default target for local builds
# ----------------------------------------------------------------------
all: prepare deb clean test ## Default local build pipeline

# ----------------------------------------------------------------------
# prepare — download & stage Ethlambda binary
# ----------------------------------------------------------------------
prepare: ## Download Ethlambda and stage into $(SOURCESDIR)/usr/bin
	@echo "🔎 Resolving Ethlambda version..."
	if [[ -z "$(ETHLAMBDA_VERSION)" || "$(ETHLAMBDA_VERSION)" == "null" ]]; then \
	    echo "❌ Could not determine Ethlambda version via GitHub API (rate limit?)."; exit 1; \
	fi
	mkdir -p $(BUILDDIR) $(SOURCESDIR)/usr/bin
	# Release JSON is saved to a file and only ever read with jq (never expanded by make/shell)
	curl -sfL -o "$(RELEASE_JSON)" "$(ETHLAMBDA_REPO_API)/releases/tags/$(ETHLAMBDA_TAG)" || { echo "❌ Could not fetch release $(ETHLAMBDA_TAG) from GitHub API."; exit 1; }
	matches=$$(jq -r --arg n "$(ETHLAMBDA_BINARY)" '[.assets[]? | select(.name == $$n)] | length' "$(RELEASE_JSON)"); \
	if [[ "$$matches" != "1" ]]; then \
	    echo "❌ Expected exactly one asset named $(ETHLAMBDA_BINARY) in $(ETHLAMBDA_TAG), found $$matches."; exit 1; \
	fi
	@echo "🔽 Downloading Ethlambda $(ETHLAMBDA_VERSION) ($(ETHLAMBDA_TAG))..."
	wget -q -O "$(SOURCESDIR)/usr/bin/$(PKG_NAME)" "$(ETHLAMBDA_URL)" || { echo "❌ Download failed: $(ETHLAMBDA_URL)"; exit 1; };
	@echo "🔐 Verifying SHA256..."
	sha=$$(jq -r --arg n "$(ETHLAMBDA_BINARY)" '.assets[]? | select(.name == $$n) | .digest // empty' "$(RELEASE_JSON)" | sed 's/^sha256://'); \
	if [[ -z "$$sha" ]]; then \
	    echo "❌ No SHA256 digest found for $(ETHLAMBDA_BINARY) in the GitHub API."; rm -f "$(SOURCESDIR)/usr/bin/$(PKG_NAME)"; exit 1; \
	fi; \
	echo "$$sha  $(SOURCESDIR)/usr/bin/$(PKG_NAME)" | sha256sum -c - || { echo "❌ SHA256 verification FAILED!"; rm -f "$(SOURCESDIR)/usr/bin/$(PKG_NAME)"; exit 1; };
	chmod 0755 "$(SOURCESDIR)/usr/bin/$(PKG_NAME)"
	@echo "✅ Binary downloaded and verified at $(SOURCESDIR)/usr/bin/$(PKG_NAME)"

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
	rm -rf $(SOURCESDIR)/usr/bin $(BUILDDIR)
	@echo "🧹 Clean complete (staged files and $(BUILDDIR) removed)."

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
	echo "Version resolved: $(ETHLAMBDA_VERSION) (Tag: $(ETHLAMBDA_TAG))"
	echo "Sources dir     : $(SOURCESDIR)"
	echo "Output dir      : $(OUTPUTDIR)"
	echo ""
# ======================================================================
# End of file
# ======================================================================
endif
