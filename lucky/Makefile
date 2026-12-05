# SPDX-License-Identifier: GPL-3.0-only
#
# Copyright (C) 2021-2025  sirpdboy  <herboy2008@gmail.com>
#
# Adapted for PonWRT-TYFZA1 / HL202 (multi-arch):
#   - aarch64 (TYFZA1): vendored 3.0.0 binary in files/lucky, untouched, so
#     every build carries the exact same Lucky regardless of what upstream
#     publishes or deletes later
#   - arm (HL202): official 3.5.0 armv5 binary (soft-float, no VFP), pinned by
#     PKG_HASH. HL202's EN7523 userland is -msoft-float, so armv7/armv7hf
#     builds (which emit VFP/NEON) crash with SIGILL.
#
# aarch64 payload (files/lucky):
#   lucky 3.0.0 · linux arm64 · go1.26.5 · built 2026-07-09 15:35:45
#   sha256 cd1c8dc35221f787abc29795b7d49eb562734d2f401bf46a314dd9262716ed10
#
# arm payload (lucky_3.5.0_Linux_armv5.tar.gz):
#   lucky 3.5.0 · linux armv5 (EABI soft-float) · pinned by PKG_HASH below

include $(TOPDIR)/rules.mk

PKG_NAME:=lucky
PKG_RELEASE:=1

PKG_LICENSE:=GPL-3.0-only
PKG_MAINTAINER:=GDY666 <gdy666@foxmail.com>

ifeq ($(ARCH),aarch64)
  PKG_VERSION:=3.0.0
else
  PKG_VERSION:=3.5.0
  PKG_SOURCE:=lucky_3.5.0_Linux_armv5.tar.gz
  PKG_SOURCE_URL:=https://github.com/gdy666/lucky/releases/download/v3.5.0/
  PKG_HASH:=632544cd1a809af4f6f6c269b036a579affc2191fdc2386ea49bc43dc8671319
endif

# Prebuilt Go binary: stripping it serves no purpose and can only break it.
RSTRIP:=:

include $(INCLUDE_DIR)/package.mk

ifeq ($(ARCH),aarch64)
  LUCKY_BIN:=$(CURDIR)/files/lucky
else
  LUCKY_BIN:=$(PKG_BUILD_DIR)/lucky
endif

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Lucky gdy
	DEPENDS:=@(aarch64||arm)
	URL:=https://github.com/gdy666/lucky
endef

define Package/$(PKG_NAME)/description
  Main functions of Lucky: ipv4/ipv6 portforward, ddns, IOT wake on lan,
  reverse proxy and more...
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/lucky
/etc/lucky/*
endef

# Nothing to compile: the (vendored or fetched) prebuilt binary is the payload.
define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	[ -z "$(PKG_SOURCE)" ] || tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)
endef

define Build/Compile
	true
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(LUCKY_BIN) $(1)/usr/bin/lucky
	$(INSTALL_BIN) $(CURDIR)/files/luckyarch.bin $(1)/usr/bin/luckyarch
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(CURDIR)/files/lucky.init $(1)/etc/init.d/lucky
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(CURDIR)/files/lucky.config $(1)/etc/config/lucky
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
