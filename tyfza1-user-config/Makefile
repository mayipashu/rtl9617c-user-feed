include $(TOPDIR)/rules.mk

PKG_NAME:=tyfza1-user-config
PKG_VERSION:=1.0.0
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only
PKG_MAINTAINER:=mayipashu

include $(INCLUDE_DIR)/package.mk

define Package/tyfza1-user-config
  SECTION:=base
  CATEGORY:=Base system
  TITLE:=TYFZA1 user default config (nginx ports, wireless country, lucky ucitrack)
  DEPENDS:=@TARGET_rtl9617c
  PKGARCH:=all
endef

define Package/tyfza1-user-config/description
  User default settings ported from mayipashu/PonWRT-TYFZA1: moves nginx to
  8080/8443 so LuCI keeps 80/443, defaults wireless country to CN, and
  registers lucky in ucitrack.
endef

define Build/Compile
	true
endef

define Package/tyfza1-user-config/install
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/etc/uci-defaults/* $(1)/etc/uci-defaults/
endef

$(eval $(call BuildPackage,tyfza1-user-config))
