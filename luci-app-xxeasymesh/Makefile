# SPDX-License-Identifier: GPL-2.0-only
#
# LuCI front end for XxEasyMesh.
#
# Built with a plain BuildPackage block (same shape as luci-app-lucky /
# luci-app-filebrowser-service in this feed) rather than through luci.mk,
# because this package is a JS-only front end: htdocs/ + root/ with an rpcd
# shell handler, no luasrc/ tree.  luci.mk only expands packages it discovered
# during its own directory scan, so a JS-only package in an out-of-tree feed
# silently drops out of the world build.
#
# Ships:
#   menu.d  — 服务 → XxEasyMesh
#   acl.d   — ubus + uci permissions for the rpcd handler
#   rpcd    — status / logs / ticket / rollback / restart / join_agent
#   view    — overview.js (Vue 3 SPA host, polls the daemon on :7890)
#   cgi-bin — optional uhttpd REST bridge (only active when proxy_mode=uhttpd_cgi)
#

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-xxeasymesh
PKG_VERSION:=2.0.3
PKG_RELEASE:=1
PKG_MAINTAINER:=XxEasyMesh upstream

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
	SECTION:=luci
	CATEGORY:=LuCI
	SUBMENU:=3. Applications
	TITLE:=LuCI support for XxEasyMesh
	URL:=https://github.com/mayipashu/tyfza1-immortalwrt
	PKGARCH:=all
	DEPENDS:=+xxeasymesh +luci-base +rpcd
endef

define Package/$(PKG_NAME)/description
  LuCI interface for XxEasyMesh: node/topology status, daemon logs, one-click
  console ticket, config rollback, restart, and AP-agent join wizard.

  The full EasyMesh console itself is served by the daemon on port 7890; this
  package embeds it in LuCI under 服务 → XxEasyMesh.
endef

define Build/Compile
	true
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/www/luci-static/resources/view/xxeasymesh
	$(INSTALL_DATA) $(CURDIR)/htdocs/luci-static/resources/view/xxeasymesh/overview.js \
		$(1)/www/luci-static/resources/view/xxeasymesh/overview.js

	$(INSTALL_DIR) $(1)/usr/share/luci/menu.d
	$(INSTALL_DATA) $(CURDIR)/root/usr/share/luci/menu.d/luci-app-xxeasymesh.json \
		$(1)/usr/share/luci/menu.d/luci-app-xxeasymesh.json

	$(INSTALL_DIR) $(1)/usr/share/rpcd/acl.d
	$(INSTALL_DATA) $(CURDIR)/root/usr/share/rpcd/acl.d/luci-app-xxeasymesh.json \
		$(1)/usr/share/rpcd/acl.d/luci-app-xxeasymesh.json

	$(INSTALL_DIR) $(1)/usr/libexec/rpcd
	$(INSTALL_BIN) $(CURDIR)/root/usr/libexec/rpcd/xxeasymesh \
		$(1)/usr/libexec/rpcd/xxeasymesh

	$(INSTALL_DIR) $(1)/www/cgi-bin
	$(INSTALL_BIN) $(CURDIR)/root/www/cgi-bin/xxeasymesh-proxy \
		$(1)/www/cgi-bin/xxeasymesh-proxy
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
