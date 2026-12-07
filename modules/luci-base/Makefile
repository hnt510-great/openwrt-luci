#
# Copyright (C) 2022 Jo-Philipp Wich <jo@mein.io>
#
# This is free software, licensed under the Apache License, Version 2.0 .
#

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-base
# Keep the feed revision while making native module rebuilds upgradeable.
PKG_VERSION=$(PKG_SRC_VERSION)
PKG_RELEASE:=1
PKG_BUILD_FLAGS:=no-lto

LUCI_TYPE:=mod
LUCI_BASENAME:=base

LUCI_TITLE:=LuCI core runtime
LUCI_DEPENDS:=\
	+USE_GLIBC:libcrypt-compat \
	+rpcd \
	+rpcd-mod-file \
	+rpcd-mod-luci \
	+rpcd-mod-ucode \
	+cgi-io \
	+ucode \
	+libucode \
	+ucode-mod-fs \
	+ucode-mod-log \
	+ucode-mod-uci \
	+ucode-mod-ubus \
	+ucode-mod-html \
	+liblucihttp-ucode

PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE NOTICE

NATIVE_DEV_DEPENDS := libucode-dev libubox-dev libcrypt-compat-dev
LUCI_MAKE_TARGETS := compile jsmin po2lmo

define Package/luci-build-tools
  SECTION:=devel
  CATEGORY:=Development
  TITLE:=LuCI native build tools (jsmin, po2lmo)
endef

define Package/luci-build-tools/description
  Native jsmin and po2lmo utilities built from luci-base for packaging LuCI assets and translations.
endef

define Package/luci-build-tools/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/jsmin $(1)/usr/bin/jsmin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/po2lmo $(1)/usr/bin/po2lmo
endef

define Package/luci-base/conffiles
/etc/luci-uploads
/etc/config/luci
endef

define Package/luci-base/postinst
#!/bin/sh

if [ -z "$${PKG_INSTROOT}" ] && [ -f /etc/config/uhttpd ]; then
	if ! uci -q get uhttpd.main.ucode_prefix | grep -sq /cgi-bin/luci; then
		uci add_list uhttpd.main.ucode_prefix='/cgi-bin/luci=/usr/share/ucode/luci/uhttpd.uc'
		uci commit uhttpd
		service uhttpd reload
	fi
fi

exit 0
endef

define Build/Prepare/luci-base
	$(CP) ../../NOTICE $(PKG_BUILD_DIR)
	$(CP) ../../LICENSE $(PKG_BUILD_DIR)
endef

include ../../luci.mk

$(eval $(call BuildPackage,luci-build-tools))

# call BuildPackage - OpenWrt buildroot signature
