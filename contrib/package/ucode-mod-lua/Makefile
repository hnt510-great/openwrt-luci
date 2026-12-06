include $(TOPDIR)/rules.mk

PKG_NAME:=ucode-mod-lua
PKG_RELEASE:=3
PKG_LICENSE:=ISC
PKG_MAINTAINER:=Jo-Philipp Wich <jo@mein.io>

NATIVE_DEV_DEPENDS:=libucode-dev liblua-dev

include $(INCLUDE_DIR)/package.mk

define Package/ucode-mod-lua
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=ucode to Lua bridge library
  DEPENDS:=+libucode +liblua
endef

define Package/ucode-mod-lua/install
	$(INSTALL_DIR) $(1)/usr/lib/ucode
	$(CP) $(PKG_BUILD_DIR)/lua.so $(1)/usr/lib/ucode/
endef

define Build/Configure
endef

define Build/Compile
	$(NATIVE_PKG_RUN) --script 'gcc $$$${CPPFLAGS-} $$$${CFLAGS-} -Wall -shared \
		-o lua.so lua.c $$$${LDFLAGS-} -llua'
endef

$(eval $(call BuildPackage,ucode-mod-lua))
