#
# Copyright (C) 2007-2021 OpenWrt.org
# Adapted for mayipashu/tinc fork (single-file config.toml, shared-secret mesh,
# TCPOnly default, auto route advertisement).  The daemon binaries are the only
# payload here: /etc/init.d/tinc and /etc/config/luci_tinc come from
# luci-app-tinc, which drives the fork's `tinc up --config config.toml` flow.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=tinc
PKG_VERSION:=1.1_pre18
PKG_RELEASE:=1
PKG_MAINTAINER:=tinc-one contributors

# Source pinned to the user's fork (branch 1.1).  The codeload archive keeps a
# top-level tinc-<ref>/ directory; point PKG_BUILD_DIR at it exactly like the
# rtp2httpd package does.  The fork needs autoreconf because git does not track
# the generated configure script.
PKG_SOURCE_REF:=91a118aaef59769ab07e01f9f1f1f6414e0029d2
PKG_SOURCE:=tinc-$(PKG_SOURCE_REF).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/mayipashu/tinc/tar.gz/$(PKG_SOURCE_REF)?
PKG_HASH:=skip
PKG_BUILD_DIR:=$(BUILD_DIR)/tinc-$(PKG_SOURCE_REF)

PKG_MAINTAINER:=tinc-one <tinc@example.com>
PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=COPYING
PKG_CPE_ID:=cpe:/a:tinc-vpn:tinc

PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1

PKG_CONFIG_DEPENDS:=zlib lzo
PKG_BUILD_DEPENDS:=autoconf automake libtool zlib lzo

include $(INCLUDE_DIR)/package.mk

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

define Build/Prepare
	$(call Build/Prepare/Default)
	# The fork derives its version from `git describe`, which is unavailable
	# from a codeload archive; pin AC_INIT to a fixed version before autoreconf.
	sed -i 's/^AC_INIT(.*/AC_INIT([tinc], [1.1pre18])/' $(PKG_BUILD_DIR)/configure.ac
	# The fork's autotools (restored for Android) has a broken PACKED fallback:
	# the non-GCC branch emits only a warning and never defines PACKED, so
	# PACKED(struct ...) in sptps.h fails to compile.  gcc supports __packed__;
	# force the attribute branch unconditionally.
	sed -i 's/#if defined(HAVE_ATTR_PACKED) || defined(__GNUC__)/#if 1/' $(PKG_BUILD_DIR)/src/have.h
	cd $(PKG_BUILD_DIR) && autoreconf -f -i
endef

CONFIGURE_ARGS += \
	--with-kernel="$(LINUX_DIR)" \
	--disable-curses \
	--disable-readline \
	--disable-legacy-protocol \
	--with-lzo-include="$(STAGING_DIR)/usr/include/lzo" \
	--with-zlib="$(STAGING_DIR)/usr"

define Package/tinc/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/sbin/tinc $(1)/usr/sbin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/sbin/tincd $(1)/usr/sbin/
endef

$(eval $(call BuildPackage,tinc))
