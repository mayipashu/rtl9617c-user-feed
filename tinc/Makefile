#
# Copyright (C) 2007-2021 OpenWrt.org
# Adapted for mayipashu/tinc fork.  The fork's PRIMARY build system is meson
# (see its INSTALL.md: "meson is considered to be the main way of building
# tinc").  The autotools files it also ships were restored for Android and are
# incomplete (missing HAVE_OPENSSL / PACKED defines).  We build with meson and
# disable the legacy (tinc 1.0) protocol so no OpenSSL is required.
#
# The daemon binaries are the only payload: /etc/init.d/tinc and
# /etc/config/luci_tinc come from luci-app-tinc, which drives the fork's
# `tinc up --config config.toml` flow.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=tinc
PKG_VERSION:=1.1_pre18
PKG_RELEASE:=1
PKG_MAINTAINER:=tinc-one <tinc@example.com>

# Source pinned to the user's fork (branch 1.1).  The codeload archive keeps a
# top-level tinc-<ref>/ directory; point PKG_BUILD_DIR at it.
PKG_SOURCE_REF:=7de8843974a7ecfa87abb531558acceeeb5cd2bb
PKG_SOURCE:=tinc-$(PKG_SOURCE_REF).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/mayipashu/tinc/tar.gz/$(PKG_SOURCE_REF)?
PKG_HASH:=skip
PKG_BUILD_DIR:=$(BUILD_DIR)/tinc-$(PKG_SOURCE_REF)

PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=COPYING
PKG_CPE_ID:=cpe:/a:tinc-vpn:tinc

PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1
PKG_BUILD_DEPENDS:=meson/host

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/meson.mk

define Package/tinc
  SECTION:=net
  CATEGORY:=Network
  DEPENDS:=+kmod-tun +liblzo +librt +zlib
  TITLE:=VPN tunneling daemon (mayipashu fork)
  URL:=https://github.com/mayipashu/tinc
  SUBMENU:=VPN
endef

define Package/tinc/description
  tinc is a Virtual Private Network (VPN) daemon.  This fork adds single-file
  config.toml, shared-secret mesh, TCPOnly-by-default and automatic route
  advertisement on top of tinc 1.1pre18.
endef

MESON_ARGS += \
	-Dcrypto=nolegacy \
	-Dcurses=disabled \
	-Dreadline=disabled \
	-Ddocs=disabled \
	-Dtests=disabled \
	-Dminiupnpc=disabled \
	-Dsystemd=disabled \
	-Dlz4=disabled

define Package/tinc/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/sbin/tinc $(1)/usr/sbin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/sbin/tincd $(1)/usr/sbin/
endef

$(eval $(call BuildPackage,tinc))
