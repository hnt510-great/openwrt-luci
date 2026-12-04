include $(TOPDIR)/rules.mk

PKG_NAME:=ucode-mod-html
PKG_RELEASE:=3
PKG_LICENSE:=ISC
PKG_MAINTAINER:=Jo-Philipp Wich <jo@mein.io>

include $(INCLUDE_DIR)/package.mk

define Package/ucode-mod-html
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=ucode HTML utility library
  DEPENDS:=+libucode
endef

define Package/ucode-mod-html/install
	$(INSTALL_DIR) $(1)/usr/lib/ucode
	$(CP) $(PKG_BUILD_DIR)/html.so $(1)/usr/lib/ucode/
endef

NATIVE_DEV_DEPENDS := libucode-dev

define Build/Configure
endef

define Build/Compile
	$(NATIVE_PKG_RUN) --script '$$$${CC} $$$${CPPFLAGS:-} $$$${CFLAGS:-} $$$${LDFLAGS:-} -fPIC -Wall -ffunction-sections -Wl,--gc-sections -shared -o /work/src/html.so /work/src/html.c'
endef

$(eval $(call BuildPackage,ucode-mod-html))
