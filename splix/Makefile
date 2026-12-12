# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2011-2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=splix
PKG_VERSION:=2.0.2
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.xz
PKG_SOURCE_URL:=https://codeload.github.com/OpenPrinting/splix/tar.gz/$(PKG_VERSION)?
PKG_HASH:=6271c35f8ab8d2565962c0a6140aa191226430f7c99cb3355f4d499a8938f068

PKG_MAINTAINER:=Entware team, https://entware.net
PKG_LICENSE:=GPL-2.0-only
PKG_LICENSE_FILES:=COPYING

PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk

define Package/splix
  SECTION:=utils
  CATEGORY:=Utilities
  SUBMENU:=Printing
  TITLE:=a driver for SPL printers
  URL:=https://openprinting.github.io/splix/
  DEPENDS:= \
	+libcups +libjbig +libjpeg-turbo +libpng +libstdcpp +zlib $(ICONV_DEPENDS)
endef

define Package/splix/description
 Splix is a driver for SPL printers (Samsung and several Xerox printers).
endef

MAKE_VARS += \
	THREADS=1 \
	CUPSFILTER=/opt/lib/cups/filter \
	CUPSPPD=/opt/share/cups/model

define Build/Compile
	$(CP) $(PKG_BUILD_DIR)/*.ppd $(PKG_BUILD_DIR)/ppd
	$(call Build/Compile/Default)
endef

define Package/splix/install
	$(INSTALL_DIR) $(1)/opt/lib/cups/filter
	$(INSTALL_BIN) \
		$(PKG_INSTALL_DIR)/opt/lib/cups/filter/{raster,ps}toqpdl \
			$(1)/opt/lib/cups/filter
	$(INSTALL_DIR) $(1)/opt/share
	$(CP) $(PKG_INSTALL_DIR)/opt/share/cups $(1)/opt/share
endef

$(eval $(call BuildPackage,splix))
