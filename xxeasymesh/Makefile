# SPDX-License-Identifier: GPL-2.0-only
#
# XxEasyMesh 2.0.3 — IEEE 1905.1 / Wi-Fi EasyMesh daemon (prebuilt payload)
#
# The upstream project ships a self-contained, statically linked Go binary and
# no source tree, so this package vendors that exact binary instead of building
# it.  Nothing is compiled here: the payload in files/ IS the deliverable, which
# also means every build carries the same 2.0.3 daemon no matter what upstream
# publishes or deletes later.
#
# Payload provenance:
#   xxeasymesh-2.0.3-aarch64.tar.gz · sha256 d0daa169e8d6b125fdaf3ad7cb01ceae8bff99df5f16b3a282babe5d844f79dc
#   xxeasymeshd · sha256 85713cf863867883085cf222fcf136707b222dcb6dce464b141692f713043787
#               ELF 64-bit LSB, ARM aarch64, statically linked, Go, stripped
#
# Only the aarch64 build is vendored (that is the TYFZA1 / RTL9617C userland).
# For 32-bit ARM agents (e.g. the Airoha EN7523 FTTR sub-ONU) the upstream
# armv5 soft-float build is required instead — an armv7/GOARM=7 build crashes
# with SIGILL there because that kernel exposes no VFP.
#
# What the daemon needs from the kernel is deliberately minimal: plain
# AF_PACKET sockets (1905.1 CMDU, ethertype 0x8917), nl80211, and the stock
# hostapd ctrl_interface.  No kernel modules, no hostapd Multi-AP patches.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=xxeasymesh
PKG_VERSION:=2.0.3
PKG_RELEASE:=1
PKG_MAINTAINER:=XxEasyMesh upstream

# Prebuilt Go binary: stripping serves no purpose and can only break it.
RSTRIP:=:

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=XxEasyMesh 1905.1 / EasyMesh controller + agent daemon
	URL:=https://github.com/mayipashu/tyfza1-immortalwrt
	# Only the aarch64 payload exists.  No libc/lib deps: the daemon is a
	# static Go binary.  `nft` (used by the optional nft_guard) comes from
	# firewall4, which every ImmortalWrt image already carries, so it is not
	# declared here — a wrong package name would break the whole build, and
	# the init script tolerates a missing nft.
	DEPENDS:=@aarch64
endef

define Package/$(PKG_NAME)/description
  XxEasyMesh is a single-binary IEEE 1905.1 / Wi-Fi EasyMesh implementation.
  It runs as a controller, a controller+agent, or a pure agent, and drives
  standard OpenWrt hostapd over its ctrl_interface — no kernel patches and no
  Multi-AP hostapd patches required.

  Web console listens on port 7890 (configurable), and the LuCI front end is
  provided by luci-app-xxeasymesh.
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/xxeasymesh
endef

# Nothing to compile: files/xxeasymeshd is the payload.
define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
	true
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(CURDIR)/files/xxeasymeshd $(1)/usr/bin/xxeasymeshd

	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) $(CURDIR)/files/join-agent-ap.sh \
		$(1)/usr/libexec/xxeasymesh-join-ap.sh

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(CURDIR)/files/xxeasymesh.init $(1)/etc/init.d/xxeasymesh

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(CURDIR)/files/xxeasymesh.config $(1)/etc/config/xxeasymesh

	$(INSTALL_DIR) $(1)/etc/xxeasymesh/vendors
	$(INSTALL_DATA) $(CURDIR)/files/vendors/h3c_hl202du.json \
		$(1)/etc/xxeasymesh/vendors/h3c_hl202du.json
	$(INSTALL_DATA) $(CURDIR)/files/vendors/mtk_turnkey.json \
		$(1)/etc/xxeasymesh/vendors/mtk_turnkey.json
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
