# FileBrowser — prebuilt binary v2.43.0
# Cannot compile from source on OpenWrt: the upstream build needs Go + pnpm
# (node-pnpm is not in the official feed). We ship the official release binary:
#   - linux/arm64 (aarch64) for TYFZA1's Cortex-A55
#   - linux/armv5 for HL202 (soft-float userland, no VFP/NEON)

include $(TOPDIR)/rules.mk

PKG_NAME:=filebrowser
PKG_VERSION:=2.43.0
PKG_RELEASE:=1
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=FileBrowser contributors

ifeq ($(ARCH),aarch64)
  PKG_SOURCE:=linux-arm64-filebrowser.tar.gz
  PKG_HASH:=8d854adca14cf8f9dfdc5f49d564ab5521e99ea940aba10baae74ac327ada962
else
  PKG_SOURCE:=linux-armv5-filebrowser.tar.gz
  PKG_HASH:=9da138ec1122ea27cbe3f9cdd30e46b4d3bd28000bf3b4f55ef5a5a30371485f
endif
PKG_SOURCE_URL:=https://github.com/filebrowser/filebrowser/releases/download/v$(PKG_VERSION)/

include $(INCLUDE_DIR)/package.mk

define Package/filebrowser
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Filebrowser — web-based file manager (prebuilt)
  DEPENDS:=@(aarch64||arm)
  URL:=https://github.com/filebrowser/filebrowser
endef

define Package/filebrowser/description
  A web-based file manager. This package ships the official prebuilt binary
  (linux/arm64 for TYFZA1, linux/armv5 for HL202), because the Go+pnpm source
  buildchain is not available in the OpenWrt packages feed.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)
endef

define Build/Compile
	true
endef

define Package/filebrowser/conffiles
/etc/config/filebrowser
endef

define Package/filebrowser/install
	$(INSTALL_DIR) $(1)/usr/bin $(1)/etc/init.d $(1)/etc/config $(1)/etc/uci-defaults
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/filebrowser $(1)/usr/bin/
	$(INSTALL_BIN) ./files/filebrowser.init $(1)/etc/init.d/filebrowser
	$(INSTALL_CONF) ./files/filebrowser.config $(1)/etc/config/filebrowser
	$(INSTALL_BIN) ./files/filebrowser.uci-defaults $(1)/etc/uci-defaults/99-filebrowser
endef

$(eval $(call BuildPackage,filebrowser))